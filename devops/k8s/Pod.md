A pod can contain ports bind to [[service]]s, volumes bind to [[persistent volume claims]], a pod also can bind directly to a node's storage over it's volumes.hostPath section 

Service account and pod relation example
[[service account(my-app-sa)]] 

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    volumeMounts:
    - mountPath: /var/run/secrets/tokens
      name: vault-token
  serviceAccountName: [[service account(my-app-sa)]]
  volumes:
  - name: vault-token
    projected:
      sources:
      - serviceAccountToken:
          path: vault-token
          expirationSeconds: 7200
          audience: vault

```

#volume examples of different mount options to pods

