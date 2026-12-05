| API Group                   | Description                            | Example Resources                                             |
| --------------------------- | -------------------------------------- | ------------------------------------------------------------- |
| `""` (empty string)         | Core API group (legacy, no group name) | Pods, Services, ConfigMaps, Secrets, Nodes, PersistentVolumes |
| `apps`                      | Workload APIs                          | Deployments, StatefulSets, DaemonSets, ReplicaSets            |
| `batch`                     | Batch jobs                             | Jobs, CronJobs                                                |
| `extensions` (deprecated)   | Older workload APIs                    | (Old Deployments, Ingress before v1)                          |
| `rbac.authorization.k8s.io` | RBAC resources                         | Roles, RoleBindings, ClusterRoles, ClusterRoleBindings        |
| `apiextensions.k8s.io`      | CRD management                         | CustomResourceDefinitions (CRDs)                              |
| `networking.k8s.io`         | Network APIs                           | Ingress, NetworkPolicies                                      |
| `policy`                    | Policy APIs                            | PodSecurityPolicies (deprecated), PodDisruptionBudgets        |
| `storage.k8s.io`            | Storage APIs                           | StorageClasses, VolumeAttachments                             |
| `metrics.k8s.io`            | Metrics APIs (from Metrics Server)     | Nodes, Pods metrics                                           |
| Custom CRD API Groups       | From third-party CRDs                  | (Example: `argoproj.io`, `monitoring.coreos.com`)             |
