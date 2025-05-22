<img src="https://github.com/user-attachments/assets/8a9d58c9-5543-458c-a260-4a81d92f4bb0" width=60% height=60%>

## Premise

Clone analyzes an Azure IoT Operations instance then reproduces it in an infrastructure-as-code manner via ARM templates. The output of clone may be applied directly to another arc connected cluster, and/or saved locally to use at another time (potentially with modification).

The clone definition being a generic ARM template, can be deployed via existing tools. See [Azure deployment templates with Azure CLI – Azure Resource Manager - Azure Resource Manager | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-cli) for details about ways to deploy ARM templates.

## Compatibility

Clone is _currently_ compatible with the following IoT Operations instance version range: `1.0.34>=,<1.2.0`.

## How to use

- Ensure you have a clone capable Azure IoT Operations CLI installed.
- Obtain an instance you want to clone, and a target cluster you want to clone to.
- Read the rest of the wiki to absorb more understanding of the clone dynamic.
- Append `--help` to the command `az iot ops clone` to enumerate all parameters and options.
- Follow one or more examples listed in the examples section below.

## Notable Options

### Clone Model

To clone, we first need a **model** instance to clone from.

`--name/-n`: The model instance name.

`--resource-group/-g`: The resource group that contains the model instance.

### Clone Target

Where you apply (replicate) or save the clone definition to is called the **target**.

You can apply a clone to one, all, or no targets. If no target options are provided the process terminates after outputting a summary of in-scope resources.

`--to-cluster-id`: Providing the resource Id of a target cluster will replicate the clone definition to it. This means the version of AIO declared in the definition **will be deployed**, then all in-scope resources will be applied to the deployment. Currently, auto-federation of UAMI credentials is only supported with cluster target.

`--to-dir`: Providing a local directory path will replicate the clone definition to disk, where it can be deployed with existing ARM deployment tools with or without modification. Inspecting the clone definition, you will note various parameterization in play to ease some customization.

:exclamation: Take care when choosing your target resource group. There is less to think about if you replicate the clone to a cluster without AIO installed in a resource group separate from the model. This is because by default the resource names captured in the clone definition will match the resource names associated with the model instance. If target and model share the same resource group, and the custom location is changed, you will get conflicts.

### Template

`--mode`: When mode `nested` is used (the default), sub-deployments will be self-contained in the root deployment. When mode `linked` is used, asset related sub-deployments will be split and stored as separate files linked by the root deployment. You typically do not need to use this unless you have a large set of assets and aeps.

## Tips

:bulb: It is a good idea to set your default subscription to the same subscription the model instance is in. Otherwise, you will need to append `--subscription` to the example commands.

```bash
az account set -s $MODEL_SUB_ID
```

:bulb: If you need to find your cluster resource Id you can run this convenient command.

```bash
az resource show --name mycluster --resource-group myresourcegroup --resource-type "Microsoft.Kubernetes/connectedClusters" --query id --output tsv
```

## Examples

### Using `--to-cluster-id`

Clone an instance and replicate to a target arc-connected cluster using default options.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID
```

This example shows how to customize replication. In this case, changing the location of tracked resources.
All supported `--param` options are described via `--help`.

```bash
 az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID --param location=eastus
```

### Using `--to-dir`

Clone an instance to disk. This option produces a standard ARM template to be manipulated or deployed at your discretion.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-dir .
```

### Using both supported targets at the same time

Clone and replicate an instance to a target cluster and save to file in the same operation.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID --to-dir .
```

### Using `--mode linked`

Clone an instance and replicate to a target arc-connected cluster with `--mode linked`. Offers the highest degree of scale when the model instance contains a significant number of asset related resources.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID --mode linked
```

Clone an instance to disk in linked mode. Each linked asset and/or aep template can be deployed separately from the root template.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-dir . --mode linked 
```

## Constraints

- Automatic identity federation is currently supported with `--to-cluster-id` option only.
- Resource sync rules are not captured.
- While the required role assignment between the AIO system managed identity and target schema registry is handled by clone, any other system managed identity role assignments are not covered.
- Clone is a cloud-side operation. The cluster is not directly interacted with. Cluster secrets are synced from cloud via secure settings, which encompass secret provider classes and secret sync cloud resources. If the model cluster has user created elements such as configmaps that are referenced in the model AIO solution, those elements need to be re-applied against the target cluster.
