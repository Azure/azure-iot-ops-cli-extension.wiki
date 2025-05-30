## Commands

`*` == required parameters.

### az iot ops create

Modify [existing](https://learn.microsoft.com/en-us/cli/azure/iot/ops?view=azure-cli-latest#az-iot-ops-create) command.

New create feature flag value to enable the broker preview.

`--feature x.y.z=Enabled`

➕ Add parameter group `Data Persistence` with the following optional parameters:

`--persist-max-size`: `The max size of the message buffer on disk. Provide a value to enable broker data persistence.`

`--persist-pvc-sc`: `Name of the StorageClass required by the claim.`

Maybe:

`--disable-persist-encryption`: `Flag to disable data persistence encryption.`

❗ Alternatively any broker config can be provided on create via `--broker-config-file`.

=================================================================

➕ Add new command group `az iot ops broker persist`.

### az iot ops broker persist set

Set data persistence policy configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`

#### Parameter Group: `Dynamic Settings`

Controls if MQTT clients can request for disk persistence via MQTTv5 user property works in addition to other groups (logical OR).

`--dynamic-key`: `User defined key for dynamic persistence in addition to 'aio-persistence'.`

`--dynamic-value`: `User defined value for dynamic persistence in addition to 'true'.`

`--disable-dynamic`: `Takes one or more enum strings. Values can be 'retain', 'secretstore' or 'subqueue'.`

#### Parameter Group: `Retained Messages`

`--retain-mode`: `'All' to persist all retain messages, 'None' to not persist any, 'Custom' to persist only the specified topics.`

`--retain-topics`: `Space-separated list of topics. Required if mode is 'Custom'.`

#### Parameter Group: `State Store`

`--statestore-mode`: `'All' to persist all keys, 'None' to not persist any, 'Custom' to persist only the specified keys.`

`--statestore-str-keys`: `Space-separated list of state store keys to persist to disk of type string. Used to do an exact match, for example, when a key contains characters that might be otherwise matched as a pattern (*, ?, [0-9]). Can be used 1 or more times.`

`--statestore-glob-keys`: `Space-separated list of state store keys to persist to disk of type pattern. Used for glob-style pattern matching. Can be used 1 or more times.`

`--statestore-bin-keys`: `Space-separated list of state store binary keys to persist to disk of type binary. Can be used 1 or more times.`

#### Parameter Group: `Subscriber Queue`

`--subqueue-mode`: `'All' to persist all subscriber queues, 'None' to not persist any, 'Custom' to persist only the specified queues.`

`--subqueue-client-ids`: `Space-separated list of client IDs of the subscribers, wildcard * supported.`

~~`--subqueue-topics`: `Space-separated list of topics under which messages would be persisted to disk for each subscriber. Wildcards # and + supported.`~~

### az iot ops broker persist show

Maybe.

Show the broker data persistence object.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`