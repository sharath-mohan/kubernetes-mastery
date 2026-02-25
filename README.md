kubernetes is the orchestration system for containers

Kubectl - kubernetes command line tool

node - single server in kubernetes cluster

kubelet - kubernetes agent running on each node

control plane - master nodes

```mermaid
graph TD
  subgraph "Control Plane"
    API[API Server]
    ETCD[(etcd)]
    SCH[Scheduler]
    CM[Controller Manager]
    Docker
    CoreDNS
  end

  subgraph "Node"
    Kubelet
    Kube-proxy
    Runtime[Container Runtime]
    Pods
  end

  Kubectl --> API
  API --- ETCD
  API --- SCH
  API --- CM
  API --- Kubelet
  API --- Docker
  API --- CoreDNS
  Kubelet --- Runtime
  Runtime --- Pods
```

## main commands

- kubectl run
- kubectl create
- kubectl apply

in this example i am using minikube to create a cluster

# start minikube

minikube start

## add bash alias

alias kubectl='minikube kubectl --'

## check kubectl version

kubectl version
