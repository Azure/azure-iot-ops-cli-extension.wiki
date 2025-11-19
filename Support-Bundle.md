This wiki provides comprehensive information about the Azure IoT Operations support bundle feature, including CLI usage, common labeling patterns, and how integration tests work.

## Table of Contents
- [Overview](#overview)
- [Design Philosophy](#design-philosophy)
- [Command Usage: `az iot ops support create-bundle`](#command-usage-az-iot-ops-support-create-bundle)
- [Common Labeling Patterns](#common-labeling-patterns)
- [Support Bundle Architecture](#support-bundle-architecture)
- [Integration Testing](#integration-testing)

---

## Overview

The support bundle feature creates a comprehensive diagnostic package for Azure IoT Operations (AIO) deployments. It collects:
- Custom resources (CRs) from various IoT Operations services
- Kubernetes workload resources (pods, deployments, services, etc.)
- Container logs
- Events, nodes, and cluster-level resources
- MQ broker traces (optional)

This bundle helps with troubleshooting and diagnostics by packaging all relevant information into a single zip file.

---

## Design Philosophy

### Why Include Both Logs AND YAML Files?

The support bundle is designed for **customer-to-Microsoft** troubleshooting scenarios where Microsoft support engineers don't have direct access to customer clusters. 

#### Logs Are Critical
- **Logs can expire or be cleaned up unexpectedly** in the cluster
- Container logs are rotated and may be lost
- Evicted pods lose their logs immediately
- Historical log data is essential for root cause analysis

#### YAML Files Are Equally Important
- **We cannot check customer cluster resource states anytime**
- YAML files capture the exact configuration at the time of issue
- Some resources are frequently updated/changed, making historical state crucial
- Configuration errors are a common source of issues
- Custom resources (CRs) contain service-specific settings that may not be evident from logs alone

#### The "Don't Export the Cluster" Principle

A Day 1 principle has been to **not "export the entire cluster"** to avoid:
- Personally Identifiable Information (PII)
- Trade secrets and proprietary customer data
- Unnecessary details unrelated to AIO debugging

This is why we rely heavily on **common label specifications** to selectively capture only AIO-related resources.

### Common Label Requirements

https://microsoft.sharepoint.com/:w:/t/DigitalOperations/IQCDrRkJoFtXS61Y9MDVaSePAcVUqUaO13ssaXgqVbE3RwE?e=xyqbkQ

To streamline support bundle generation and maintain the security principle above, all AIO services must adhere to a **common labeling contract**.

#### The Contract

Each Azure IoT Operations service runtime compute resource should have:

```yaml
labels:
  app.kubernetes.io/name: <service-label>
```

**Note**: Services that only introduce CRs (like ADR) without runtime compute resources do not need common labeling.

#### Standard Service Labels

| AIO Component | Label Value |
|---------------|-------------|
| **MQ (MQTT Broker)** | `microsoft-iotoperations-mqttbroker` |
| **OPC UA Broker** | `microsoft-iotoperations-opcuabroker` |
| **Akri** | `microsoft-iotoperations-akri` |
| **Data Processor** | `microsoft-iotoperations-dp` |
| **Data Flows / Connectors** | `microsoft-iotoperations-dataflows` |
| **Meta & Billing** | `microsoft-iotoperations` | 
| **Device Registry** | `microsoft-iotoperations-dr` |
| **Schema Registry** | `microsoft-iotoperations-schemas` | 
| **Meso (Observability)** | `microsoft-iotoperations-observability` |

#### Label Benefits

1. **Accurate Resource Identification**: Support bundle can easily identify runtime resources (pods, services, deployments, daemonsets, etc.) via native K8s API
2. **Monitoring & Troubleshooting**: Common labels facilitate cluster auditing and troubleshooting
3. **Interoperability**: Enables integration between different AIO services and Kubernetes applications
4. **Security**: Limits data collection to only AIO-related resources

#### Label Conventions

**Standard Kubernetes Labels** (using `app.kubernetes.io` prefix):
- `app.kubernetes.io/name`: The name of the application/component (used by support bundle)
- `app.kubernetes.io/part-of=aio`: Used by AIO billing system to detect AIO pods
- `app.kubernetes.io/component`: The component within the architecture
- `app.kubernetes.io/managed-by`: The tool managing the resource

**AIO-Specific Labels** (using `iotoperations.azure.com` prefix):
- Used for AIO-specific functionality not covered by standard Kubernetes labels
- Example: Preview features

#### Preview Features

For components exposing features still in preview, resources should be labeled:

```yaml
labels:
  iotoperations.azure.com/features-settings-preview: "Enabled"
```

All preview K8s resources deployed as part of a preview workload should include this label.

### Flexibility for Non-AIO Dependencies

While common label adherence is the **primary requirement** for AIO components, we recognize the need for flexibility:

- **Azure Arc Components**: We capture Azure Arc resources even though they're not AIO-specific
- **Dependency Components**: Secret Sync, Container Storage, Cert Manager, etc. don't necessarily adhere to AIO labeling
- **Critical Resources Without Labels**: If a resource is critical for troubleshooting but lacks common labels (and the team plans to add them), we can look for other Key Performance Indicators (KPIs) to associate resources with AIO services

#### When to Push Back

If no KPIs exist to reasonably associate resources with AIO/Arc services, and the asks are unreasonably broad (risk of "exporting the cluster"), pushing back is appropriate. However, **due diligence and homework** should always be applied first.

### Label Validation

A **label validation script** has been developed (see [PR #718](https://github.com/Azure/azure-iot-ops-cli-extension/pull/718)) that:
- Captures all labeled and unlabeled resources based on service keywords
- Can serve as a **release gate** in the Common Infra pipeline
- Ensures service teams are promptly informed of missing labels on newly added resources
- Helps maintain the labeling contract across releases

---

## Command Usage: `az iot ops support create-bundle`

### Basic Usage

```bash
# Auto-detect all IoT Operations services and create bundle
az iot ops support create-bundle
```

This captures data from the last 24 hours and creates the bundle in the current working directory.

### Supported Service APIs

The support bundle is compatible with the following service APIs:
- **MQTT Broker**: `mq.iotoperations.azure.com/v1beta1`
- **Device Registry**: `deviceregistry.microsoft.com/v1`, `v1beta1`
- **Data Flow**: `connectivity.iotoperations.azure.com/v1beta1`
- **Cert Manager**: `cert-manager.io/v1`
- **Cluster Config**: `clusterconfig.azure.com/v1`
- **Arc Container Storage**: `arccontainerstorage.azure.com/v1`
- **Secret Store**: `secrets-store.csi.x-k8s.io/v1`, `secret-sync.x-k8s.io/v1alpha1`
- **Trust Manager**: `trust.cert-manager.io/v1alpha1`

### Common Examples

#### 1. Constrain to Specific Service
```bash
# Only collect data for connectors
az iot ops support create-bundle --ops-service connectors --bundle-dir ~/ops
```

#### 2. Custom Output Directory and Name
```bash
az iot ops support create-bundle --bundle-name mybundle --bundle-dir ~/ops
```

#### 3. Custom Log Age
```bash
# Capture logs from the last 48 hours (172800 seconds)
az iot ops support create-bundle --ops-service broker --log-age 172800
```

#### 4. Include MQ Broker Traces
```bash
az iot ops support create-bundle --ops-service broker --broker-traces
```

#### 5. Multiple Services
```bash
# Method 1: Single flag with space-separated values
az iot ops support create-bundle --ops-service broker connectors deviceregistry

# Method 2: Multiple flags
az iot ops support create-bundle --ops-service broker --ops-service connectors --ops-service deviceregistry
```

#### 6. Service-Specific Examples
```bash
# Arc Container Storage
az iot ops support create-bundle --ops-service acs

# Secret Store
az iot ops support create-bundle --ops-service secretstore
```

### Available Services

You can specify one or more of the following services with `--ops-service`:
- `broker` (MQTT Broker)
- `connectors`
- `deviceregistry`
- `dataflow`
- `schemaregistry`
- `akri`
- `billing`
- `acs` (Arc Container Storage)
- `secretstore`
- `azuremonitor`
- `certmanager`
- `meso`

### Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `--ops-service` | Specify which service(s) to include | All services |
| `--bundle-dir` | Output directory for the bundle | Current directory |
| `--bundle-name` | Custom name for the bundle zip file | Auto-generated |
| `--log-age` | Age of container logs in seconds | 86400 (24 hours) |
| `--broker-traces` | Include MQTT broker traces | False |

### Important Notes

⚠️ **Evicted Pods**: Logs from evicted pods will not be captured as they are inaccessible. Check the pod and node files for details on why a pod was evicted.

---

## Common Labeling Patterns

Support bundle collection heavily relies on Kubernetes labels to identify and filter resources. Understanding these patterns is crucial for both using and developing the feature.

> **💡 See Also**: [Design Philosophy](#design-philosophy) for the complete labeling contract and requirements.

### Label Format Constants

Located in `azext_edge/edge/providers/support/common.py`:

```python
# Resource label formats
COMPONENT_LABEL_FORMAT = "app.kubernetes.io/component in ({label})"
NAME_LABEL_FORMAT = "app.kubernetes.io/name in ({label})"
MANAGED_BY_LABEL_FORMAT = "app.kubernetes.io/managed-by in ({label})"

# Resource field formats
RESOURCE_NAME_FIELD_FORMAT = "metadata.name={name}"
```

### How Labels Are Used

Each service module uses these patterns to filter resources. For example:

#### MQTT Broker (`azext_edge/edge/providers/support/mq.py`)
```python
from .common import NAME_LABEL_FORMAT

MQ_NAME_LABEL = NAME_LABEL_FORMAT.format(label=MQ_ACTIVE_API.label)
# Results in: "app.kubernetes.io/name in (aio-mq)"
```

This label selector is then used to fetch:
- Pods: `get_pods(label_selector=MQ_NAME_LABEL, ...)`
- Deployments: `get_deployments(label_selector=MQ_NAME_LABEL, ...)`
- ConfigMaps, Services, StatefulSets, etc.

#### Meta Service (`azext_edge/edge/providers/support/meta.py`)
```python
META_NAME_LABEL = NAME_LABEL_FORMAT.format(label=META_API_V1.label)
# Results in: "app.kubernetes.io/name in (aio-meta)"
```

### Standard Kubernetes Labels

All AIO resources should follow the [Kubernetes recommended labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/):

- `app.kubernetes.io/name`: The name of the application/component
- `app.kubernetes.io/component`: The component within the architecture
- `app.kubernetes.io/managed-by`: The tool managing this resource

### Service-Specific Labels

Each service has its own label that identifies its resources:

| Service | Label Value | Example |
|---------|-------------|---------|
| MQ Broker | `aio-mq` | `app.kubernetes.io/name=aio-mq` |
| Connector | `aio-connector` | `app.kubernetes.io/name=aio-connector` |
| Device Registry | `aio-dr` | `app.kubernetes.io/name=aio-dr` |
| Dataflow | `aio-dataflow` | `app.kubernetes.io/name=aio-dataflow` |
| Meta | `aio-meta` | `app.kubernetes.io/name=aio-meta` |
| Schema Registry | `aio-sr` | `app.kubernetes.io/name=aio-sr` |
| Akri | `akri` | `app.kubernetes.io/name=akri` |

### Debugging Label Issues

When resources are missing from the support bundle, check:

1. **Verify labels exist**:
   ```bash
   kubectl get pods -n <namespace> --show-labels
   ```

2. **Test label selector**:
   ```bash
   kubectl get pods -n <namespace> -l "app.kubernetes.io/name in (aio-mq)"
   ```

3. **Check integration test output**: The tests compare expected vs actual resources and log label information for missing resources.

---

## Support Bundle Architecture

### High-Level Flow

1. **Preparation Phase** (`build_bundle` function)
   - Detects deployed APIs for each service
   - Calls each service's `prepare_bundle()` function
   - Each function returns a dictionary of work items (lambdas/callables)
   - Collects default works (arc agents, meta, common resources)

2. **Execution Phase**
   - Iterates through all work items with progress tracking
   - Executes each callable to fetch data
   - Handles errors gracefully to maximize data collection
   - Each work item returns data in a structured format

3. **Packaging Phase** (`write_zip`)
   - Converts collected data to YAML format
   - Writes to zip archive with proper directory structure
   - Deduplicates paths to avoid overwrites

### Directory Structure in Bundle (Things may shift)

```
support-bundle-<timestamp>.zip
├── events.yaml                    # Cluster events
├── nodes.yaml                     # Node information
├── storage-classes.yaml           # Storage classes
├── azure-clusterconfig.yaml       # Cluster configuration
├── <arc-namespace>/
│   ├── arcagents/
│   │   ├── cluster-identity-operator/
│   │   ├── cluster-metadata-operator/
│   │   ├── clusterconnect-agent/
│   │   ├── ...
│   ├── azuremonitor/              # Azure Monitor resources
│   └── certmanager/               # Cert Manager in Arc namespace
├── <aio-namespace>/
│   ├── broker/                    # MQ broker resources
│   │   ├── broker.v1beta1.yaml
│   │   ├── deployment.aio-broker.yaml
│   │   ├── pod.aio-broker-<id>.yaml
│   │   ├── pod.aio-broker-<id>.log
│   │   └── traces/                # Optional: broker traces
│   ├── connectors/
│   ├── deviceregistry/
│   ├── dataflow/
│   ├── meta/                      # Meta/instance resources
│   ├── meso/                      # Observability resources
│   └── ...
├── <ssc-namespace>/
│   └── secretstore/               # Secret store resources
├── <certmanager-namespace>/
│   └── certmanager/               # Cert Manager resources
└── <usage-system-namespace>/
    └── clusterconfig/
        └── billing/               # Billing resources
```

### File Naming Conventions

- **Custom Resources**: `<kind>.<version>.<name>.yaml`
  - Example: `broker.v1beta1.aio-mq-broker.yaml`
- **Workloads**: `<type>.<name>.yaml`
  - Example: `deployment.aio-broker.yaml`
- **Pod Logs**: `pod.<pod-name>.<container>.log`
  - Example: `pod.aio-broker-abc123.dmqtt-frontend.log`
  - Previous logs: `pod.<pod-name>.<container>.previous.log`
  - Init containers: `pod.<pod-name>.<container>.init.log`
- **Traces**: `<pod-name>.<action>.<identifier>.otlp.pb` or `.tempo.json`

### Key Functions

#### `build_bundle()` in `support_bundle.py`
Main orchestrator that:
- Accepts parameters (log age, services, traces flag)
- Detects deployed APIs
- Collects work items from each service
- Executes work with progress UI
- Writes final zip file

#### Service `prepare_bundle()` Functions
Each service module (mq, connectors, etc.) has a `prepare_bundle()` function that returns a dictionary:
```python
{
    "pods": lambda: get_pod_data(...),
    "deployments": lambda: get_deployment_data(...),
    "custom_resources": lambda: get_cr_data(...),
    # ... more work items
}
```

#### `write_zip()` Function
- Flattens nested work results
- Converts dictionaries to YAML
- Creates zip archive with proper paths
- Handles deduplication

---

## Integration Testing

### Overview

Integration tests validate that the support bundle correctly collects all expected resources from a live cluster. Tests are located in `azext_edge/tests/edge/support/create_bundle_int/`.

### Test Structure

#### Test Files by Service
- `test_akri_int.py` - Akri resources
- `test_arcagents_int.py` - Arc agents
- `test_arccontainerstorage_int.py` - Container storage
- `test_auto_int.py` - **Auto-detection and all-services bundle**
- `test_azuremonitor_int.py` - Azure Monitor
- `test_billing_int.py` - Billing resources
- `test_certmanager_int.py` - Certificate manager
- `test_connectors_int.py` - Connectors
- `test_dataflow_int.py` - Data flow
- `test_deviceregistry_int.py` - Device registry
- `test_meta_int.py` - Meta/instance resources
- `test_meso_int.py` - Observability/MESO
- `test_mq_int.py` - MQTT broker
- `test_schemaregistry_int.py` - Schema registry
- `test_secretstore_int.py` - Secret store

### How Integration Tests Work

#### 1. Pre-Bundle Snapshot
Before creating the bundle, tests capture current cluster state:
```python
pre_bundle_items = get_kubectl_workload_items(
    prefixes=["aio-mq"],
    service_type="pod",
    label_match=MQ_NAME_LABEL
)
```

#### 2. Create Support Bundle
Run the CLI command and extract the zip:
```python
walk_result, bundle_path = run_bundle_command(
    command="az iot ops support create-bundle --ops-service broker",
    tracked_files=tracked_files
)
```

#### 3. Post-Bundle Snapshot
Capture cluster state again to detect any changes during bundle creation.

#### 4. Validation

**a. File Name Validation** (`assert_file_names`)
- Validates file extensions (`.yaml`, `.log`, `.txt`, `.pb`, `.json`)
- Checks version prefixes for custom resources
- Validates trace file conventions
- Ensures webhook configurations are properly named

**b. File Structure Validation** (`convert_file_names`, `get_file_map`)
- Parses file names into structured objects
- Validates directory hierarchy
- Ensures expected folders exist
- Checks namespace organization

**c. Resource Comparison** (`check_custom_resource_files`, `check_workload_resource_files`)
- Compares bundle contents with cluster resources
- Validates that all expected resources are captured
- Checks for extra/missing resources
- Logs label information for missing resources

**d. Evicted Pod Validation** (`check_log_for_evicted_pods`)
- Ensures evicted pods don't have logs in the bundle
- Validates the documentation about evicted pods

### Helper Functions

#### `run_bundle_command(command, tracked_files)`
Executes the CLI command and returns:
- `walk_result`: Dictionary representing the zip structure
- `bundle_path`: Path to the created zip file

The `walk_result` structure:
```python
{
    "__root__/namespace/service": {
        "folders": ["subfolder1", "subfolder2"],
        "files": ["file1.yaml", "file2.log"]
    }
}
```

#### `convert_file_names(files)`
Transforms file names into structured objects:
```python
{
    "pod": [
        {
            "name": "aio-broker-abc123",
            "extension": "log",
            "descriptor": "dmqtt-frontend",
            "full_name": "pod.aio-broker-abc123.dmqtt-frontend.log"
        }
    ]
}
```

#### `check_custom_resource_files(file_objs, resource_apis, namespace, exclude_kinds)`
Validates custom resources by:
1. Fetching cluster resources via kubectl
2. Building expected resource set by (kind, version)
3. Comparing bundle files with cluster resources
4. Reporting mismatches

#### `check_workload_resource_files(file_objs, pre_bundle_items, prefixes, bundle_path, expected_label)`
Validates workload resources by:
1. Organizing files by type (pod, deployment, etc.)
2. Validating pod log files (main, init, previous)
3. Comparing with pre/post snapshots
4. Checking for evicted pods

### Running Integration Tests

#### Prerequisites
- Active Kubernetes cluster
- Azure IoT Operations deployed
- Configured Azure credentials
- `pytest` installed with required dependencies

#### Run All Support Bundle Tests
```bash
pytest azext_edge/tests/edge/support/create_bundle_int/ -v
```

#### Run Specific Service Test
```bash
pytest azext_edge/tests/edge/support/create_bundle_int/test_mq_int.py -v
```

#### Run Auto-Detection Test
```bash
pytest azext_edge/tests/edge/support/create_bundle_int/test_auto_int.py -v
```

#### Run with Detailed Output
```bash
pytest azext_edge/tests/edge/support/create_bundle_int/ -v -s --log-cli-level=DEBUG
```

### Test Fixtures

Key fixtures defined in `conftest.py`:

- `tracked_files`: Cleans up created bundles and directories after tests
- `cluster_connection`: Validates cluster connectivity
- Service-specific fixtures that gather pre-bundle state

### Common Test Patterns

#### Parameterized Testing
Many tests use pytest parameterization to test multiple scenarios:
```python
@pytest.mark.parametrize("ops_service, mq_traces, bundle_dir", [
    ("broker", False, "support_bundles"),
    ("broker", True, None),
    (None, False, None),  # All services
])
def test_create_bundle(cluster_connection, ops_service, bundle_dir, mq_traces, tracked_files):
    # Test implementation
```

#### Three-Snapshot Pattern
```python
# 1. Pre-bundle snapshot
pre_items = get_cluster_state()

# 2. Create bundle
bundle = create_support_bundle()

# 3. Post-bundle snapshot
post_items = get_cluster_state()

# 4. Validate
compare_bundle_with_snapshots(bundle, pre_items, post_items)
```

### Debugging Test Failures

#### Missing Resources
When tests fail due to missing resources:
1. Check test output for label information
2. Verify labels on actual resources: `kubectl get <resource> --show-labels`
3. Test label selector: `kubectl get <resource> -l "<selector>"`
4. Check if API version matches expectations

#### Extra Resources
When unexpected resources appear:
1. Verify the resource prefix matches expected patterns
2. Check if resources were created/deleted during test execution
3. Review the `_compare_support_bundle_names` error message for details

#### File Naming Issues
When file name assertions fail:
1. Check the `assert_file_names` function for conventions
2. Review the file naming documentation above
3. Ensure new resource types follow established patterns

---

### Best Practices

1. **Label Consistency**: Always use the label format constants from `common.py`
2. **Error Handling**: Wrap resource collection in try/except to maximize data collection
3. **API Version Handling**: Support multiple API versions when possible
4. **Testing**: Always add integration tests for new services
5. **Documentation**: Update help text and this wiki when adding features

### Label Validation Script

To help maintain the common labeling contract, a label validation script is available (see [PR #718](https://github.com/Azure/azure-iot-ops-cli-extension/pull/718)).

**Purpose**:
- Captures all labeled and unlabeled resources based on service keywords
- Validates that runtime compute resources have the required `app.kubernetes.io/name` label
- Can be used as a release gate in CI/CD pipelines

**Usage**:
```bash
# Run the validation script (from tools directory)
./tools/get_all_unlabeled_resources.sh <service-keyword>
```

**Benefits**:
- **Early Detection**: Catch missing labels before release
- **Release Gate**: Integrate into Common Infra pipeline
- **Team Notification**: Service teams are promptly informed of labeling issues
- **Contract Enforcement**: Ensures adherence to the labeling contract across releases

**Recommendation**: Service teams should run this script as part of their PR validation to catch labeling issues early.

---

## Troubleshooting

### Bundle Creation Fails
- Check cluster connectivity: `kubectl cluster-info`
- Verify Azure credentials only if you are using Azure Kubernetes clusters:  `az account show`
- Check extension version: `az extension show -n azure-iot-ops`

### Resources Missing from Bundle
- Verify resources exist: `kubectl get <resource> -n <namespace>`
- Check labels: `kubectl get <resource> -n <namespace> --show-labels`
- Test label selector: `kubectl get <resource> -n <namespace> -l "<selector>"`
- Review API version compatibility in help text: `kubectl api-resources`

### Integration Tests Fail
- Ensure cluster has AIO deployed
- Check test logs for specific failure details
- Verify namespace names match expectations
- Review pre/post snapshots for resource changes during test
