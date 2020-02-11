Installing Azure CLI for MAC user

>> brew install azure-cli

Login to Azure via CLI

>> az login --tenant < tenant id >

< tenant id > can be found from the Azure portal, Azure Active Directory >> Overview >> Tenant ID

Set the subscription using below command

>> az account set --subscription "subscription name"

get the list of subscription using below command

>> az account list

to get the view of the subscription that is set to use

>> az account show

get the aks config locally

>> az aks get-credentials -n < resource name > -g < resource group >

Command to get the Pods information with its namespace

>>kubectl get pods -A

Command to get the config name inside the namespace logging

>>kubectl get cm -n logging

Command to get the config file as yaml output into local

>>kubectl get cm -n logging < Config name > -o yaml

>>kubectl get cm -n logging < Config name > -o yaml > xyz.yaml

Command to edit the config file directly inside the namespace

>>kubectl edit cm -n logging < Config name >

Deleting the pod will redeploy the pod inside the AKS namespace with new configuration

>>kubectl delete pod < pod name > -n < namespace >


