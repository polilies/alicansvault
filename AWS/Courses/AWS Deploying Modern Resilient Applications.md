![[Pasted image 20260924210605.png]]
Veri ekledikce ganisler , silersen kücülür. 
Tüm AZ'kerden erisilebilir. 
Otomarik olarak Tier ugulanir. cok kullanilirsa Tier isiniz, ya da az kullanilirsa sogur. 
Provisioning gerekmez. 
Her yerden erisilebilir. 
EC2 instance Lambda  vs baglanabilir. 
Throughput  kullanima gore adeptive ilerlemekre. 10mb ya da 50GB hepsi ihtiyaca gore desteklenmeskte. 
* Accountlar arasi ve regionlar arası veri replicasyonu soz konusu. EFS Replication il anilmakta. 
![[Pasted image 20260924211927.png]]

* read and write operations icin ms seviyesinde bir hiz soz konusu
* ![[Pasted image 20260924212102.png]]
* https://catalog.us-east-1.prod.workshops.aws/join?access-code=b552-070f1d-c1
* Acces Code : b552-070f1d-c1
* ![[Pasted image 20260924213355.png]]
* ![[Pasted image 20260924213603.png]]
* ![[Pasted image 20260924213714.png]]
* ![[Pasted image 20260924213804.png]]
* ![[Pasted image 20260924213913.png]]
* ![[Pasted image 20260924214319.png]]
* ![[Pasted image 20260924214441.png]]
* aws eks create-addon --cluster-name $PRI_CLUSTER_NAME --addon-name eks-pod-identity-agent
* aws eks describe-addon --cluster-name $PRI_CLUSTER_NAME --addon-name eks-pod-identity-agent --query 'addon.status' --output text
* ![[Pasted image 20260924214658.png]]
* [

## Step 2: Create the IAM role and Pod Identity association

](https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/2-eks-integration-with-efs/2-3-eks-pod-identity#step-2:-create-the-iam-role-and-pod-identity-association)
export role_name=AmazonEKS_EFS_CSI_DriverRole

eksctl create podidentityassociation \
    --service-account-name efs-csi-controller-sa \
    --namespace kube-system \
    --cluster $PRI_CLUSTER_NAME \
    --role-name $role_name \
    --permission-policy-arns arn:aws:iam::aws:policy/service-role/AmazonEFSCSIDriverPolicy

eksctl get podidentityassociation --cluster $PRI_CLUSTER_NAME --namespace kube-system

![[Pasted image 20260924215051.png]]

![[Pasted image 20260924215114.png]]

aws eks create-addon --cluster-name $PRI_CLUSTER_NAME --addon-name aws-efs-csi-driver

aws eks describe-addon --cluster-name $PRI_CLUSTER_NAME --addon-name aws-efs-csi-driver

cat ~/dr-with-eks-efs/workshop/pri_sc.yaml
	apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: ${PRI_EFS_ID}
  directoryPerms: "700"
  gidRangeStart: "1000" # optional
  gidRangeEnd: "2000" # optional
  basePath: "/dynamic_provisioning" # optional
  subPathPattern: "${.PVC.namespace}/${.PVC.name}" # optional
  ensureUniqueDirectory: "false" # optional

* echo $PRI_EFS_ID
envsubst < ~/dr-with-eks-efs/workshop/pri_sc.yaml | kubectl apply -f -

* kubectl apply -f ~/dr-with-eks-efs/workshop/pvc.yaml

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: efs-app-claim                    # Name of the PVC, referenced by the Deployment
spec:
  accessModes:
    - ReadWriteMany                       # Multiple Pods can read/write simultaneously (EFS supports this)
  storageClassName: efs-sc                # References the StorageClass we just created
  resources:
    requests:
      storage: 1Gi
```


![[Pasted image 20260924215831.png]]

k get storageclass
k get pv

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: efs-app
  name: efs-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: efs-app
  template:
    metadata:
      labels:
        app: efs-app
    spec:
      containers:
      - name: web-container
        image: public.ecr.aws/docker/library/httpd:latest
        volumeMounts:
          - name: persistent-storage
            mountPath: /usr/local/apache2/htdocs/
      volumes:
        - name: persistent-storage
          persistentVolumeClaim:
            claimName: efs-app-claim
---
apiVersion: v1
kind: Service
metadata:
  name: efs-app-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
      name: http
  selector:
    app: efs-app
```

kubectl apply -f ~/dr-with-eks-efs/workshop/application.yaml
kubectl get deployment,pvc,svc
![[Pasted image 20260924220326.png]]

Pod=$(kubectl get pods | grep "efs-app" | awk 'NR==1{print $1}')
kubectl exec -it $Pod -- sh

echo "Let's test EFS across regions !" > /usr/local/apache2/htdocs/index.html
exit

export APPURL=$(kubectl get svc efs-app-service -o jsonpath="{.status.loadBalancer.ingress[*].hostname}")
echo $APPURL

aws eks update-kubeconfig --name $PRI_CLUSTER_NAME --region $PRI_REGION

apt-get update
apt-get install fio

cd /usr/local/apache2/htdocs/

Run fio bencmark to generate load on the EFS

fio --randrepeat=1 --ioengine=libaio --direct=1 --gtod_reduce=1 --name=fiotest2 --filename=testfio2 --bs=1M --iodepth=16 --size=5G --readwrite=read --numjobs=4 --group_reporting --runtime=180

![[Pasted image 20260924221302.png]]

aws efs describe-replication-configurations --file-system-id $PRI_EFS_ID --region $PRI_REGION --query 'Replications[].Destinations[].Status' --output text

![[Pasted image 20260924222612.png]]

![[Pasted image 20260924222728.png]]

![[Pasted image 20260924222812.png]]

aws efs --region $DR_REGION delete-replication-configuration --source-file-system-id $PRI_EFS_ID

aws eks update-kubeconfig --name $DR_CLUSTER_NAME --region $DR_REGION

DR Site islemleri

echo $DR_EFS_ID
envsubst < ~/dr-with-eks-efs/workshop/dr_sc.yaml | kubectl apply -f -
kubectl apply -f ~/dr-with-eks-efs/workshop/pvc.yaml
kubectl apply -f ~/dr-with-eks-efs/workshop/application.yaml

kubectl get deployment,pvc,svc

export APPURL=$(kubectl get svc efs-app-service -o jsonpath="{.status.loadBalancer.ingress[*].hostname}")
echo $APPURL

Pod=$(kubectl get pods | grep "efs-app" | awk 'NR==1{print $1}')
kubectl exec -it $Pod -- sh

echo "We have now successfully failed over to the DR region!" > /usr/local/apache2/htdocs/index.html
exit



![[Pasted image 20260924223344.png]]

![[Pasted image 20260924223408.png]]

![[Pasted image 20260924223559.png]]

![[Pasted image 20260924223702.png]]

aws efs put-lifecycle-configuration \
--file-system-id $DR_EFS_ID \
--lifecycle-policies "[{\"TransitionToIA\":\"AFTER_60_DAYS\"},{\"TransitionToPrimaryStorageClass\":\"AFTER_1_ACCESS\"},{\"TransitionToArchive\":\"AFTER_90_DAYS\"}]" \
--region $DR_REGION

aws efs put-lifecycle-configuration \
--file-system-id $DR_EFS_ID \
--lifecycle-policies "[{\"TransitionToIA\":\"AFTER_60_DAYS\"},{\"TransitionToPrimaryStorageClass\":\"AFTER_1_ACCESS\"}]" \
--region $DR_REGION

aws efs update-file-system --file-system-id $DR_EFS_ID --throughput-mode provisioned --provisioned-throughput-in-mibps 16 --region $DR_REGION

aws efs describe-file-systems --file-system-id $DR_EFS_ID --region $DR_REGION --query 'FileSystems[0].{ThroughputMode:ThroughputMode,ProvisionedThroughput:ProvisionedThroughputInMibps}'


Not: 
	![[Pasted image 20260924235738.png]]
	
```
# Example commands — DO NOT RUN
aws efs update-file-system-protection --file-system-id $PRI_EFS_ID --replication-overwrite-protection DISABLED --region $PRI_REGION
aws efs create-replication-configuration --source-file-system-id $DR_EFS_ID --destinations Region=$PRI_REGION,FileSystemId=$PRI_EFS_ID --region $DR_REGION
```
Burada DR tarafinda file systemin kullanimi tamamlandiktan sonra, DR  ile primary arasinda olusan veri farkindan dolayi, DR'dan Primary tarafa replication başlatılmasi gerekmekte. Bunun icinde yukaridaki komutlarin ilkinde --replication-overwrite-protection DISABLED edilmekte. yani koruma kaldirilarak ikinci komut ile DR taraftan primary tarafa yazma replicasyon baslatilmakta. 

[

## Step 2: Delete Reverse Replication

Once the reverse replication is complete, delete it to make the primary file system writable again.


```
aws efs --region $PRI_REGION delete-replication-configuration --source-file-system-id $DR_EFS_ID
```

[

## Step 3: Re-establish Primary → DR Replication
		Restore the original replication direction to maintain disaster recovery readiness.

```

aws efs update-file-system-protection --file-system-id $DR_EFS_ID --replication-overwrite-protection DISABLED --region $DR_REGION
aws efs create-replication-configuration --source-file-system-id $PRI_EFS_ID --destinations Region=$DR_REGION,FileSystemId=$DR_EFS_ID --region $PRI_REGION
```


Deletion of resources

```
# Primary Region
aws eks update-kubeconfig --name $PRI_CLUSTER_NAME --region $PRI_REGION
kubectl delete svc efs-app-service --ignore-not-found
kubectl delete deployment efs-app --ignore-not-found
kubectl delete pvc efs-app-claim --ignore-not-found

# DR Region
aws eks update-kubeconfig --name $DR_CLUSTER_NAME --region $DR_REGION
kubectl delete svc efs-app-service --ignore-not-found
kubectl delete deployment efs-app --ignore-not-found
kubectl delete pvc efs-app-claim --ignore-not-found
```





![[Pasted image 20260925000520.png]]


 [https://github.com/aws-samples/dr-with-eks-efs](https://github.com/aws-samples/dr-with-eks-efs)

[[AWS Pod Identity Agent]]  EFS 'e özgü olmayip EKS icindeki diger iş yükleride ihtiyaca binaen AWS Apisine erismek amaci ile kullanabilmektedir.  



