# ARM based errors

## UnauthorizedNamespaceError

> Message: "Microsoft.ExtendedLocation" resource provider does not have the required permissions to create a namespace on the cluster.

This is commonly caused by either not enabling the required azure-arc custom locations feature, or enabling the custom locations feature with an incorrect custom locations RP OID.

Please follow guidance [here](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/custom-locations#enable-custom-locations-on-your-cluster) for enabling the custom locations feature with the correct OID.

## MissingResourceVersionOnHost 

> Message: The resource '`{resource Id}`' extended location '`{custom location resource Id}`' does not support the resource type '`{IoT Operations resource type}`' or api version '`{IoT Operations ARM API}`'. Please check with the owner of the extended location to ensure the host has the CRD '`{custom resource name}`' with group '`{api group name}.iotoperations.azure.com`', plural '{custom resource plural name}', and versions ['{api group version}'] installed.

This error happens when the custom location resource associated with the deployment is not properly configured with the API version(s) of resources attempting to be projected to the cluster.

To resolve, delete any provisioned resources associated with prior deployment(s) including custom locations. You may use `az iot ops delete` or alternative mechanism. Due to a potential caching issue, waiting a few minutes after deletion before re-deploying AIO or choosing a custom location name via `az iot ops create --custom-location` is recommended.

## LinkedAuthorizationFailed

> Message: The client '{principal Id}' with object id '{principal object Id}' has permission to perform action 'Microsoft.ExtendedLocation/customLocations/resourceSyncRules/write' on scope '{resource sync resource Id}'; however, it does not have permission to perform action(s) 'Microsoft.Authorization/roleAssignments/write' on the linked scope(s) '{resource sync resource group}' (respectively) or the linked scope(s) are invalid.

Deployment of resource sync rules require the logged-in principal to have the `Microsoft.Authorization/roleAssignments/write` permission against the **resource group** that resources are being deployed to. This is a necessary security constraint as edge to cloud resource hydration will create new resources in the target resource group.

To resolve, either elevate principal permissions, or don't deploy resource sync rules. Current AIO CLI has an opt-in mechanism to deploy resource sync rules via `--enable-rsync`. Simply omit this flag. Legacy AIO CLIs had an opt-out mechanism via `--disable-rsync-rules`.

## ExtensionOperationFailed

> Message: The extension operation failed with the following error:  Failed to resolve the extension version from the given values. InnerError:[ '{0}' ]. Please refer https://aka.ms/k8s-extension-type-versions to find the correct version for your installation, For general troubleshooting visit: https://aka.ms/k8s-extensions-TSG.

This error is typically triggered when the subscription you are deploying to is not enabled for the particular extension version and release train combination. The target subscription must be allowlisted, or different extension version(s) should be used.

# Cluster side errors

## MountVolume.SetUp failed for volume "trust-bundle"

Pod events show 

```
MountVolume.SetUp failed for volume "trust-bundle" : configmap "X-trust-bundle" not found.
```

This typically happens when user trust configuration is used over system trust. To resolve, please ensure the expected trust bundle is available in the same configuration passed into `az iot ops create --trust-settings`. The following trust setting key value pairs are supported `configMapName=<CONFIGMAP_NAME> configMapKey=<CONFIGMAP_KEY_WITH_PUBLICKEY_VALUE> issuerKind=<CLUSTERISSUER_OR_ISSUER> issuerName=<ISSUER_NAME>`.

See the [following](https://learn.microsoft.com/en-us/azure/iot-operations/secure-iot-ops/concept-default-root-ca#bring-your-own-issuer) for more details.