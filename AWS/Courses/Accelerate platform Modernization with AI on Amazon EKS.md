## Resource
https://catalog.us-east-1.prod.workshops.aws/workshops/daa2a765-04db-4399-aaa7-fddc8d07e9e1/en-US/00-start-workshop



![[Pasted image 20261008205148.png]]

![[Pasted image 20261008205343.png]]

![[Pasted image 20261008210011.png]]

![[Pasted image 20261008210433.png]]

Workshop link:- https://catalog.us-east-1.prod.workshops.aws/join?access-code=f921-098bd8-13 

  

Access code:- f921-098bd8-13
https://catalog.workshops.aws/platform-engineering-on-eks/en-US

Keycloak farkli uygulamalar arasında giris session'inin acik kaldigi surece tüm diger uygulamalarda gecerli olmasini saglamakta. ornegin argo, grafana ve backstage'in yer aldigi bir ortamda sadece argoya giris yapmak hepsine tekrar giris yapmadan girebilmeyi saglamakta. arka tarafta IAM gibi calismakta.  single-sign-on olarak calisiyor. 

kro --> kubernetes resourse Orchestrator

KRO
code ~/environment/platform-on-eks-workshop/gitops/addons/charts/kro/resource-groups/manifests/eks/rg-eks-vpc.yaml

backstage'den gidip bir s3 bucket olusturma adimlari calistirabiliyorsun. ack yaml'lari olusturuyor. sonra gitlab'a atiyor bunu. argocd burda olusturulan objeyi hemen aliyor ve cluster'a uyguluyor. sonra kro ya da ack icerde bu objeyi okuyarak üretilmesi gereken bucket'i aws api ile konusarak ürettiriyor. 
Cilgin. 

KubeVela

CrossPlane

![[Pasted image 20261008222929.png]]

## 2. Workshop

https://catalog.us-east-1.prod.workshops.aws/join?
access-code= f11b-061c68-b5

 ? Internal developer platform anlayisi
 * Bu modül, verimliliği ve geliştirici üretkenliğini artıran Dahili Geliştirici Platformları (IDP’ler) oluşturmaya odaklanarak Platform Mühendisliği’ni (PE) tanıtmaktadır.
 * Bileşenler
	 * Backstage
	 * Git
	 * Argo
* https://internaldeveloperplatform.org/
* ![[Pasted image 20261021110254.png]]
* GitOps Hub and Spoke Architecture
* KRO RGD's --> ResourceGraphDefinitions
* ACK CRD's
* EKS capability for ArgoCD nosyonunda argocd'ye AWS Identity Center üzerinden grouplar ve diger bilesenler üzerinden network ya da güvenlik kısıtlarina takilmadan fakrli ortamlardaki cluster'lari yonetme sansi vermekte.  https://docs.aws.amazon.com/eks/latest/userguide/argocd-comparison.html
	* Our EKS capabilities for Argo CD is configured to deploy these additional Kubernetes addons:

	- **Backstage** - An open-source platform for building developer portals
	- **GitLab** - A web-based DevOps platform that provides Git repository management
	- **Keycloak** - A robust open-source identity and access management (IAM) solution that is integrated into the IDP
	- **Amazon Managed Grafana** - A visualization tool that offers customizable dashboards for monitoring metrics, logs, and performance data across systems and services
	- **Argo Workflows** - A powerful workflow engine that enables the orchestration of complex CI/CD and data pipelines
	- **Argo Rollouts** - A progressive delivery controller that provides advanced deployment strategies like blue-green and canary deployments for Kubernetes
	- **Kargo** - A continuous promotion orchestration layer that complements Argo CD by streamlining multi-stage application promotion using GitOps principles
- argocd-sync
## Backstage
- Backstage spotify ekibi tarafindan gelistirilen ve CNCF'e devredilen bir arac. bazi araclari ve servisleri bir arada toplayan bir acik kaynak uygulama. amacı yazılım gelistirmeyi kolaylastirmak ve hizlandirmak. (streamline and accelarate)
- Backstage üzerinde yerlesik template ile ack configleri ile aws tarafinda PVC, subnet,region, kubernates version, add-on'larinin parametrelerini toplar ve git merge requestine donusturur. 
	- bir platform sorumlusu bu MR talebini onaylar. 
	- ARGOCD bu MR'i gorur ve sysncler. 
	- kro'da altta yatan tüm kaynaklari ACK araciligi ile yaratır. 
	- yeni cluster otomatik olarak tüm argocd'de register olur ve applicationlari calistirir. 
- 

## Managed grafana
- Sign in with SAML
- https://kro.run/docs/overview
- https://aws-controllers-k8s.github.io/docs/

## CrossPlane


## KubeVela

## Kiro Agent
```
Please use the kro ResourceGraphDefinition in ~/environment/platform-on-eks-workshop/gitops/addons/charts/kro/resource-groups/manifests/rg-s3-bucket.yaml
as a template and create a new kro ResourceGraphDefinition for DynamoDB tables.
The RGD should be named dynamodbtable.kro.run.
Use billingMode PAY_PER_REQUEST and the ACK DynamoDB controller Table CRD.
The schema should include DynamoDB-specific parameters for table creation (attributeName, attributeType) plus any common parameters from the S3 template.
Save the result to ~/environment/rg-dynamodb-gen.yaml
```



________________________________________________________________________

https://catalog.us-east-1.prod.workshops.aws/join?
access-code=eeda-0a3934-97

Public link
https://catalog.workshops.aws/platform-engineering-on-eks/en-US/10-platformengineering/11-platformengineering/005-section1-provisionenvironments


![[Pasted image 20261123203952.png]]

![[Pasted image 20261123214657.png]]

![[Pasted image 20261123214828.png]]

![[Pasted image 20261123215405.png]]


These three clusters were not created with Terraform or the AWS CDK. The workshop's AWS CloudFormation stack only creates the Code Editor instance, its VPC, the CloudFront and load balancer front door, and an AWS Systems Manager document that runs `task install` on the instance. Every EKS cluster is then created by Kubernetes controllers, in three stages:

![[Pasted image 20261123220912.png]]

1. **Bootstrap** — a temporary [kind](https://kind.sigs.k8s.io/)  cluster starts on the Code Editor instance with ACK, kro and External Secrets. It applies one `EksCluster` resource, and ACK calls the EKS API to create the hub `peeks-hub`, with Argo CD, kro and ACK running as managed EKS capabilities. The hub's Argo CD then installs the rest of the platform from Git.
2. **Spokes** — the install declares `peeks-spoke-dev` and `peeks-spoke-prod` in the `fleet-config` repository. The `clusters-kro` ApplicationSet on the hub turns each one into an `EksclusterWithVpc` resource, and the hub's kro and ACK create the VPC and the EKS cluster. This is the same path you follow in the optional walkthrough below.
3. **Self-adoption** — as the last install step, the hub's own `EksCluster` resource is committed to `fleet-config` and synced by a `hub-self-adoption` Argo CD application. The hub's kro and ACK adopt the existing cluster instead of recreating it, and the kind cluster is stopped. From then on the hub manages itself.
![[Pasted image 20261124144633.png]]

![[Pasted image 20261124145033.png]]

