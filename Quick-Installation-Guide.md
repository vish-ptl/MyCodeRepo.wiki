## Assumptions
- Ability to install application on a Kubernetes Cluster
- Internet access from the Kubernetes node
- Access to Quay and Docker repositories is available
## Pre-requisites
You should have internet access and should be able to access github.com, docker.io and quay.io. You should have the following tools installed.
- Choco package manager
- Curl
- kubectl-cli
- kubectl-helm
- git
- login to "www.github.com"
## If you are using Windows machine
Execute the following command in Powershell (running in administrator mode)

`Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('http://chocolatey.org/install.psl'))` 

Execute the following command:
- Install 'Curl' using the following command 
`$choco install curl`
- Install 'Kubernetes' using the following command 
`$choco install kubernetes-cli`
- Install 'Helm' using the following command
`$choco install kubernetes-helm`
- Install 'git' using the following command
`$choco install git`

## If you are using Linux machine 
- install-using-native-package-management following the instructions provided in 
`https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/`
- Install helm using the following the instructions provided in 
`https://helm.sh/docs/intro/install/` and follow the instruction provided below
- Install 'git' using the following command
`$choco install git`

## Pre-installation steps
1) You should have access to a kubernetes cluster with at least 2 nodes, with each node having 8 CPU + 32 GB RAM
2) Ensure that the kubeconfig file is named as "config" and is copied to .kube folder in your machine
3) You should have the NGINX Ingress Controller already available in the cluster; if not, install the same using the following instructions.
4) Check whether 'cert-manager' already installed in the cluster or not by running `$kubectl get pods --namespace cert-manager`
5) If not installed, you the following commands to install the 'cert-manager'
- `$kubectl create namespace cert-manager`
- `$helm repo add jetstack https://charts.jetstack.io`
- `$helm repo update`
- `$helm install cert-manager jetstack/cert-manager --set installCRDs=true -n cert-manager` _Note: This command installs cert-manager_