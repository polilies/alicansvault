
https://catalog.us-east-1.prod.workshops.aws/join?access-code=85bd-0ad594-69

![[Pasted image 20261103201225.png]]

![[Pasted image 20261103201619.png]]

![[Pasted image 20261103202238.png]]

![[Pasted image 20261103202447.png]]

![[Pasted image 20261103202622.png]]


![[Pasted image 20261103202804.png]]


- DNS bazli kontrollardan dolayi Threat cotor'leri direk olarak kotu niyetli sunucu IP'lerine gitmeye calisirlar. 
- 
![[Pasted image 20261103204034.png]]

![[Pasted image 20261103204141.png]]
![[Pasted image 20261103204402.png]]

![[Pasted image 20261103204848.png]]



surikata kullaniliyor under the hood

![[Pasted image 20261103205240.png]]

AWS'in attacklari anlayabilmek icin ortamlara attigi honwypot sunucular var vulnerable olan. 

AWS managed rules sayesinde dünyanin herhangi bir yerinde meydana gelen bir olay fark edildiginde diger kullanicilarinda rule olarak kullanimina acilmakta. 

Alert loglari üretiyorlar. s3 ya da kendi monitoring tooluna aktarabilirsin , cloudwatch da olabilir. 

Diger vendorlarinda managed rule larini kullanma sansiniz var. network firewall icin

![[Pasted image 20261103210150.png]]

![[Pasted image 20261103210314.png]]

![[Pasted image 20261103210636.png]]

![[Pasted image 20261103210712.png]]

birden fazla account bile olsa merkezi network firewall calismakta. 
Burda mesele routingleri yapmak. Routing cok compleks ilk seferde. 

![[Pasted image 20261103211327.png]]

![[Pasted image 20261103211646.png]]

bir müsteri icin eklenen bir kural tüm müsteriler icin güncellenerek kullanilmakta tüm network firewalllarda. collective pretection metodology

![[Pasted image 20261103212551.png]]

![[Pasted image 20261103212853.png]]

![[Pasted image 20261103213227.png]]

•[Real-time malware defense: Leveraging AWS Network Firewall active threat defense](https://aws.amazon.com/blogs/security/real-time-malware-defense-leveraging-aws-network-firewall-active-threat-defense/)

•[Simplify cloud security with managed rules from AWS Marketplace for AWS Network Firewall](https://aws.amazon.com/blogs/security/simplify-cloud-security-with-managed-rules-from-aws-marketplace-for-aws-network-firewall/)

•[From log analysis to rule creation: How AWS Network Firewall automates domain-based security for outbound traffic](https://aws.amazon.com/blogs/security/from-log-analysis-to-rule-creation-how-aws-network-firewall-automates-domain-based-security-for-outbound-traffic/)

•[TLS inspection configuration for encrypted egress traffic with AWS Network Firewall](https://aws.amazon.com/blogs/security/tls-inspection-configuration-for-encrypted-egress-traffic-and-aws-network-firewall/)

•[TLS inspection configuration for encrypted ingress traffic with AWS Network Firewall](https://aws.amazon.com/blogs/security/tls-inspection-configuration-for-encrypted-traffic-and-aws-network-firewall/)

•[Securing Egress Architectures with Network Firewall Proxy](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-egress-architectures-with-network-firewall-proxy/)


-----------------------------------------------------------------------
DNS Firewall

![[Pasted image 20261103214934.png]]

![[Pasted image 20261103215855.png]]

![[Pasted image 20261103221351.png]]

![[Pasted image 20261103222045.png]]

------------------------------------------------------------------------
![[Pasted image 20261104143847.png]]

https://docs.aws.amazon.com/network-firewall/latest/developerguide/tgw-firewall.html

