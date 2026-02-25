a service is stable address for pod(s)

kuberctl expose can create a service

CoreDNS allows us to resolve services by name

types of services

- ClusterIP
- NodePort
- LoadBalancer
- ExternalName

clusterip - default

- single, internal virtual ip
- only accessible from within the cluster
- pods can access each other by name

NodePort

- High port on each node
- accessible from outside the cluster

LoadBalancer

- Cloud provider load balancer
- accessible from outside the cluster

ExternalName

- maps to external service

> another way to expose a service is ingress
> this is specifically for http/https

create deployment httpenv --image=bretfisher/httpe
nv

kubectl -- expose deployment httpenv --port 8888

minikube kubectl -- run tmp-shell --rm -it --image bretfisher/netshoot
-- bash
to the container and put in
curl httpenv:8888

Node port example
kubectl -- expose deployment httpenv --port 8888 --name httpenv-np --type NodePort

10.97.250.104 <none> 8888:31530/TCP 4s

8888 is pod port and 31530 is exposed

now you can curl the node ip and port

curl localhost:31530

> incase of minikube use minikube ip

minikube ip

curl <minikube ip>:31530

creating a node port will create a cluster ip

and creting a load balancer will create a cluster ip and node port

its goes up the hierarchy

minikube kubectl -- expose deployment httpenv --port 8888 --name httpenv-lb --type LoadBalancer

Will work only in cloud env . docker desktop not in minikube
