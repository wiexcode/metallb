Prerequisites
A Kubernetes cluster (v1.13.0 or newer) without a cloud provider (i.e., --cloud-provider=external or not set)

A cluster network CNI that is compatible with MetalLB (Calico, Flannel, Weave, etc.)

kubectl configured to communicate with your cluster

A range of free IP addresses on your local network to assign to LoadBalancer services




* install

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.5/config/manifests/metallb-native.yaml

kubectl get pods -n metallb-system

kubectl get all -n metallb-system


kubectl get ipaddresspool --all-namespaces
kubectl describe ipaddresspool --all-namespaces


