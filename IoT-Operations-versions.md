# Azure IoT Operations Version Legend

## Installation Guide

To work with a specific version of Azure IoT Operations, first install the compatible CLI extension:

```bash
# Install latest GA CLI version
az extension add --upgrade --name azure-iot-ops

# Install latest CLI version allowing preview builds
az extension add --upgrade --name azure-iot-ops --allow-preview

# Install specific CLI for your target AIO version
az extension add --upgrade --name azure-iot-ops --version <version>

# Check current CLI version
az extension show --name azure-iot-ops
```

### CLI Version Selection by AIO Version

| Target AIO Version | Latest CLI Version |
|-------------------|------------------------|
| 1.6.x (public preview) | 2.12.0 |
| 1.5.x                  | 2.12.0 |
| 1.6.x (public preview) | 2.11.2 |
| 1.5.x                 | 2.11.2 |
| 1.4.x | 2.10.0 |
| 1.3.x | 2.7.0 |
| 1.2.x | 2.3.0 |
| 1.1.x | 1.7.1 |
| 1.0.x | 1.3.0 |

---

## Version Matrix by AIO Release

#### AIO 1.6.x Series (Public Preview)
> Latest public preview series

| Release Moniker | CLI Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|------------------|-------------|--------------------|-------------------------|
| [prev2612](#prev2612-public-preview) preview | 2026-12-14 | 1.6.0-preview.115 | 1.6.0-preview.60 | 2.12.0 |
| [prev2610](#prev2610-public-preview) preview | 2026-11-07 | 1.6.0-preview.60 | N/A | 2.11.2 |

> Upgrading from 1.6.0-preview.60 to the latest version has a restriction: MCP must be disabled before upgrading. See the details here: [Preview AIO upgrade restriction](https://github.com/Azure/azure-iot-operations/releases#release-v1.6.0-preview.115)

#### AIO 1.5.x Series
> Latest GA series

> **Supported version window (N-2):** 1.5.x, 1.4.x, and 1.3.x. The 1.2.x series is outside this window; older series remain listed below for historical reference. See [Azure IoT Operations versions, support, and licensing](https://learn.microsoft.com/azure/iot-operations/overview-support).

> Install Compatibility: 64-bit Azure CLI installation is required.

| Release Moniker | CLI Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|------------------|-------------|--------------------|-------------------------|
| [2612](#2612) GA | 2026-12-14 | 1.5.87 | 1.5.45, 1.4.112, 1.4.73, 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38 | 2.12.0 |
| [2612](#2612) Azure Government (Fairfax) public preview | 2026-12-14 | 1.5.87 | 1.5.46 | 2.12.0 |
| [2610](#2610) GA | 2026-11-07 | 1.5.45 | 1.4.112, 1.4.73, 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38 | 2.11.2 |
| [2610](#2610) Azure Government (Fairfax) public preview | 2026-11-07 | 1.5.46 | N/A | 2.11.2 |

> The Public Azure GA source-version list reflects published patches in the preceding two minor series. Individual upgrade paths require release qualification.

#### AIO 1.4.x Series

> Install Compatibility: 64-bit Azure CLI installation is required.

| Release Moniker | Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|--------------|-------------|-------------|------------------------|
| [2609](#2609) | 2026-09-25 | 1.4.112 | 1.4.73, 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112 | 2.10.0 |
| [2608](#2608) | 2026-08-20 | 1.4.73 | 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112 | 2.9.0 |
| [2607](#2607) | 2026-07-23 | 1.4.41 | 1.3.137, 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112 | 2.8.0 |

#### AIO 1.3.x Series

| Release Moniker | Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|--------------|-------------|-------------|------------------------|
| [2606](#2606) | 2026-06-23 | 1.3.137 | 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59 | 2.7.0 |
| [2605](#2605) | 2026-05-26 | 1.3.105 | 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59 | 2.6.0 |
| [2604](#2604) | 2026-04-21 | 1.3.70 | 1.3.38, 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59 | 2.5.0 |
| [2603](#2603) | 2026-03-23 | 1.3.38 | 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59 | 2.4.0 |

#### AIO 1.2.x Series
> Series summary

| Release Moniker | Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|--------------|-------------|-------------|------------------------|
| [2602](#2602) | 2026-02-12 | 1.2.189 | 1.2.154, 1.2.112, 1.1.69, 1.1.59 | 2.3.0 |
| [2512](#2512) | 2025-12-16 | 1.2.154 | 1.2.112, 1.1.69, 1.1.59 | 2.2.0, 2.1.0 |
| [2510](#2510) GA | 2025-11-05 | 1.2.112 | 1.1.69, 1.1.59 | 2.0.1 |
| [2509](#2509) preview | 2025-10-01 | 1.2.72 | ❌ | 2.0.0b3 (preview) |
| [2507](#2507) preview | 2025-07-31 | 1.2.36 | ❌ | 2.0.0b2 (preview) |

#### AIO 1.1.x Series
> Series summary

| Release Moniker | Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|--------------|-------------|-------------|------------------------|
| [2508](#2508) | 2025-09-02 | 1.1.69 | 1.1.x, 1.0.x | 1.7.1 |
| [2506](#2506) | 2025-06-20 | 1.1.59 | 1.1.x, 1.0.x | 1.7.0 |
| [2504](#2504) | 2025-04-29 | 1.1.19 | 1.0.x | 1.5.0, 1.4.0 |

#### AIO 1.0.x Series
> Series summary

| Release Moniker | Release Date | AIO Version | Upgrade From (AIO) | Compatible CLI Versions |
|-----------------|--------------|-------------|-------------|------------------------|
| [2503](#2503) | 2025-03-19 | 1.0.34 | 1.0.x | 1.3.0 |
| [2502](#2502) | 2025-02-18 | 1.0.15 | 1.0.x | 1.2.0 |
| [2501](#2501) | 2025-01-21 | 1.0.9 | 1.0.x | 1.1.0 |
| [2411](#2411-GA) GA | 2024-11-13 | 1.0.9 | ❌ | 1.0.0 |

---

## AIO 1.6.x (Public Preview)

### [prev2612](https://github.com/Azure/azure-iot-operations/releases/tag/v1.6.0-preview.115) Public Preview

**AIO Version:** 1.6.0-preview.115 **|** **CLI Release Date:** 2026-12-14 **|** **Release Train:** preview

**Upgrade From (AIO):** 1.6.0-preview.60
> When upgrading from v1.6.0-preview.60 with the earlier MCP deployment enabled, disable MCP before upgrading and re-enable it after the upgrade completes. See the [2612 preview upgrade considerations](https://github.com/Azure/azure-iot-operations/releases/tag/v1.6.0-preview.115).

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.7.2 |
| Data Flows | 1.7.5 |
| Connectors | 1.6.1-preview.4 |
| Akri | 1.4.0-preview.10 |
| Schema Registry | 0.2.0 |
| Device Registry | 1.2.8 |
| AIO Observability | 0.2.57 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|-------|
| Cert Manager | 1.3.0 | stable |
| Key Vault Secret Store | 1.7.1 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.12.0 | 2026-12-14  | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.12.0); select the preview runtime with `az iot ops create --use-preview`. |


### [prev2610](https://github.com/Azure/azure-iot-operations/releases/tag/v1.6.0-preview.60) Public Preview

**AIO Version:** 1.6.0-preview.60 **|** **CLI Release Date:** November 7, 2026 **|** **Release Train:** preview

**Upgrade From (AIO):** N/A — no source upgrade versions documented for this public preview entry.

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.6.3 |
| Data Flows | 1.7.2 |
| Connectors | 1.5.22 |
| Akri | 1.4.0-preview.8 |
| Schema Registry | 0.1.3 |
| Device Registry | 1.2.2 |
| AIO Observability | 0.2.54 |

> The preview Schema Registry component uses the `aio-edge-registry` Helm chart.

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|-------|
| Cert Manager | 1.2.3 | stable |
| Key Vault Secret Store | 1.6.1 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.11.2 | November 7, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.11.2); select the preview runtime with `az iot ops create --use-preview`. |

## AIO 1.5.x

### [2612](https://github.com/Azure/azure-iot-operations/releases/tag/v1.5.87)
**Public GA AIO Version:** 1.5.87 **|** **CLI Release Date:** 2026-12-14 **|** **Release Train:** stable

**Public GA AIO Upgrade From (AIO):** 1.5.45, 1.4.112, 1.4.73, 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38

**Azure Government (Fairfax) AIO Version:** 1.5.87 **|** **Availability:** Public Preview **|** **Release Train:** stable

**Fairfax Upgrade From (AIO):** 1.5.46

> Azure Government (Fairfax): CLI 2.12.0 also selects AIO 1.5.87 on the stable train in Azure Government, using the shared GA instance template. This is separate from the Public Azure preview runtime selected with `--use-preview`.

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.6.5 |
| Data Flows | 1.6.9 |
| Connectors | 1.5.104 |
| Akri | 1.3.3 |
| Schema Registry | 1.3.27 |
| Device Registry | 1.2.8 |
| AIO Observability | 0.2.57 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|-------|
| Cert Manager | 1.3.0 | stable |
| Key Vault Secret Store | 1.7.1 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.12.0 | 2026-12-14 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.12.0) |

### [2610](https://github.com/Azure/azure-iot-operations/releases/tag/v1.5.45)

**AIO Version:** 1.5.45 **|** **CLI Release Date:** November 7, 2026 **|** **Release Train:** stable

**Upgrade From (AIO):** 1.4.112, 1.4.73, 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38

> These are published patches in the preceding two minor series. Individual upgrade paths require release qualification.

**Azure Government (Fairfax) Version:** 1.5.46 **|** **Availability:** Public Preview **|** **Release Train:** stable

> Azure Government uses AIO 1.5.46 in US Gov Virginia. The CLI automatically selects this version when deploying to Azure Government. This is separate from the Public Azure preview runtime selected with `--use-preview`. See [Azure Government release notes](https://github.com/Azure/azure-iot-operations/releases/tag/v1.5.45#azure-government-public-preview).


**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.6.3 |
| Data Flows | 1.6.4 |
| Connectors | 1.5.22 |
| Akri | 1.3.1 |
| Schema Registry | 1.3.22 |
| Device Registry | 1.2.2 |
| AIO Observability | 0.2.53 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|-------|
| Cert Manager | 1.2.3 | stable |
| Key Vault Secret Store | 1.6.1 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.11.2 | November 7, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.11.2); Public Azure GA: 1.5.45; Azure Government (Fairfax) public preview: 1.5.46. |

## AIO 1.4.x

### [2609](https://github.com/Azure/azure-iot-operations/releases/tag/v1.4.112)

**AIO Version:** 1.4.112 **|** **Release Date:** September 25, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.4.73, 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.5.5 |
| Data Flows | 1.5.6 |
| Connectors | 1.4.14 |
| Akri | 1.2.2 |
| Schema Registry | 1.3.20 |
| Device Registry | 1.2.2 |
| AIO Observability | 0.2.49 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|-------|
| Cert Manager | 1.1.2 | stable |
| Key Vault Secret Store | 1.5.3 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.10.0 | September 25, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.10.0) |

### [2608](https://github.com/Azure/azure-iot-operations/releases/tag/v1.4.73)

**AIO Version:** 1.4.73 **|** **Release Date:** August 19, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.4.41, 1.3.137, 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.5.3 |
| Data Flows | 1.5.5 |
| Connectors | 1.4.10 |
| Akri | 1.2.2 |
| Schema Registry | 1.3.18 |
| Device Registry | 1.2.2 |
| AIO Observability | 0.2.48 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|-------|
| Cert Manager | 1.0.0 | stable |
| Key Vault Secret Store | 1.5.2 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.9.0 | August 19, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.9.0) |

### [2607](https://github.com/Azure/azure-iot-operations/releases/tag/v1.4.41)

**AIO Version:** 1.4.41 **|** **Release Date:** July 23, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.3.137, 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112


**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.5.2 |
| Data Flows | 1.5.4 |
| Connectors | 1.4.8 |
| Akri | 1.2.1 |
| Schema Registry | 1.3.17 |
| Device Registry | 1.2.2 |
| AIO Observability | 0.2.46 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.14.0 | stable |
| Key Vault Secret Store | 1.5.1 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.8.0 | July 23, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.8.0) |

## AIO 1.3.x

### [2606](https://github.com/Azure/azure-iot-operations/releases/tag/v1.3.137)

 **AIO Version:** 1.3.137 **|** **Release Date:** June 23, 2026 **|** **Release Train:** stable

 ⏫ **Upgrade From (AIO):** 1.3.105, 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59

 **Core Components**
 | Component | Version |
 |-----------|---------|
 | Mqtt Broker | 1.4.8 |
 | Data Flows | 1.4.13 |
 | Connectors | 1.3.11 |
 | Akri | 1.1.17 |
 | Schema Registry | 1.3.14 |
 | Device Registry | 1.2.1 |
 | AIO Observability | 0.2.41 |

 **Dependency Extensions**
 | Extension | Version | Train |
 |-----------|---------|---------|
 | Cert Manager | 0.13.3 | stable |
 | Key Vault Secret Store | 1.5.0 | stable |

 **Compatible CLI Versions**
 | CLI Version | Release Date | Notes |
 |-------------|--------------|-------|
 | 2.7.0 | June 23, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.7.0) |

 ---

### [2605](https://github.com/Azure/azure-iot-operations/releases/tag/v1.3.105)

**AIO Version:** 1.3.105 **|** **Release Date:** May 26, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.3.70, 1.3.38, 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.4.6 |
| Data Flows | 1.4.11 |
| Connectors | 1.3.9 |
| Akri | 1.1.12 |
| Schema Registry | 1.3.11 |
| Device Registry | 1.2.1 |
| AIO Observability | 0.2.38 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.12.0 | stable |
| Key Vault Secret Store | 1.4.1 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.6.0 | May 21, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.6.0) |

---

### [2604](https://github.com/Azure/azure-iot-operations/releases/tag/v1.3.70)

**AIO Version:** 1.3.70 **|** **Release Date:** April 21, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.3.38, 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.4.3 |
| Data Flows | 1.4.7 |
| Connectors | 1.3.6 |
| Akri | 1.1.8 |
| Schema Registry | 1.3.10 |
| Device Registry | 1.2.1 |
| AIO Observability | 0.2.34 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.11.0 | stable |
| Key Vault Secret Store | 1.4.0 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.5.0 | April 21, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.5.0) |

---

### [2603](https://github.com/Azure/azure-iot-operations/releases/tag/v1.3.38)

**AIO Version:** 1.3.38 **|** **Release Date:** March 23, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.2.189, 1.2.154, 1.2.112, 1.1.69, 1.1.59

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.4.2 |
| Data Flows | 1.4.6 |
| Connectors | 1.3.4 |
| Akri | 1.1.6 |
| Schema Registry | 1.3.7 |
| Device Registry | 1.2.1 |
| AIO Observability | 0.2.34 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.10.2 | stable |
| Key Vault Secret Store | 1.3.0 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.4.0 | March 23, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.4.0) |

---

## AIO 1.2.x

### [2602](https://github.com/Azure/azure-iot-operations/releases/tag/v1.2.189)

**AIO Version:** 1.2.189 **|** **Release Date:** Feb 12, 2026 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.2.154, 1.2.112, 1.1.69, 1.1.59

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.3.11 |
| Data Flows | 1.3.15 |
| Connectors | 1.2.88 |
| Akri | 1.0.22 |
| Schema Registry | 1.3.4 |
| Device Registry | 1.2.0 |
| AIO Observability | 0.2.31 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.9.0 | stable |
| Key Vault Secret Store | 1.1.6 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.3.0 | Feb 12, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.3.0) |

---

### [2512](https://github.com/Azure/azure-iot-operations/releases/tag/v1.2.154)

**AIO Version:** 1.2.154 **|** **Release Date:** Dec 16, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.2.112, 1.1.69, 1.1.59

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.3.8 |
| Data Flows | 1.3.12 |
| Connectors | 1.2.87 |
| Akri | 1.0.20 |
| Schema Registry | 1.3.3 |
| Device Registry | 1.1.8 |
| AIO Observability | 0.2.29 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.7.0 | stable |
| Key Vault Secret Store | 1.1.5 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.2.0 | Jan 21, 2026 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.2.0) |
| 2.1.0 | Dec 04, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.1.0) |

---

### [2510](https://github.com/Azure/azure-iot-operations/releases/tag/v1.2.112)

**AIO Version:** 1.2.112 **|** **Release Date:** Nov 5, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.1.69, 1.1.59

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.3.6 |
| Data Flows | 1.3.10 |
| Connectors | 1.2.83 |
| Akri | 1.0.14 |
| Schema Registry | 1.3.1 |
| Device Registry | 1.1.8 |
| AIO Observability | 0.2.27 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Cert Manager | 0.6.2 | stable |
| Key Vault Secret Store | 1.0.2 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.0.1 | Oct 29, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.0.1) |

---

### [2509](https://github.com/Azure/azure-iot-operations/releases/tag/v1.2.72)

**AIO Version:** 1.2.72 **|** **Release Date:** Oct 1, 2025 **|** **Release Train:** preview

⏫ **Upgrade From (AIO):** ❌

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.2.8 |
| Data Flows | 1.2.13 |
| Connectors | 1.2.27 |
| Akri | 0.8.11 |
| Schema Registry | 1.2.2 |
| Device Registry | 1.1.3 |
| AIO Observability | 0.2.12 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| IoT Operations Platform | 0.7.29 | preview |
| Key Vault Secret Store | 0.10.0 | preview |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.0.0b3 | Sept 23, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.0.0b3) |

---

### [2507](https://github.com/Azure/azure-iot-operations/releases/tag/v1.2.36)

**AIO Version:** 1.2.36 **|** **Release Date:** July 31, 2025 **|** **Release Train:** preview

⏫ **Upgrade From (AIO):** ❌

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.2.5 |
| Data Flows | 1.2.10 |
| Connectors | 1.2.22 |
| Akri | 0.8.8 |
| Schema Registry | 0.1.22 |
| Device Registry | 1.1.2 |
| AIO Observability | 0.2.6 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.6.0 | stable |
| IoT Operations Platform | 0.7.25 | preview |
| Key Vault Secret Store | 0.10.0 | preview |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 2.0.0b2 | July 30, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v2.0.0b2) |

---

## AIO 1.1.x

### [2508](https://github.com/Azure/azure-iot-operations/releases/tag/v1.1.69)

**AIO Version:** 1.1.69 **|** **Release Date:** Sept 2, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.1.x, 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.1.18 |
| Data Flows | 1.1.18 |
| Connectors | 1.1.15 |
| Akri | 0.7.14 |
| Schema Registry | 1.1.0 |
| Device Registry | 1.0.0 |
| AIO Observability | 0.1.4 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.6.0 | stable |
| IoT Operations Platform | 0.7.25 | preview |
| Key Vault Secret Store | 0.10.0 | preview |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.7.1 | August 26, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.7.1) |

---

### [2506](https://github.com/Azure/azure-iot-operations/releases/tag/v1.1.59)

**AIO Version:** 1.1.59 **|** **Release Date:** June 20, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.1.x, 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.1.17 |
| Data Flows | 1.1.15 |
| Connectors | 1.1.13 |
| Akri | 0.7.13 |
| Schema Registry | 0.1.18 |
| Device Registry | 1.0.0 |
| AIO Observability | 0.1.4 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.5.3 | stable |
| IoT Operations Platform | 0.7.21 | preview |
| Key Vault Secret Store | 0.9.4 | preview |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.7.0 | June 17, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.7.0) |

---

### [2504](https://github.com/Azure/azure-iot-operations/releases/tag/v1.1.19)

**AIO Version:** 1.1.19 **|** **Release Date:** April 29, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.1.7 |
| Data Flows | 1.1.8 |
| Connectors | 1.1.7 |
| Akri | 0.7.10 |
| Schema Registry | 0.1.15 |
| Device Registry | 1.0.0 |
| AIO Observability | 0.0.7 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.4.0 | stable |
| IoT Operations Platform | 0.7.12 | preview |
| Key Vault Secret Store | 0.8.2 | preview |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.5.0 | May 8, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.5.0) |
| 1.4.0 | April 25, 2025 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.4.0) |

## AIO 1.0.x

### [2503](https://github.com/Azure/azure-iot-operations/releases/tag/v1.0.34)

**AIO Version:** 1.0.34 **|** **Release Date:** March 19, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.0.8 |
| Data Flows | 1.0.7 |
| Connectors | 1.0.4 |
| Akri | 0.6.3 |
| Schema Registry | 0.1.14 |
| Device Registry | 1.0.0 |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.3.2 | stable |
| IoT Operations Platform | 0.7.11 | preview |
| Key Vault Secret Store | 0.8.2 | preview |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.3.0 | 2025-03-19 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.3.0) |

---

### [2502](https://github.com/Azure/azure-iot-operations/releases/tag/v1.0.15)

**AIO Version:** 1.0.15 **|** **Release Date:** February 18, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.0.6 |
| Data Flows | 1.0.6 |
| Connectors | x |
| Akri | x |
| Schema Registry | x |
| Device Registry | x |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.2.4 | stable |
| IoT Operations Platform | 0.7.11 | preview |
| Key Vault Secret Store | 0.7.5 | preview |
| Open Service Mesh | 1.2.10 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.2.0 | 2025-02-18 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.2.0) |

---

### [2501](https://github.com/Azure/azure-iot-operations/releases/tag/v1.0.9-2501)

**AIO Version:** 1.0.9 **|** **Release Date:** January 21, 2025 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.0.4 |
| Data Flows | 1.0.5 |
| Connectors | x |
| Akri | x |
| Schema Registry | x |
| Device Registry | x |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.2.3 | stable |
| IoT Operations Platform | 0.7.6 | preview |
| Key Vault Secret Store | 0.6.7 | preview |
| Open Service Mesh | 1.2.10 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.1.0 | 2025-01-21 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.1.0) |

---

### [2411](https://github.com/Azure/azure-iot-operations/releases/tag/v1.0.9-2501) GA

**AIO Version:** 1.0.9 **|** **Release Date:** November 13, 2024 **|** **Release Train:** stable

⏫ **Upgrade From (AIO):** 1.0.x

**Core Components**
| Component | Version |
|-----------|---------|
| Mqtt Broker | 1.0.4 |
| Data Flows | 1.0.5 |
| Connectors | x |
| Akri | x |
| Schema Registry | x |
| Device Registry | x |

**Dependency Extensions**
| Extension | Version | Train |
|-----------|---------|---------|
| Container Storage | 2.2.2 | stable |
| IoT Operations Platform | 0.7.6 | preview |
| Key Vault Secret Store | 0.6.7 | preview |
| Open Service Mesh | 1.2.10 | stable |

**Compatible CLI Versions**
| CLI Version | Release Date | Notes |
|-------------|--------------|-------|
| 1.0.0 | 2024-11-13 | [Release](https://github.com/Azure/azure-iot-ops-cli-extension/releases/tag/v1.0.0) |

---