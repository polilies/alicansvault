[[public key]] in karsi tarafin ~/.ssh/authorized_keys e yazilmasi sonrasi ssh isteginde -i ile private key belirtilerek baglanilmasi gerekiyor. Bunun nedeni ssh servisinin yalnizca id_rsa ya da ed_2569 gibi dosyalara bakiyor olmasi. Farkli isimlendirilmis private keylerin .ssh/config file icinde alttaki gibi tanimlanmalari gerekiyor.
```
Host myserver
    HostName 192.168.1.10
    User myuser
    IdentityFile ~/.ssh/myserver_key
```
```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/inavitas-ansible-public
```
bir usttteki yontemde de ssh deneyecegi keyleri eklemis oluyor. Ancak bu bildigim kadariyla temporary.

