# Init Workflows

The `init` command has a number of workflows to accelerate the deployment of Azure IoT Operations

## Pre-Flight Checks

- Verify the CLI client can talk to ARM and MS Graph endpoints. If not indicate proxy configuration that works with CLI.
- Verify the connected cluster existence and fetch cluster location for later use.
- Determine if the Key Vault CSI driver needs to be installed.
- Ensure IoT Operations specific Resource Providers are registered, register them if not.
- Block re-deployment to a cluster that is already running Azure IoT Operations.
- If resource sync rules are enabled (default), determine if principal has role assignment write permission against target resource group.
  - Todo, consider conditional role assignment policy.
- Verify required feature custom locations is enabled.
- Execute what-if deployment with built-in template.


