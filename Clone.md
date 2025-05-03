<img src="https://github.com/user-attachments/assets/8a9d58c9-5543-458c-a260-4a81d92f4bb0" width=50% height=50%>

## Premise

Clone analyzes an Azure IoT Operations instance then reproduces it in an infrastructure-as-code manner via ARM templates. The output of clone may be applied directly to another arc connected cluster, and/or saved locally to use at another time (potentially with modification).

The clone definition being a generic ARM template, can be deployed via existing tools. See [Azure deployment templates with Azure CLI – Azure Resource Manager - Azure Resource Manager | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-cli) for details about ways to deploy ARM templates.

## Compatibility

Clone is _currently_ compatible with the following IoT Operations instance version range: `1.0.34>=,<1.2.0`.

## How to use

- Ensure you have a clone capable Azure IoT Operations CLI installed.
- Append `--help` to the command `az iot ops clone` to enumerate all parameters and options.
- Follow one or more examples listed in the examples section.

## Notable Options

`--mode`: When mode `nested` is used, sub-deployments will be self-contained in the root deployment. When mode `linked` is used, asset related sub-deployments will be split and stored as separate files linked by the root deployment. You typically do not need to use this unless you have a large set of assets and aeps. 


## Examples

Clone an instance and replicate to a target arc-connected cluster.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID
```

Clone an instance to a local directory. This option produces a standard ARM template to be manipulated or deployed at your discretion.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-dir .
```

Clone and replicate an instance to a target cluster and save to file in the same operation.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID --to-dir .
```

Clone an instance and replicate to a target arc-connected cluster with `--mode linked`.

```bash
az iot ops clone -n myinstance -g myresourcegroup --to-cluster-id $CLUSTER_RESOURCE_ID --mode linked
```

^-- This option offers the highest degree of scale when cloning an instance containing a significant number of asset
related resources.

## Constraints

- Automatic identity federation is currently supported with `--to-cluster-id` option only.
- Resource sync rules are not captured.
- While the required role assignment between the AIO system managed identity and target schema registry is handled by clone, any other system managed identity role assignments are not covered.
- Clone is a cloud-side operation. The cluster is not directly interacted with. Cluster secrets are synced from cloud via secure settings, which encompass secret provider classes and secret sync cloud resources. If the model cluster has user created elements such as configmaps that are referenced in the model AIO solution, those elements need to be re-applied against the target cluster.

## Roadmap

❗ Listed here are ideas. There are no commitments.

➕ Flexibility in what resources are included with clone.

➕ More parameterization and control options.

➕ Instance vs instance [or clone of] analysis.