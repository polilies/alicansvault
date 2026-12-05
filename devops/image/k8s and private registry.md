* docker run -d -p 5000:5000 --name docker-registry --restart unless-stopped registry:2.7
* /etc/docker/daemon.json must be added the below config
```
{
  "insecure-registries": ["registry.inavitas.internal:5000"]
}
```
* [[kubectl]] set [[image]] deployment/inavitas-alarm-management inavitas-alarm-management=registry.inavitas.internal:5000/inavitas/inavitas-alarm-management:v1.17.7 -n avvms     editing the yaml file won't work thus we set the image that way.
* create containerd default config
```
containerd config default > /etc/k0s/containerd.toml
```
* to make it can access to the registry insecure 
```
[plugins."io.containerd.grpc.v1.cri".registry.mirrors."registry.inavitas.internal:5000"]
    endpoint = ["http://registry.inavitas.internal:5000"] 
```
* test the registry
```
curl -X GET http://10.164.32.199:5000/v2/_catalog
curl -X GET http://10.164.32.199:5000/v2/inavitas/react-web-app/tags/list
```
* kısa yoldan kaydettigimiz image: nginx aslinda default bir on ek barindiriyor. which is library
* image: library/nginx
* image: docker.io/library/nginx
* image: registry/user(account)/image(repository)
* google's registry is gcr.io
* 
* hello