
## UnauthorizedNamespaceError

> Message: "Microsoft.ExtendedLocation" resource provider does not have the required permissions to create a namespace on the cluster.

This is commonly caused by either not enabling the required azure-arc custom locations feature, or enabling the custom locations feature with an incorrect custom locations RP OID.

Please follow guidance [here](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/custom-locations#enable-custom-locations-on-your-cluster) for enabling the custom locations feature with the correct OID.

## MissingResourceVersionOnHost 

> Message: The resource '`{resource Id}`' extended location '`{custom location resource Id}`' does not support the resource type '`{IoT Operations resource type}`' or api version '`{IoT Operations ARM API}`'. Please check with the owner of the extended location to ensure the host has the CRD '`{custom resource name}`' with group '`{api group name}.iotoperations.azure.com`', plural '{custom resource plural name}', and versions ['{api group version}'] installed.

This error happens when the custom location resource associated with the deployment is not properly configured with the API version(s) of resources attempting to be projected to the cluster.

To resolve, delete any provisioned resources associated with prior deployment(s) including custom locations. You may use `az iot ops delete` or alternative mechanism. Due to a potential caching issue, waiting a few minutes after deletion before re-deploying AIO or choosing a custom location name via `az iot ops create --custom-location` is recommended.