The following steps with show you have to setup Cloud Bricks Gen AI Platform in your Azure environment.

## Perquisites

The following perquisites need to be prepared prior to setup process.

### Setting up required Azure providers
TBC

### Ensure you have an Azure Subscription and a Resource Group
Create or take a note of an existing Azure subscription and a resource group that will have the Azure Managed Application resource created when setting up the platform.
For the purpose of this documentation we will assume: 
* Resource group: `myResourceGroup`
* Subscription: `mySubscription` `00000000-0000-0000-0000-000000000000`

### Creating an Entra ID application
TBC

### Creating an Azure Managed Identity (OPTIONAL)

```
az identity create \
  --name myManagedIdentity \
  --resource-group myResourceGroup \
  --location australiaeast \
  --subscription 00000000-0000-0000-0000-000000000000
```