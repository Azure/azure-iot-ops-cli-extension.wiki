# Steps

## Identity Target Release Branch

Ensure target release branch is up to date with expected payload. Note the commit.

> Here is a GitHub [method](https://github.com/Azure/azure-iot-ops-cli-extension/compare/v1.7.0...release/2508) to compare a release branch to a previous release.

![image](https://github.com/user-attachments/assets/91933b62-1f60-4f1c-82cd-e6a31cb4096a)

You can compare against the last [released tag](https://github.com/Azure/azure-iot-ops-cli-extension/compare/v2.2.0...dev) to see what changed, but yes — we normally release from **dev**.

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