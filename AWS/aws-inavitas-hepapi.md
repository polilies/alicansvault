* nat gateway
* elasticIP (upgradelerde node IP degisikliginde dahi sorun yasanmiyor. cunki disariya bu nat ip üzerinden cikiliyor ve kullanicilar ile bu paylasilabiliyor. )
* subnet bazinda podlar da ilgilli subnetten ip aliyor. 
* ![[Pasted image 20260310161935.png]]
* cluster ücreti x6 olmakta extended support da
* Hepapi Oguzhan kibarlık ve dunya gorusu anlaminda benim gibi sanki. 
* node updatelerinde ebs. volumeun yeni makinelerde baglanmasi anlaminda yeni makinelerde ayaga kalkan podlarin talep etmesi ile csi driverlari yardimi ilerletilmekte. Buna derinlemesine bakilabilir. 
* karpenter sadece pending de pod kaldiginda ayaga kaldiriyor node. 
* karpenter da distruption configuration, node larin gereksiz ise olmasini saglayan yapi
* karpenter bir deployment o nedenle rancher üzerinde gorulebilir. 
* karpenter pod loglarinda sorun anlasilabilmekte
* nodeClaim 
* ec2NodeClass:devops
* 10.213.94.168

```
  disruption:
               

consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 4m
 
```
* ![[Pasted image 20260310165259.png]]
* budgets
	* node ayarlarinda %50 gibi deger direk karpenter ayarlarindan girildi. pod da olabilir
* node labellarinda karpenter.k8s gibi bisey gorursek bunu karpenter yonetiyor demekdir. 
* nodeClass nodepool labelleri de farklı karpenterların farklı ortamlar için yönetilenlerin ayrımını sağlıyor.
* Karpenter'da consolidation özelliği iki ayrı node kaynağını birleştirme üzerine calisan bir mekanizma.
* nodeClaim ucurulunca node da ucuyor sanirim karpenter tarafinda ama nasil isliyor. 
	* nodeClaim nerde calisiyor. 
* karpenter annotationlarina do not distrubt ekleyerek distrubt etmemesi saglanabilmekte. Bu annotation nereye eklenmekte.
* k get karpenter
* ![[Pasted image 20260310172241.png]]
* ![[Pasted image 20260310172332.png]]
* karpenter aws-csi driver in volume mountunun silinmesini bekliyor. bu da node un silinmeden beklemesine neden oluyor. 
* [https://karpenter.sh/docs/concepts/disruption/#termination-controller](https://karpenter.sh/docs/concepts/disruption/#termination-controller "https://karpenter.sh/docs/concepts/disruption/#termination-controller")
* kubectl get volumeattachments.storage.k8s.io 
* 