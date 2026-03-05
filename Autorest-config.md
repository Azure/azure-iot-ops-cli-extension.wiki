```bash
npm install -g autorest@3.10.3
```

Navigate to the location of the readme.md file for the respective swagger. 
In the readme.md file (general md), add the below in the correct API tag after the input file.

```yaml
input-file: X
package-name: azure-iot-operations
namespace: aziotops.mgmt
license-header: MICROSOFT_MIT_NO_VERSION
azure-arm: true
add-credential: true
package-version: 0.1.0
basic-setup-py: true
clear-output-folder: true
black: true
no-namespace-folders: true
```

Run the following command from the same directory:

```bash
# With respect to Azure CLI >= 2.70.0, azure.mgmt.core >= 1.3.2, azure.core >= 1.31.0
autorest --use=@autorest/python@6.32.3 --use=@autorest/modelerfour@4.27.2 --version=3.10.8
```

### Directives

Use directives to customize the generated client output. Moving forward, for auxiliary integrations, we should keep the operation groups relevant for our objectives, trimming total package size.

```
directive:
  - remove-operation-match: /^(?!(Namespaces|ClientGroups|PermissionBindings|TopicSpaces)_).*/
```

More directive examples available here:
https://github.com/Azure/autorest/blob/main/docs/generate/built-in-directives.md

### Historical References

```bash
# With respect to Azure CLI >= 2.62.0, azure.mgmt.core >= 1.3.2, azure.core >= 1.28.0
autorest --use=@autorest/python@6.13.19 --use=@autorest/modelerfour@4.27.1 --version=3.10.3
```
