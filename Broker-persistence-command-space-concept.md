## Commands

`*` == required parameters.

### Change notes

Add these to create

- Max size
- Disable persistence encryption
- PVC storage class


Data persistence policy config is set via

`az iot ops broker persist set`

Remove enable & disable.

=================================================================

### az iot ops broker persist enable

Enable broker data persistence by creating or replacing a data persistence configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`

`--max-size`: `The max size of the message buffer on disk. Default 10G.`

`--disable-encryption`: `Flag to disable encryption.`

`--pvc-storage-class`: `Name of the StorageClass required by the claim.`

#### Parameter Group: `Dynamic Settings`

`--dynamic-key`: `User defined key for dynamic persistence in addition to 'aio-persistence'.`

`--dynamic-value`: `User defined value for dynamic persistence in addition to 'true'.`

`--dynamic-disable-for`: `Takes one or more enum strings. Values can be 'retain', 'secretstore' or 'subqueue'.`

#### Parameter Group: `Retained Messages`

`--retain-msg-mode`: `'All' to persist all retain messages, 'None' to not persist any, 'Custom' to persist only the specified topics.`

`--retain-msg-topics`: `Space-separated list of topics. Required if mode is 'Custom'.`

#### Parameter Group: `State Store`

`--statestore-mode`: `'All' to persist all keys, 'None' to not persist any, 'Custom' to persist only the specified keys.`

`--statestore-str-keys`: `Space-separated list of state store keys to persist to disk of type string. Used to do an exact match, for example, when a key contains characters that might be otherwise matched as a pattern (*, ?, [0-9]). Can be used 1 or more times.`

`--statestore-glob-keys`: `Space-separated list of state store keys to persist to disk of type pattern. Used for glob-style pattern matching. Can be used 1 or more times.`

`--statestore-bin-keys`: `Space-separated list of state store binary keys to persist to disk of type binary. Can be used 1 or more times.`

#### Parameter Group: `Subscriber Queue`

`--subqueue-mode`: `'All' to persist all subscriber queues, 'None' to not persist any, 'Custom' to persist only the specified queues.`

`--subqueue-client-ids`: `Space-separated list of client IDs of the subscribers, wildcard * supported.`

`--subqueue-topics`: `Space-separated list of topics under which messages would be persisted to disk for each subscriber. Wildcards # and + supported.`

### az iot ops broker persist disable

Disable broker data persistence by removing the existing data persistence configuration.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`

### az iot ops broker persist show

Show the broker data persistence object.

`--instance*`, `-n`: `Target instance to apply data persistence enablement.`

`--resource-group*`, `-g`: `Instance resource group.`