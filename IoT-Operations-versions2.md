# Azure IoT Operations Version Legend

## Installation Guide

To work with a specific version of Azure IoT Operations, first install the compatible CLI extension:

```bash
# Install latest GA CLI version
az extension add --upgrade --name azure-iot-ops

# Install specific CLI version for your target AIO version
az extension add --upgrade --name azure-iot-ops --version <version>

# Check current CLI version
az extension show --name azure-iot-ops
```

### CLI Version Selection by AIO Version

| Target AIO Version | Latest CLI Version | Alternative CLI Versions |
|-------------------|------------------------|-------------------------|
| 1.2.x | 2.0.0b1 | - |
| 1.1.x | 1.7.0 | 1.5.0, 1.4.0 |
| 1.0.x | 1.3.0 | 1.3.0, 1.2.0, 1.1.0, 1.0.0 |

---

## Version Matrix by AIO Release

### AIO 1.2.x (TBD)
> _Upcoming release series_

| Release Moniker | Release Date | AIO Version | Supported CLI Versions |
|-----------------|--------------|-------------|------------------------|
| 2507| TBD | 1.2.x | 2.0.0b1 |

---

### AIO 1.1.x Series

| Release Moniker | Release Date | AIO Version | Supported CLI Versions |
|-----------------|--------------|-------------|------------------------|
| 2506 | 2025-06 | 1.1.59 | 1.7.0 |
| 2504 | 2025-04 | 1.1.19 | 1.5.0, 1.4.0 |

#### Release Moniker: 2506
**AIO Version:** 1.1.59 | **Release Date:** June 20th, 2025

**Core Components**
| Component | Version | Chart Version |
|-----------|---------|---------------|
| Azure IoT Operations | 1.1.1 | 1.1.1 |
| Azure IoT MQ | 0.6.0 | 0.6.0 |
| Azure IoT Data Processor (Dataflows) | 0.5.1 | 0.5.1 |
| Azure IoT OPC UA Broker | 0.4.0 | 0.4.0 |
| Azure IoT Akri | 0.3.1 | 0.3.1 |
| Azure IoT Layered Network Management | 0.2.0 | 0.2.0 |
| Azure IoT Operations Orchestrator | 0.3.0 | 0.3.0 |

**Dependency Extensions**
| Extension | Version | Required |
|-----------|---------|----------|
| Azure Container Storage | 0.2.0 | Yes |
| Azure IoT Operations Platform | 0.3.0 | Yes |
| Azure Key Vault Secret Store | 1.5.3 | Yes |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.1.1 | 2025-06-15 | Latest, optimized for 2506 |
| 1.1.0 | 2025-06-01 | Fully compatible |

---