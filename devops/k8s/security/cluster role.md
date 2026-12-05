[[role binding]] 

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: my-app-reader
rules:
- apiGroups: [""]                # Core resources (like pods, services)
  resources: ["pods", "services"]
  verbs: ["get", "list"]
- apiGroups: ["apps"]            # Deployments and StatefulSets
  resources: ["deployments", "statefulsets"]
  verbs: ["get", "list"]
- apiGroups: ["batch"]           # Jobs and CronJobs
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list"]
```

