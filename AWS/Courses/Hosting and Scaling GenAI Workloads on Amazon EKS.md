
![[Pasted image 20261007193805.png]]

![[Pasted image 20261007194033.png]]

![[Pasted image 20261007194206.png]]

![[Pasted image 20261007194405.png]]

![[Pasted image 20261007194629.png]]

![[Pasted image 20261007195026.png]]

![[Pasted image 20261007195146.png]]

![[Pasted image 20261007200523.png]]


nodepool ve nodeclass kavramlari karpentera mi ait

![[Pasted image 20261007201211.png]]

Aws Aoute mode da SOCI secildiginde AMI larda icinde nvdia driverlarini falan barindirian OS AMI larini secip kaldiriyor. keza bunlar NVMe diskler seciyorlar hizli ayaga kalkmalari olsun diye. cunki image lar onlarca iGB büyüklüğünde.

![[Pasted image 20261007201803.png]]

kubectl get nodeclass gpu -o yaml | grep -A 3 capacityReservationSelectorTerms

capacity blocks ML on aws / her istedigimizde AI GPU kullanim icin kapasite bulabilir miyiz her region da. 
![[Pasted image 20261007233405.png]]
