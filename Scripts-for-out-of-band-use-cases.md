### Example script for federating UAMI

This is useful if deploying a clone that has secret sync enabled on a new cluster.

```bash
#!/bin/bash
set -euo pipefail

CLUSTER_NAME="<cluster-name>"
CLUSTER_RG="<cluster-rg>"
MI_NAME="<mi-name>"
MI_RG="<mi-rg>"
NAMESPACE="azure-iot-operations"

OIDC_ISSUER=$(az connectedk8s show -n "$CLUSTER_NAME" -g "$CLUSTER_RG" \
  --query "oidcIssuerProfile.issuerUrl" -o tsv)

echo "OIDC Issuer: $OIDC_ISSUER"

az identity federated-credential create \
  --name "secretsync-fc" \
  --identity-name "$MI_NAME" \
  --resource-group "$MI_RG" \
  --issuer "$OIDC_ISSUER" \
  --subject "system:serviceaccount:${NAMESPACE}:aio-ssc-sa" \
  --audiences "api://AzureADTokenExchange"
```