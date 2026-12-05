[[Pod]]
[[secret]]
[[role binding]]
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: [[service account(my-app-sa)]]
  namespace: dev
```

Bir serviceaccount create edildiginde kubernetes [[secret]]i icinde saklanan bir de [[token]] olusturulur.  hangi secret oldugu serviceaccount un describe edilmesi ile gorulebilir. keza secretin describe edilmesi ile de token gorulebilir.


