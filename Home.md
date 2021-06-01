# Welcome to the labs wiki!
This Lab Setup is purely for education purpose. It has some secrets exposed in the code. It should NOT be used in any other environment.

## Setting up Kubernetes Cluster
```
$cd labs/k8s
$./kubernetes_cluster.sh create
```
## Setting up some helm charts (ArgoCD, KeyCloak & Vault)
```
$cd terraform/helm
$ terraform apply
```
## Accessing Vault from local Laptop.
All the services are using the NodePort and hence can be accessed from the local laptop using the IP address of hostname of any node.
Please update /etc/hosts in local laptop to point to the nodes. The IP Address might be different in your case
```
10.91.73.130    node01
10.91.73.178    node02
```
Now the services can be accessed using the following URLs:
```
ArgoCD Server URL: https://control-plane:30443/ or https://node01:30443/ or https://node02:30443/
HashiCorp Vault URL: http://node01:30082/ or http://node02:30082/ or http://control-plane:30082/
KeyCloak URL: https://node01:30443/ or https://node02:30443/ or https://control-plane:30443/
```
##
NOTE: This Lab setup will modify your local ~/.kube/config to communicate with the lab's kubernetes cluster.