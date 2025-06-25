```bash
npm install -g autorest@3.7.2
```

```bash
autorest --use=@autorest/python@6.5.0 --use=@autorest/modelerfour@4.27.1 --use=@autorest/core@3.10.2
```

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