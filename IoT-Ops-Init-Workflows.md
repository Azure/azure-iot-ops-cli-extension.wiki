# Init Workflows

The `init` command has a number of workflows to accelerate the deployment of Azure IoT Operations. While all workflows run by default, the command is designed for flexibility allowing the user to pick and choose which workflows to run.


## General

> When cloud side operations are selected.

- Verify the CLI client can talk to ARM and MS Graph endpoints. If not indicate proxy configuration that works with CLI.
- Verify the connected cluster existence and fetch cluster location for later use. 

## Pre-Flight Checks

- Determine if the Key Vault CSI driver needs to be installed.
- Ensure IoT Operations specific Resource Providers are registered, register them if not.
- Ensure the cluster as routed via kubeconfig matches the cloud target.
- Block re-deployment to a cluster that is already running Azure IoT Operations.
- Verify required custom locations feature is enabled. Verify with _best attempt_ RP OID is correct.
- Ensure the namespace AIO is being deployed to is not already associated to a different custom location than what `init` will deploy.
- If resource sync rules are enabled (default), determine if principal has role assignment write permission against target resource group.
  - Todo, consider conditional role assignment policy.
- Execute what-if deployment with built-in template.


## CSI Driver

- Validate key vault permission model
- Automatically setup suitable service principal OR use an existing one.
- Configure key vault access policy if needed.
- Ensure default SPC secret, creating one if needed.
- Login as service principal and fetch default SPC secret.
  - Ensures Service Principal KPIs and Key Vault access policy are configured correctly.
- Provision the CSI driver to the target cluster.
  - Allow custom user provided configs.
- Configure the cluster with service principal KPIs to work with the CSI driver.

## TLS

- Configure cluster for AIO TLS with user provided CA & private key or generate a test-only CA and private key using secp256r1.

## Deployment

- Simplify necessary user input.
  - Use sensible defaults for optional parameters. 
  - Fetch target connected cluster location, by default use for cluster location dependent resources (RPSaaS).
  - If `--simulate-plc` is used and no value is provided for `--opcua-discovery-url`, `--opcua-discovery-url` is assigned the value `opc.tcp://opcplc-000000.{cluster_namespace}:50000`.
- Ensure CLI parameter inputs used for deployment are compliant with corresponding resource provider rules.
  - Convert underscore "_" to dash "-" in the _default_ names of data processor instance and orchestrator target which are derived from cluster name.
  - Lowercase cluster namespace input.
  - What-If deployment.
- Options to control deployment flow. Examples:
  - `--disable-rsync-rules` to skip deployment of resource sync rules.
  - All `init` workflows can be disabled as necessary.
  - `--no-block` to return immediately after template deployment, such that other work can be done in parallel.
  - User can assert latest CLI/IoT Ops version being used for deployment with `--ensure-latest`.
- Add random 5 char segment to the _default_ custom location name to prevent caching issue.
- Deploy the Azure IoT Operations version compatible with the CLI.

