### Install Docker

```sh
> curl -L -o ./install-docker.sh "https://get.docker.com"
> chmod +x ./install-docker.sh
> ./install-docker.sh
> sudo usermod -aG docker $USER
```

### Install K3D

Firs install k3d on your system with:

```sh
> curl -s https://raw.githubusercontent.com/rancher/k3d/main/install.sh | bash
```

### Install kubectl

Also need install kubernetes client in order to manage cluster

```sh
> curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
> chmod +x ./kubectl
> sudo mv ./kubectl /usr/local/bin/kubectl
> kubectl version --client
```

### Install Helm

Due we will use helm for some deploymens is recomended you also install it.

```sh
> curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
> chmod +x ./get_helm.sh
> ./get_helm.sh
```

### Install Lens

This tool is not mandatory, but helps to inspect cluster without install kubernetes dashboard

just go to <https://k8slens.dev/> and download it for your system

This tool make use of prometheus if is avaliable on cluster.

You also can use other tools to inspect cluster as vscode plugin for kubernetes `ms-kubernetes-tools.vscode-kubernetes-tools`.


![Lens](assets/lens.png)