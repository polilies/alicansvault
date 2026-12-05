## ✅ Key Takeaways:

- **Every resource belongs to an API group.**
    
- You **must specify the right `apiGroup`** in RBAC to match the resource.
    
- Core group resources (pods, services, configmaps, etc) use an **empty string `""`** for `apiGroup`.
    
- CRDs from third-party tools (like ArgoCD, Prometheus Operator) will have their **own API groups**.

[https://medium.com/rahasak/kubernetes-role-base-access-control-with-service-account-e4c65e3f25cc]()

|# verify k8s rbac installed|
> kubectl api-versions | grep rbac

# create a serviceaccount
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: rahasak-serviceaccount
  namespace: rahasak
```

kubectl apply -f rahasak-service-account.yaml

kubectl get serviceaccounts -n rahasak

################################

```
k create serviceaccount <service account name>

k create role pod-reader --verb=get --verb=list --verb=watch --resource=pods

k create rolebinding admin-binding --role=admin --serviceaccount=monitoring:sa-dev

k api-resources
```