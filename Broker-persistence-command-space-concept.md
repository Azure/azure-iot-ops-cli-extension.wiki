## Commands

`*` == required parameters.

### az iot ops broker persist enable

Enable broker data persistence by creating or replacing a data persistence configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`

`--max-size`: `The max size of the message buffer on disk. Default 10G.`

`--disable-encryption`: `Flag to disable encryption.`

`--dynamic-key`: `User defined key for dynamic persistence.`

`--dynamic-value`: `User defined value for dynamic persistence.`

### az iot ops broker persist disable

Disable broker data persistence by removing the existing data persistence configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`