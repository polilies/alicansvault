Upgrade steps;
controlplane upgrade
add-on upgrade
nodegroup upgrade
	staging-ondemand
	 dev-ondemand
	 
ebs-csi driver
karpenter
efs-csi driver 

NodeGrooup
![[Pasted image 20260212171250.png]]

security Group ekran goruntuleri;

Notlar:
* Terragrunt node yükseltme isleminde aws de ilgili nodegroup nodeunu oldurdugunde  geri kaldirirken volume de (ebs)
* Coredns outoscaling configurasyonu. buyuk yapilarda ihtiyac artmasi halinde. her 3 ya da 5 node da 1 pod ayaga kaldir istegi yapilabilyor. aws
* terragrunt apply --> ilgili degisikleri yaptiktan sonra apply yeni ayarlarin hemen uygulanmasini sagliyor. 
* https://github.com/kubernetes-sigs/aws-load-balancer-controller
* efs-csi (folder) > terragrunt apply
* karpenter crdlerinin de helm dısinda yenlenmeleri gerekiyor. chatden paylasilmadi
	* kubectl apply -f https://raw.githubusercontent.com/aws/karpenter-provider-aws/v1.9.0/pkg/apis/crds/karpenter.sh_nodepools.yaml
	* kubectl apply -f https://raw.githubusercontent.com/aws/karpenter-provider-aws/v1.9.0/pkg/apis/crds/karpenter.sh_nodeclaims.yaml
	* kubectl apply -f https://raw.githubusercontent.com/aws/karpenter-provider-aws/v1.9.0/pkg/apis/crds/karpenter.k8s.aws_ec2nodeclasses.yaml
```
iam_role_policy_statements = [  
    {  
      effect    = "Allow"  
      actions   = [  
        "iam:ListInstanceProfiles",  
        "iam:GetInstanceProfile"  
      ]  
      resources = ["*"]  
    }  
  ]
```
* terragrunt run-all plan
* karpenter in kaldirdigi nodelari nodeclaim ec2 da actigi nodelara tekabul ediyor. bunu silince node da siliniyor. karpenter bu crdleri etcd de tutuyor bu sekilde. ama kubectl le de silinebiliyor. 
* terragrunt apply yaparken ilgili folderin altina gidilir

Not: Eger pod replica > 1 ve farkli nodelara dagilmis durumda olurlarsa rolling update de zero downtime yasanabilir. Bu bu sekilde mümkün. aws in upgrade asamasinda rolling update yapmasi kesinti olusmasini azaltir bu sekilde. 

kubectl get nodes -l eks.amazonaws.com/nodegroup=eks-apm-20250703085152448000000001 //yalnizce ilgili label a sahip nodelari getirir.

kubectl cordon nodes -l eks.amazonaws.com/nodegroup=eks-apm-20250703085152448000000001  // ilgili labela sahip nodelari cordonluyor.  (cordon bu node a pod atamasi yapma demek)


-----------------------------------------------------------------------
16.10.2026
#  Beefull EKS cluster upgrade Hazirlik
	Add-ons
		Amamazon EKS Pod Identity Agent
			v.1.3.4-eksbuild.1
		 Amazon VPC CNI
			 v1.19.2-eksbuild.1
		 CoreDNS
			 v1.11.4-eksbuild.1
	 EKS Cluster info




