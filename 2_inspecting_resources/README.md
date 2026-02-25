list our common resouces

kubectl get all

## get deployments with wide output

other formats: json, yaml
kubectl get deployments my-apache -o wide

## inspecting resources

kubectl describe deployment my-apache

minikube kubectl -- logs my-apache-9fb9d46d5-9fcsc

## watch for changes

kubectl get pods -w

## get events

kubectl get events --watch-only

## get logs

kubectl logs deployment/my-apache --follow --tail 1

## stren

its a tool that can be used to debug and inspect the cluster
