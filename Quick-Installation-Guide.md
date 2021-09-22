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

`Set-ExecutionPolicy Bypass -Scope Process -Force; `iex ((New-Object System.Net.WebClient).DownloadString('http://chocolatey.org/install.psl'))` 

Execute the following command:
- Install 'Curl' using the following command 
`$choco install curl`
- Install 'Kubernetes' using the following command 
`$choco install kubernetes-cli`
- Install 'Helm' using the following command
`$choco install kubernetes-helm`
- Install 'git' using the following command
`$choco install git`
