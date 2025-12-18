# KRO Demo

This demo deploys the Radius Todolist demo application using KRO. The first part of the demo uses only Kubernetes resources with a Kind cluster. The second part deploys resources using Azure Service Operator on AKS.

## Part 1: Kind

### Setup cluster

Create a Kind cluster:

```bash
kind create cluster -n kro-test
```

Install KRO:

```bash
helm install kro oci://registry.k8s.io/kro/charts/kro \
  --namespace kro-system \
  --create-namespace
```

Create the Resource Graph Definitions:

```bash
kubectl apply -f webservice-rgd.yaml
kubectl apply -f postgresql-rgd.yaml
```

Check the status of each RGD. The topological order should be populated. The output should be similar to:

```bash
$ kubectl get rgd -o wide
NAME         APIVERSION   KIND         STATE    TOPOLOGICALORDER                                AGE
postgresql   v1alpha1     PostgreSQL   Active   ["volume","deployment","service","configmap"]   20s
webservice   v1alpha1     Webservice   Active   ["deployment","service"]                        20s
```

### Deploy Todolist

Create a secret for the database. The secret must be created imperatively in order to pass in an openssl generated password.

```bash
kubectl create secret generic postgres-creds \
  --from-literal=USERNAME="postgres" \
  --from-literal=PASSWORD="$(openssl rand -base64 32 | base64 | tr -d '\n')"
```

Deploy the Todolist application:

```bash
kubectl apply -f todolist.yaml
```

Monitor the Pods as they come online:

```bash
watch kubectl get pods
```

Once the Pods are running, set up port forwarding to the Todolist application:

```bash
kubectl port-forward svc/todolist-svc 3000:3000
```

## Part 2: Azure

### Create AKS cluster

Create a Resource Group and AKS cluster:

```bash
az group create --location northcentralus --resource-group aks-kro-test
az aks create --resource-group aks-kro-test --name aks-kro-test --generate-ssh-key --node-count 1 --node-vm-size Standard_B2as_v2 --os-sku AzureLinux
az aks get-credentials --resource-group aks-kro-test --name aks-kro-test
```

### Install ASO

Certificate Manager is a prerequisite:

```bash
kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.18.2/cert-manager.yaml
```

Install Azure Service Operator (notice that `dbforpostgresql.azure.com/*` must be included):

```bash
helm repo add aso2 https://raw.githubusercontent.com/Azure/azure-service-operator/main/v2/charts
helm upgrade --install aso2 aso2/azure-service-operator \
  --create-namespace \
  --namespace=azureserviceoperator-system \
  --set crdPattern='resources.azure.com/*;containerservice.azure.com/*;keyvault.azure.com/*;managedidentity.azure.com/*;eventhub.azure.com/*;dbforpostgresql.azure.com/*'
```

If you get an `failed to call webhook` error, wait a few seconds and try `helm upgrade` again.

Create an Azure service principal:

```bash
export AZURE_SUBSCRIPTION_ID=`az account show | jq  -r '.id'`
az ad sp create-for-rbac --role Owner --scope /subscriptions/$AZURE_SUBSCRIPTION_ID > azure-credentials.json
```

Set environment variables from the service principal:

```bash
export AZURE_CLIENT_ID=`jq -r .'appId' azure-credentials.json`
export AZURE_CLIENT_SECRET=`jq -r .'password' azure-credentials.json`
export AZURE_TENANT_ID=`jq -r .'tenant' azure-credentials.json`
```

Create a Kubernetes Secret for ASO to authenticate to Azure with:

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: aso-controller-settings
  namespace: azureserviceoperator-system
type: Opaque
stringData:
  AZURE_SUBSCRIPTION_ID: "$AZURE_SUBSCRIPTION_ID"
  AZURE_TENANT_ID: "$AZURE_TENANT_ID"
  AZURE_CLIENT_ID: "$AZURE_CLIENT_ID"
  AZURE_CLIENT_SECRET: "$AZURE_CLIENT_SECRET"
  AZURE_CLOUD_ENVIRONMENT: "AzurePublicCloud"
EOF
```

You can verify the Secret values using this command:

```bash
kubectl -n azureserviceoperator-system get secret aso-controller-settings -o json | jq -r '.data | to_entries[] | "\(.key)=\(.value | @base64d)"'
```

### Install KRO

Install KRO:

```bash
helm install kro oci://registry.k8s.io/kro/charts/kro \
  --namespace kro-system \
  --create-namespace
```

Create the Resource Graph Definitions:

```bash
kubectl apply -f webservice-rgd.yaml
kubectl apply -f postgresql-rgd-azure.yaml
```

Check the status of each RGD. The topological order should be populated. The output should be similar to:

```bash
$ kubectl get rgd -o wide
NAME         APIVERSION   KIND         STATE    TOPOLOGICALORDER                                          AGE
postgresql   v1alpha1     PostgreSQL   Active   ["resourceGroup","database","firewallRule","configmap"]   131m
webservice   v1alpha1     Webservice   Active   ["deployment","service"]                                  131m
```

### Deploy Todolist

Create a secret for the database. The secret must be created imperatively in order to pass in an openssl generated password.

```bash
kubectl create secret generic postgres-creds \
  --from-literal=USERNAME="postgres" \
  --from-literal=PASSWORD="$(openssl rand -base64 32 | base64 | tr -d '\n')"
```

Deploy the Todolist application:

```bash
kubectl apply -f todolist.yaml
```

Monitor the resources as they come online:

```bash
watch kubectl get all,ResourceGroup,flexibleserver,flexibleserversfirewallrule,configmap  -l kro.run/owned=true
```

Once the resources are all ready, set up port forwarding to the Todolist application:

```bash
kubectl port-forward svc/todolist-svc 3000:3000
```

## Cleanup

Delete the Kind cluster:

```bash
kind delete cluster -n kro-test
```

Delete the Azure Resource Groups

```bash
az group delete --resource-group aks-kro-test
az group delete --resource-group postgres-rg
```