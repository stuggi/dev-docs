# Restoring Volumes on WaitForFirstConsumer Storage

This page explains how to restore PVCs whose StorageClass uses
`volumeBindingMode: WaitForFirstConsumer` (LVMS/topolvm, ODF, ...) when the
PVCs are restored before the workloads.

## Why this is needed

Velero's Data Mover needs a node before it can download the volume data, but
the workloads that would normally select that node are restored only in a
later step. Since Velero v1.17 (OADP 1.6), the
`volume.kubernetes.io/selected-node` annotation is always removed from
restored PVCs, so the target PVC carries no node hint and the restore waits
for a consumer that does not exist yet.

The OpenStack HA services (Galera, RabbitMQ, ...) run with required pod
anti-affinity. A volume restored to an arbitrary node can therefore collide
with another replica, leaving a pod permanently unschedulable even though the
restore reports success. The volume must return to the node it was bound to
in the backup: that placement satisfied the workload's constraints at backup
time, and it preserves the StatefulSet ordinal-to-node mapping.

Do not use `restorePVC.ignoreDelayBinding` to work around the wait. It
provisions each volume on an arbitrary node, which is exactly what breaks
these workloads.

## Pin each PVC to its original node

First make sure the delay-binding bypass is off, so the Data Mover follows
the node that the scheduler selects:

```bash
DPA=$(oc get dataprotectionapplication -n openshift-adp \
  -o jsonpath='{.items[0].metadata.name}')

oc patch dataprotectionapplication "${DPA}" -n openshift-adp --type merge -p \
  '{"spec":{"configuration":{"nodeAgent":{"restorePVC":{"ignoreDelayBinding":false}}}}}'
```

Create one placeholder Deployment per PVC, pinned to the node the PVC was
bound to in the backup. The scheduler sets `selected-node` from the
placeholder and the Data Mover restores the volume to that node.

```bash
PVC_BACKUP=openstack-backup-pvcs-<backup-timestamp>
VELERO_POD=$(oc get pods -n openshift-adp -l deploy=velero \
  --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}')

# Backup metadata contains resource manifests only, no volume data.
oc exec -n openshift-adp "$VELERO_POD" -- \
  /velero backup download "$PVC_BACKUP" --insecure-skip-tls-verify -o /tmp/backup.tar.gz
oc exec -n openshift-adp "$VELERO_POD" -- cat /tmp/backup.tar.gz > /tmp/backup.tar.gz
mkdir -p /tmp/restore-backup && tar xzf /tmp/backup.tar.gz -C /tmp/restore-backup

for f in /tmp/restore-backup/resources/persistentvolumes/cluster/*.json; do
  pvc=$(jq -r '.spec.claimRef.name // empty' "$f")
  ns=$(jq -r '.spec.claimRef.namespace // empty' "$f")
  node=$(jq -r '
    .spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[]
    | select(.key | contains("topolvm")) | .values[0]
  ' "$f" 2>/dev/null)
  [ -n "$pvc" ] && [ -n "$node" ] && [ "$ns" = "openstack" ] || continue

  cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pvc-pin-${pvc}
  namespace: ${ns}
  labels:
    app: pvc-pin
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: pvc-pin
      pvc: ${pvc}
  template:
    metadata:
      labels:
        app: pvc-pin
        pvc: ${pvc}
    spec:
      nodeSelector:
        kubernetes.io/hostname: ${node}
      containers:
      - name: pause
        image: registry.k8s.io/pause:3.9
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: ${pvc}
EOF
done
```

The placeholder pods stay `Pending` until the PVCs exist. Run the PVC restore
step, then delete the placeholders:

```bash
oc delete deployment -n openstack -l app=pvc-pin
```

Notes:

- Use `nodeSelector`, not `nodeName`. `nodeName` bypasses the scheduler and
  the `selected-node` annotation is never set.
- The `contains("topolvm")` expression extracts the node for LVMS/topolvm.
  For another CSI driver, select the expression that identifies the node
  (`kubernetes.io/hostname` or the driver's topology key).
- If the source cluster is still reachable, the PVC-to-node mapping can be
  read from it directly instead of downloading the backup metadata.

## Why not just let the control plane start?

Letting the real workload pods consume the unbound PVCs gives the same
topology-correct placement, without placeholders: the scheduler applies the
workload's anti-affinity, topology spread and node selectors, sets
`selected-node`, and the Data Mover downloads to that node. The restored PVC
carries a `velero.io/dynamic-pv-restore` selector, so the CSI provisioner
refuses to create an empty volume for it; the PVC binds only to the PV the
Data Mover creates.

It is not a drop-in change to the procedure above, for four reasons:

1. The PVC `Restore` does not complete: it stays in
   `WaitingForPluginOperations` until the workloads exist. The PVC restore has
   to be pipelined with the resource restores instead of being waited on
   first, which inverts the documented order.
2. The control plane must not be restored before every expected PVC object
   exists. Otherwise the StatefulSet controller creates empty PVCs from
   `volumeClaimTemplates`, and Velero skips the existing PVC ("PVC already
   exists. Skip restore this PVC."), silently losing that volume's data.
3. Each DataDownload waits for a consumer for `nodeAgent.dataMoverPrepareTimeout`
   (default 30m). PVCs whose consumers start later — Glance after the full
   deployment is resumed, gated or disabled services, `extraMounts` PVCs that
   no pod mounts — time out and the restore ends `PartiallyFailed`.
4. Infrastructure pods sit `Pending` while their volumes download, so the
   database, RabbitMQ and OVN operators report not-ready and retry. It
   converges, but more slowly and noisily than restoring the data first.

Use the pinning procedure above for a one-shot runbook. The pipelined
approach needs its own orchestration, a check that all PVCs exist before the
control plane restore, and a `dataMoverPrepareTimeout` sized for the slowest
consumer.

## Do not use the selected-node ConfigMap

The `velero.io/change-pvc-node-selector` ConfigMap is deprecated since
Velero 1.15 and is not supported for Data Mover restores. Restoring the
annotation early can make the target PVC bind before the Data Mover runs.
