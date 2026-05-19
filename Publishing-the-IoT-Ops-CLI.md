# Steps

## Identity Target Release Branch

Ensure target release branch is up to date with expected payload. Note the commit.

> Here is a GitHub [method](https://github.com/Azure/azure-iot-ops-cli-extension/compare/v1.7.0...release/2508) to compare a release branch to a previous release.

![image](https://github.com/user-attachments/assets/91933b62-1f60-4f1c-82cd-e6a31cb4096a)

You can compare against the last [released tag](https://github.com/Azure/azure-iot-ops-cli-extension/compare/v2.2.0...dev) to see what changed, but yes — we normally release from **dev**.

## Update Arc Extension & Template Versions

Before producing the build, sync the extension version, `AIO_RELEASE`, and the embedded ARM template snapshots to match the target release branch of `azure-iot-operations-tests`.

### 1. Capture the expected payload from the release branch

Run the following against your local clone of [`azure-iot-operations-tests`](https://msazure.visualstudio.com/One/_git/azure-iot-operations-tests). It checks out the release branch, reports the commits that last touched each Bicep file, builds both ARM templates, and prints the generator + `VERSIONS` + `TRAINS` blocks you'll need.

```bash
REPO=~/workspace/azure-iot-operations-tests   # Adjust if your repo lives elsewhere
RELEASE=2605                                  # e.g. 2604, 2605
BRANCH="releases/v1.x.x/${RELEASE}"           # check the v1.x.x in the repo, use the latest one

cd "$REPO" && git fetch --quiet && git checkout "$BRANCH" && git pull --ff-only --quiet
cd "$REPO/Deployment"

echo "### Branch: $BRANCH"
echo "### HEAD commit:"
git --no-pager log -1 --format='%H  %s'

echo
echo "### Latest commit touching azure-iot-operations-enablement.bicep:"
git --no-pager log -1 --format='%H  %s' -- azure-iot-operations-enablement.bicep

echo
echo "### Latest commit touching azure-iot-operations-instance.bicep:"
git --no-pager log -1 --format='%H  %s' -- azure-iot-operations-instance.bicep

# Build both ARM templates
az bicep build --file azure-iot-operations-instance.bicep   --outfile temp-instance.json
az bicep build --file azure-iot-operations-enablement.bicep --outfile temp-enablement.json

echo
echo "===== INSTANCE (azure-iot-operations-instance.bicep) ====="
jq '{ _generator: .metadata._generator, VERSIONS: .variables.VERSIONS, TRAINS: .variables.TRAINS }' temp-instance.json

echo
echo "===== ENABLEMENT (azure-iot-operations-enablement.bicep) ====="
jq '{ _generator: .metadata._generator, VERSIONS: .variables.VERSIONS, TRAINS: .variables.TRAINS }' temp-enablement.json

rm -f temp-instance.json temp-enablement.json
```
<img alt="image" src="https://github.com/user-attachments/assets/5b682b74-62a1-44ff-a2d5-1226a0b15561" />

> Keep `bicep` current (`az bicep upgrade`) so `_generator.version` / `templateHash` match what CI produces.

### 2. Apply the values to the CLI extension

In `azure-iot-ops-cli-extension`, update the following files using the output above.

**`azext_edge/constants.py`**
- `VERSION` → next CLI version (e.g. `2.5.0` → `2.6.0`)
- `AIO_RELEASE` → new release number (e.g. `2604` → `2605`)

**`azext_edge/edge/providers/orchestration/template.py`**

For `TEMPLATE_BLUEPRINT_ENABLEMENT`:
- `commit_id` → "Latest commit touching `azure-iot-operations-enablement.bicep`"
- `metadata._generator.version` and `templateHash` → from the ENABLEMENT jq output
- `variables.VERSIONS` (`certManager`, `secretStore`) and `variables.TRAINS` → from the ENABLEMENT jq output

For `TEMPLATE_BLUEPRINT_INSTANCE`:
- `commit_id` → "Latest commit touching `azure-iot-operations-instance.bicep`"
- `metadata._generator.version` and `templateHash` → from the INSTANCE jq output
- `variables.VERSIONS.iotOperations` and `variables.TRAINS.iotOperations` → from the INSTANCE jq output

**`azext_edge/tests/edge/orchestration/test_template_unit.py`**
- Update `EXTENSION_CONFIGS` so each `(EXTENSION_TYPE_*, version, train)` tuple matches the new `VERSIONS` / `TRAINS` values above.

### 3. Verify and open the PR

```bash
pytest azext_edge/tests/edge/orchestration/test_template_unit.py
```

Open a PR titled **`build: version increments for <release> release`** (e.g. `build: version increments for 2605 release`), grouped into *Version Increments*, *Template Updates*, and *Test Data Updates* sections. See the [2604 PR](https://github.com/Azure/azure-iot-ops-cli-extension/pull/866) for reference.

### 4. Open a 2nd PR for release stable status updates

After AIO releases the stable train, we can update the `integration` status to `stable` in CLI side.

See [build: set ops 1.3.70 release train to stable](https://github.com/Azure/azure-iot-ops-cli-extension/pull/866) for reference.

## Produce Secure Build

Use the `Build and Publish Release` workflow to produce and stage a secure build and exercise min quality gates (linters, unit tests, command table eval). Choose where the build gets staged. Make sure the correct branch for the release is selected.

Stage options:

`Stage github release` - The build and related artifacts (sbom) are used to produce a **draft** github release.

`Upload wheel to storage` - The build gets staged in the well-known storage account for internal usage.

![image](https://github.com/user-attachments/assets/50e95005-0e16-4e1a-9320-6920f4374aff)


## Run Integration Tests

Use the `Integration tests` workflow. Multiple test jobs will run in parallel. Note success and failure. Categorize (is it transient?).

![image](https://github.com/user-attachments/assets/283799ec-0c4f-47da-950d-48d337a9a2ef)

## Approve Build

A user with `admin` permissions must approve the publish.

![image](https://github.com/user-attachments/assets/f44e4a6d-de0a-4415-9102-85abb733d350)

## Smoke Tests

❗ Optional but recommended.

Once release pipeline runs successfully, you should be able to get the draft build from generated draft release (Draft release should be auto generated after running release pipeline. The link can be found in the draft github release job->create release step).
Download the draft build, install and use to exercise a range of scenarios via CLI. This is generally a team effort.

## Publish draft release

If the prior steps check out, it is time to publish. Traverse to the draft release. Validate the tag that will be used to make the release is correct. Ensure release notes are captured, making any adjustments as necessary. This project uses [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) combined with the GitHub release note generation feature.

![image](https://github.com/user-attachments/assets/c8076676-219e-489f-881b-6bed3316e0c5)

You can edit the draft to publish once the draft has been tested (the pencil button on the top right), the release notes are finalized, and everything is ready to go out the door.

![image](https://github.com/user-attachments/assets/f540c89b-c636-4b96-8cbf-3e6297d78593)

## Update the extension index

Congrats on publishing the new CLI version!

To enable this version to be picked up with `az extension add --name azure-iot-ops [--version] ...` the metadata for this release must be merged with the index located in the [Azure CLI extensions](https://github.com/Azure/azure-cli-extensions) repo.

[Example](https://github.com/Azure/azure-cli-extensions/pull/8871) from a prior release.

### Steps to Generate index.json Automatically 

- Fork the Azure CLI extensions repo(azure-cli-extensions)
- Clone the Azure CLI extensions repo(azure-cli-extensions) and navigate into it 
- Create and activate a virtual environment or use your existing one.
- Install azdev using `pip install azdev` 
- Set up the repo as your extensions workspace: `azdev setup -c EDGE -r .` (this will setup the current repo as your 'extensions' repo). (if you already set up azure-cli locally, use ` azdev setup -c ../azure-cli`  instead) 
- Run the index update command `azdev extension update-index [link_to_whl_from_github]`, for example: `azdev extension update-index https://github.com/Azure/azure-iot-ops-cli-extension/releases/download/v2.2.0/azure_iot_ops-2.2.0-py3-none-any.whl`
- Commit and push the change to your fork repo. 
- Create a pull request against the main repository. Ping the repository owner for approval (contact details shared within the team)

## Q&A

**Q:** How can I ensure the target release branch is up to date with the expected payload?

**A:** As the release manager, you should maintain a clear record of what payload is expected in the release.

* Please Validate the following:  

1. Arc extension versions match what is being deployed in the CLI.

    * Reference the milestone release branch to confirm alignment. 

2. All expected changes are present, including:  

    * New features 

    * Modifications to existing functionality 

    * Cloud-side and edge-side components 

    * Regenerated REST clients (if applicable) 
***
**Q:** If the release includes incrementing the Arc extension version, where is the file located that I need to update?

**A:** Please refer to [Example](https://github.com/Azure/azure-iot-ops-cli-extension/pull/586/files#diff-3107c3cc920a8dfceeecdac1b9db0d78a1f470459c4bea7525aac9dd123e3b25) from prior release
***
**Q:** How can I determine if the AIO CLI extension version needs to be incremented?

**A:**
* Check the current version in the release branch: 

  * If the version has already been released, it definitely needs to be incremented. 

* Align with the team: Confirm with the team whether an extension version update is required. 
***
**Q:** Which areas should I focus on during smoke testing? 

**A:** 

* If the release only updates the Arc extension version: 

  * At minimum, verify that `az iot ops upgrade` works as expected. 

* If the release includes additional changes: 

  * Review the changelog to identify updated feature areas. 

  * Focus testing on:  

    * Newly added or modified features 

    * Any functionality that lacks integration test coverage 