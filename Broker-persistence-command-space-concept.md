## Commands

`*` == required parameters.

### az iot ops broker persist enable

Enable broker data persistence by creating or replacing a data persistence configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`

`--max-size`: `The max size of the message buffer on disk. Default 10G.`

`--disable-encryption`: `Flag to disable encryption.`

`--pvc-storage-class`: `Name of the StorageClass required by the claim.`

Parameter Group: `Dynamic Settings`

`--dynamic-key`: `User defined key for dynamic persistence in addition to 'aio-persistence'.`

`--dynamic-value`: `User defined value for dynamic persistence in addition to 'true'.`

`--disable-dynamic-for`: `Takes one or more enum strings. Values can be 'retain', 'secretstore' or 'subqueue'.

Parameter Group: `Retained Messages`

`--retain-msg-mode`: `'All' to persist all retain messages, 'None' to not persist any, 'Custom' to persist only the specified topics.`

`--retain-msg-topics`: `Space-separated list of topics. Required if mode is 'Custom'.`

`--retain-msg-dynamic`: `Controls if MQTT clients can request for disk persistence via MQTTv5 user property. Works in addition to other groups (logical OR). Value can be 'Enabled' or 'Disabled'`.

Parameter Group: `State Store`

`--statestore-mode`: `'All' to persist all retain messages, 'None' to not persist any, 'Custom' to persist only the specified topics.`

`--statestore-key-type`: `Accepted values 'Pattern', 'String', 'Binary'.`

`--statestore-keys`: `Space-separated list of state store keys to persist to disk.`

`--statestore-dynamic`: `Controls if MQTT clients can request for disk persistence via MQTTv5 user property. Works in addition to other groups (logical OR). Value can be 'Enabled' or 'Disabled'`.

### az iot ops broker persist disable

Disable broker data persistence by removing the existing data persistence configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`