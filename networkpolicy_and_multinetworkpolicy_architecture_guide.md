# NetworkPolicy and MultiNetworkPolicy Architecture Guide

This document defines the architecture and implementation standards for managing `NetworkPolicy` and `MultiNetworkPolicy` resources across Kubernetes Operators targeting OpenShift Container Platform (OCP) 4.22 and later.

## 1. Core Kubernetes NetworkPolicy Mechanics

By default, Kubernetes cluster networking allows unrestricted pod-to-pod communication across all namespaces. A `NetworkPolicy` (`networking.k8s.io/v1`) acts as a namespace-scoped, pod-level firewall operating at OSI Layers 3 and 4.

* **Allow-List Model:** Once any `NetworkPolicy` selects a pod, all ingress or egress traffic (according to `spec.policyTypes`) not explicitly permitted by a rule is blocked. Ingress from the pod's local node is always allowed, even when no ingress rule permits it.
* **Additive Evaluation:** Policies never override or conflict with one another. When multiple policies select the same pod, the effective policy is the **union** of all allowed traffic.
* **CNI Enforcement:** A compatible CNI plugin (such as OVN-Kubernetes in OpenShift) must enforce the rules.

### Policy Selectors & Pitfalls

| Selector | Scope | Typical Usage |
| :--- | :--- | :--- |
| `podSelector` | Pods with matching labels in the same namespace. | Allow service-to-service communication within the namespace. |
| `namespaceSelector` | All pods in namespaces matching the label selector. | Allow ingress from `openshift-ingress` or `openshift-monitoring`. |
| `ipBlock` | CIDR IP ranges, intended for destinations outside the cluster (OVN-Kubernetes also matches pod IPs inside the cluster against `ipBlock`). | Allow egress to external services or literal IP endpoints. |

* **AND vs. OR YAML Semantics:** Separate list items prefixed with a hyphen (`-`) evaluate as logical **OR**. Combining `namespaceSelector` and `podSelector` under a single list item evaluates as logical **AND** (matching only pods with those labels inside that specific namespace).
* **Egress DNS Requirement:** Whenever `Egress` is included in `policyTypes`, explicitly allow DNS traffic so service discovery continues to function (see [Cluster DNS](#41-ovn-kubernetes-traffic-paths--cluster-policies) for the exact ports and selectors).

---

## 2. Agreed Operator Architecture

To avoid CRD schema bloat and preserve clean ownership boundaries, operators and users split responsibilities using Kubernetes' native additive evaluation model:

| Policy Category | Owner & Lifecycle | Scope |
| :--- | :--- | :--- |
| **Operator Default `NetworkPolicy`** | Reconciled by the service/infra operator via `CreateOrPatch` / `CreateOrUpdate` (using the shared `lib-common` helper from [PR #806](https://github.com/openstack-k8s-operators/lib-common/pull/806)) with `metadata.ownerReferences` pointing to the parent CR. | Minimum ingress/egress required for the workload to run: internal component traffic, DNS, monitoring/ingress paths, and dynamic egress derived from CR fields. |
| **Custom User `NetworkPolicy` & `MultiNetworkPolicy`** | Created and maintained out-of-band by users/administrators without `ownerReferences`. | Environment-specific traffic additions, third-party integrations, and all secondary Multus network interface policies. |

### Operator Implementation Standards

1. **Use the Shared `lib-common` NetworkPolicy Helper:** Service and infrastructure operators should use the standardized `NetworkPolicy` reconciliation helper introduced in `openstack-k8s-operators/lib-common` ([PR #806](https://github.com/openstack-k8s-operators/lib-common/pull/806)) rather than re-implementing custom `CreateOrPatch` / `CreateOrUpdate` boilerplate per operator.
2. **No Inline Policy Rules in CRDs:** Do not add raw ingress/egress rule lists or opt-out toggles to operator CRDs. Keep operator defaults strictly scoped to least-privilege baseline connectivity so users only need to add rules out-of-band.
3. **Treat Pod Selector Labels as a Public, Immutable Interface:** Because users create out-of-band `NetworkPolicy` and `MultiNetworkPolicy` manifests that select operator-managed pods via `spec.podSelector.matchLabels`, existing pod labels (such as `service`, `component`, or other operator-specific labels—even where they do not follow `app.kubernetes.io/*` conventions) now form a **public API contract**. Operators must document which pod labels are supported selectors and **must not rename, remove, or alter them at will** across releases, as doing so will silently break user-defined network policies.
4. **Preserve Metadata in `CreateOrPatch` / `CreateOrUpdate`:** Merge operator-managed labels via `util.MergeStringMaps(np.Labels, operatorLabels)` rather than overwriting `np.Labels` wholesale so external labels are preserved.

### Egress Rules Derived from Existing CR Fields

Operators do **not** add new endpoint or egress fields to service CRDs or to `OpenStackControlPlane`. When an *existing* functional field of a service CR already points to an endpoint the workload needs (for example a registry, storage, or Git repository URL), the operator may derive a matching egress rule in its owned `NetworkPolicy`. Because `OpenStackControlPlane` embeds the service specs, no `OpenStackControlPlane` change is needed. Whether a rule is derived depends on how the host is given:

| Host in the CR | Operator behavior |
| :--- | :--- |
| In-cluster service with a selector (`*.svc`, `*.svc.cluster.local`) | Emit a `namespaceSelector` + `podSelector` peer, taking the pod labels from the target `Service`'s `spec.selector` (not from a DNS lookup). For the port, map the derived (Service) port to that `Service` port's `targetPort`, because policies are evaluated after service translation; a named `targetPort` can be used as-is since `NetworkPolicy` supports named ports. If the target namespace restricts ingress, the target's own `NetworkPolicy` must also allow this traffic; that is the target operator's responsibility. |
| In-cluster service without a selector (manually managed endpoints, or `type: ExternalName`) | **No operator rule.** The backends are external or user-managed; handle like an external FQDN. |
| Literal IP address outside the cluster | Emit a targeted `ipBlock` (`/32` or `/128`) on the derived port. Literal Service ClusterIPs and pod IPs are not supported as CR endpoints (traffic is translated to changing pod IPs); reference in-cluster services by their DNS name (rows above). |
| External FQDN | **No operator rule.** The user creates a custom `NetworkPolicy` with the IP ranges they have verified for that endpoint. |

* **FQDNs Are Not a Source for `ipBlock` Ranges:** Standard `NetworkPolicy` is L3/L4 only and has no FQDN selector. Operators must not resolve a hostname to derive `ipBlock` CIDRs. DNS answers can change on every lookup (CDNs, load-balanced or geo-DNS endpoints), which leads to continuous reconcile loops and stale rules.
* **Never Fall Back to a Port-Only Rule:** An egress rule with `ports:` but no `to:` allows that port to every destination, including all pods in the cluster. Do not emit one as a substitute for an FQDN destination.
* **Port Derivation:** For the cases where the operator does emit a rule, use the explicit port from the URL if present. Otherwise derive it from the URL form:

  | URL form | Port |
  | :--- | :--- |
  | `https://host/...` | TCP 443 |
  | `http://host/...` | TCP 80 |
  | `ssh://[user@]host[:port]/...` | TCP 22 |
  | `[user@]host:path` (scp-style, no scheme) | TCP 22 |
  | `git://host/...` | TCP 9418 |

  If the URL cannot be parsed, treat it as a reconcile error. Never fall back to an allow-all rule.
* **Document Derived Rules:** Each operator documents which CR fields produce derived egress rules and which external endpoints the user must cover with a custom `NetworkPolicy`.

---

## 3. Multus CNI & Secondary Interfaces

Standard `NetworkPolicy` resources only govern the primary interface (`eth0`) and ignore secondary interfaces (`net1`, `net2`, etc.) attached via **Multus CNI**. Secondary interfaces are secured using `MultiNetworkPolicy` (`k8s.cni.cncf.io/v1beta1`, CRD `multi-networkpolicies.k8s.cni.cncf.io`).

* **Out-of-Band User Responsibility:** Operators do not create or reconcile `MultiNetworkPolicy` resources. Users deploy standalone `MultiNetworkPolicy` objects targeting the workload's documented pod labels and binding to the target `NetworkAttachmentDefinition` (NAD) via the annotation `k8s.v1.cni.cncf.io/policy-for: "<nad-name>"`.
* **Portable `policy-for` Annotations:** When the NAD resides in the same namespace as the pod, users should specify `"<nad-name>"` without a namespace prefix so the policy stays portable and resolves the NAD in whatever namespace it is applied to.

### Reference Manifest: Out-of-Band MultiNetworkPolicy

```yaml
apiVersion: k8s.cni.cncf.io/v1beta1
kind: MultiNetworkPolicy
metadata:
  name: workload-secondary-policy
  namespace: openstack
  annotations:
    k8s.v1.cni.cncf.io/policy-for: "my-nad"
spec:
  podSelector:
    matchLabels:
      service: my-workload
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.100.0/24
      ports:
        - protocol: TCP
          port: 9000
  # With Egress in policyTypes, only the destinations listed here are reachable
  # on this secondary network; an empty list would deny all egress.
  egress:
    - to:
        - ipBlock:
            cidr: 192.168.100.0/24
      ports:
        - protocol: TCP
          port: 5672
```

---

## 4. OpenShift 4.22+ Platform Specifics

OpenShift Container Platform 4.22+ uses **OVN-Kubernetes** as its default primary CNI and includes built-in Multus support with specific platform behaviors:

### 4.1 OVN-Kubernetes Traffic Paths & Cluster Policies

* **OpenShift Ingress Router:** Workloads exposed via an OpenShift `Route` receive traffic from `openshift-ingress`. Default ingress rules for HTTP/HTTPS endpoints must match namespace label `policy-group.network.openshift.io/ingress: ""`.
* **OpenShift Monitoring:** Prometheus scrapes metrics from `openshift-monitoring` and `openshift-user-workload-monitoring`. Default ingress rules for metrics endpoints must allow namespaces labeled `network.openshift.io/policy-group: monitoring`.
* **Cluster DNS:** CoreDNS runs in `openshift-dns` rather than `kube-system`. Pods query the `dns-default` service on port `53`, which forwards to the CoreDNS pods on port `5353`. OVN-Kubernetes evaluates `NetworkPolicy` after this service translation, so the pod port (`5353`) is the one that is enforced. Default egress rules must allow **UDP and TCP on both `53` and `5353`** to `namespaceSelector: kubernetes.io/metadata.name: openshift-dns`. Keeping `53` makes the rule portable to upstream Kubernetes.
* **AdminNetworkPolicy Hierarchy:** OVN-Kubernetes evaluates cluster-scoped `AdminNetworkPolicy` (ANP) first, namespace-scoped `NetworkPolicy` second, and `BaselineAdminNetworkPolicy` (BANP) last. Cluster administrators use ANP for mandatory platform guardrails without modifying operator CRs.

### 4.2 MultiNetworkPolicy Constraints & Enablement in OCP 4.22+

* **Opt-In Feature:** `MultiNetworkPolicy` is disabled by default until a cluster administrator enables `spec.useMultiNetworkPolicy: true` on `network.operator.openshift.io/cluster`.
* **nftables Backend:** Starting with OCP 4.22, `MultiNetworkPolicy` is enforced with nftables instead of iptables; the API and user-facing configuration are unchanged ([4.22 release notes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/release_notes/ocp-4-22-release-notes), [multus-networkpolicy](https://github.com/openshift/multus-networkpolicy)). Rules are injected into each target pod's network namespace.
* **Supported Secondary Networks:** Only NADs using the `macvlan`, `ipvlan`, or `sriov` CNI plugins are enforced. Interfaces that bypass the kernel network stack (e.g. DPDK) are not expected to be filtered, since rules are applied via netfilter in the pod's network namespace.
* **IPv6:** The CNO manages the `multi-networkpolicy-custom-rules` ConfigMap in `openshift-multus`, which allows ICMPv6 NDP and RA/RS; users do not create it.
* **Peer Selectors:** Prefer `ipBlock` peers. `podSelector`/`namespaceSelector` peers depend on the controller knowing the peer pods' secondary-network IPs; verify behavior for NADs without IPAM on the target release.

**Enablement Procedure:**

1. Ensure Multus is active (`disableMultiNetwork: false`) and patch the Cluster Network Operator:
   ```bash
   oc patch network.operator.openshift.io cluster --type=merge -p '{"spec":{"useMultiNetworkPolicy":true}}'
   ```
2. Wait for the `network` ClusterOperator rollout to complete (`PROGRESSING=False`, `AVAILABLE=True`):
   ```bash
   oc get co network -w
   ```
3. Verify the CRD (`multi-networkpolicies.k8s.cni.cncf.io`) is registered:
   ```bash
   oc get crd multi-networkpolicies.k8s.cni.cncf.io
   ```

---

## 5. Backup & Restore Integration (OADP / OpenStackBackupConfig)

Under the **Full Backup, Selective Restore** model, OADP backs up the entire `openstack` namespace (Velero Backup `openstack-backup-resources-<timestamp>`) while `OpenStackBackupConfig` labels user-provided resources with `backup.openstack.org/restore: "true"` for selective restoration.

### Policy Backup & Restore Matrix

Custom `NetworkPolicy` and `MultiNetworkPolicy` objects are labeled for restore by `OpenStackBackupConfig` (see [Controller & DR Operational Integration](#controller--dr-operational-integration)). Labeling can be turned off per type with `spec.networkPolicies.labeling: disabled` / `spec.multiNetworkPolicies.labeling: disabled`; in that case custom policies must be re-applied manually after a DR restore, otherwise the intended (secondary-)network isolation is lost.

| Resource | `ownerReferences` | Restored by OADP? | Restore Mechanism |
| :--- | :--- | :--- | :--- |
| **Operator Default `NetworkPolicy`** (static + CR-derived) | Yes | **No** (excluded by `OpenStackBackupConfig`) | Recreated automatically via the `lib-common` `CreateOrPatch` / `CreateOrUpdate` helper when restored parent CRs reconcile. |
| **User Custom `NetworkPolicy`** | No | **Yes** (`restore-order: "10"`) | Labeled automatically by `OpenStackBackupConfig` and restored in Order 10 (Foundation) before control-plane services start. |
| **User Custom `MultiNetworkPolicy`** | No | **Yes** (`restore-order: "10"`) | Labeled automatically by `OpenStackBackupConfig` (when CRD is present) and restored in Order 10 alongside `NetworkAttachmentDefinitions`. |

### Controller & DR Operational Integration

1. **`OpenStackBackupConfig` Spec & Reconciler:** `OpenStackBackupConfigSpec` has `networkPolicies` and `multiNetworkPolicies` fields of type `ResourceBackupConfig` (default `labeling: enabled`), alongside `secrets`, `configMaps`, and `networkAttachmentDefinitions`. Both resource types are reconciled in `openstackbackupconfig_controller.go` through the same `shouldLabelResource` path used for NADs, which labels only objects **without `ownerReferences`** with `restore: "true"` and the configured restore order (default `DefaultRestoreOrder`, `"10"`). Counts are reported in `status.labeledResources` (`NETPOLS` / `MULTINETPOLS` columns of `oc get openstackbackupconfig`) and the `NetworkPoliciesReady` / `MultiNetworkPoliciesReady` conditions.
2. **Optional `MultiNetworkPolicy` CRD:** The controller checks for the CRD (cached) before listing and also tolerates `meta.IsNoMatchError`, so clusters without `useMultiNetworkPolicy: true` do not fail backup labeling; `MultiNetworkPoliciesReady` is True with `MultiNetworkPolicy CRD not installed, skipped`. The watch is only added if the CRD exists at operator start; if MultiNetworkPolicy is enabled later, new objects are labeled on the next reconcile, or promptly after an operator restart.
3. **Target DR Cluster Prerequisite:** Before running OADP Restore Order 10 on a fresh DR cluster that uses secondary network policies, ensure `spec.useMultiNetworkPolicy: true` is enabled on `network.operator.openshift.io/cluster` so Velero can restore `MultiNetworkPolicy` objects cleanly.
