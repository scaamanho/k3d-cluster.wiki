Welcome to the k3d-cluster wiki!
![LoadBalancer Cluster](https://raw.githubusercontent.com/scaamanho/k3d-cluster/master/assets/k3d-cluster-multi.webp)


```sh
> k3d cluster create test-cluster \
--api-port 6443 \
--port 8443:443@loadbalancer  \
--port 8080:80@loadbalancer \
--volume $(pwd)/k3dvol:/tmp/k3dvol \
--servers 3 --agents 3
```
