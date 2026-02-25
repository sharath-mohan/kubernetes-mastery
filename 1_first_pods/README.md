## create a pod

kubectl run nginx --image nginx:alpine

## check the pod

kubectl get pods

## delete the pod

kubectl delete pod nginx

Pods: Why do they exists?
unlike docker, you can't create a container directly in kubernetes

## create a deployment

kubectl create deployment nginx --image nginx:alpine

## check the deployment

kubectl get deployments

this creates the pods and replica set

## delete the deployment

kubectl delete deployment nginx

## create a deployment with 3 replicas

kubectl create deployment my-apache --image httpd:alpine --replicas 3

## add replicas to the deployment

kubectl scale deployment my-apache --replicas 5

## get all resources

kubectl get all
