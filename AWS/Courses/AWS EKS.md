
![[Pasted image 20261016204041.png]]

Bir pod icindeki iki farkli container ayni portu kullanamazlar.  
kendi aralarinda localhost üzerinden fakli portlar ile konusabilirlar. 
CNI --> container network interface
![[Pasted image 20261016205716.png]]

![[Pasted image 20261016205924.png]]

![[Pasted image 20261016211242.png]]

![[Pasted image 20261016212306.png]]

![[Pasted image 20261016212522.png]]

cloudwatch --> container insights
https://catalog.us-east-1.prod.workshops.aws/join? access-code=

```
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: ui-nlb-auto
  namespace: ui
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: instance
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 8080
      name: http
  selector:
    app.kubernetes.io/name: ui
    app.kubernetes.io/instance: ui
    app.kubernetes.io/component: service
EOF
```

# LoadBalancers

* bir servis loadbalancer seklinde de expose edilebilir bu sekli ile L4 bir expose olur aslinda. Yani loadbalancer protokole bakmaz. Ama ingres kullanilarak ingress'in servisi de loadbalancer a cevrilebilir. 
* aws eks auto mode'da annotation kulllanilmamakta, yerine loadbalancerClass objesi yer alir. 
* internet-facing ayari nlb'yi public subnetlerde olusturur. 
* `aws-load-balancer-nlb-target-type: instance` secildiginde trafik loadbalancer üzerinden node --> kube-porxy --> pod yolunu izler. ama bu ip olursa nodeport kullanilmaz ve dogrudan pod ip'sine yonelir istekler. 
	* instance Fargate icin kullanilmaz.
* curl --head -X GET --retry 30 --retry-all-errors --retry-delay 15 --connect-timeout 30 --max-time 60 \
  -k $(kubectl get service -n ui ui-nlb -o jsonpath="{.status.loadBalancer.ingress[*].hostname}")
	* nlb'nin ayaga kalktigini kontrol etmek icin. 
* ![[Pasted image 20261017154647.png]]
	* Yukaridaki ornekte yesil ve pempe servisler istekleri nlb --> np --> kubeproxy --> svc -->pod seklince iletmekte ama Targetgroup Type IP oldugunda istekler dogrudan lb --> pod seklinde ilerlemekte. 
* Daha once target-group-type 'i instance olarak verilen bir LoadBalencer tipi service icin yaratian targetgroup'lar ilgili obje degeri ip'ye cevrildiginde otomatik degismedi. ancak loadbalancer ve targetgroup silindikten sonra ilgili svc'nin yeniden uygulanmasi ile tekrar yaratildilar. 
## Ingress
* ALB [[host base routing]] ya da [[path base routing]] desteklemekte.
* [[TLS termination]]
* [[WebSockets]], [[HTTP/2]], AWS WAF ([[Web Application Firewall]]) integration, integrated [[access logs]], and health checks desteklemekte. 
* [[external-dns]] [[route53]] gibi dns kayıt yoneticilerindeki kayıtlarin [[k8s]] objeleri baglaminda yonetilmesini saglayan bir controller'dir. 
* ![[Pasted image 20261017182431.png]]
* ![[Pasted image 20261017182512.png]]
## Gateway API

* GatewayClass --> Gateway --> HTTPRoute
* HTTPRoute
	* spec.parentRefs --> Gateway'i refere eder. yani hangi Gateway'in kullanilacagini soyler HTTPRoute'a
	* spec.routes. backendRefs --> agirlikli yonlendirmeleri gosterir. 
	* ![[Pasted image 20261017205802.png]]
```
apiVersion: gateway.k8s.aws/v1beta1
kind: LoadBalancerConfiguration
metadata:
  name: retail-store-lb-config
  namespace: ui
spec:
  scheme: internet-facing
  sourceRanges: $SOURCE_RANGES
```
* Yukaridaki LoadbalancerConfiguration loadbalancer controller tarafindan izlenir ve ilgili loadbalance ayaga kaldirilir. Ancak . Gateway'de de LoadbalanceConfiguration'a bir referans yapilir. 
* bir generic yani ns tanimi olmayan yaml'i kubectl ile apply ederken -n ile ns'i belirterek uyguladigimizda o generic yaml belirtilen ns 'e uygulanir.


https://catalog.us-east-1.prod.workshops.aws/join?access-code=26bc-0f5acb-29

Access Code: 26bc-0f5acb-29