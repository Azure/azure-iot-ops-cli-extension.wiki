# Steps

## Identity Target Release Branch

Ensure target release branch is up to date with expected payload. Note the commit.

> Here is a GitHub [method](https://github.com/Azure/azure-iot-ops-cli-extension/compare/v1.7.0...release/2508) to compare a release branch to a previous release.

![image](https://github.com/user-attachments/assets/91933b62-1f60-4f1c-82cd-e6a31cb4096a)

## Produce Secure Build

Use the `Build and Publish Release` workflow to produce and stage a secure build and exercise min quality gates (linters, unit tests, command table eval). Choose where the build gets staged.

Stage options:

`Stage github release` - The build and related artifacts (sbom) are used to produce a **draft** github release.

`Upload wheel to storage` - The build gets staged in the well-known storage account for internal usage.

![image](https://github.com/user-attachments/assets/50e95005-0e16-4e1a-9320-6920f4374aff)


## Run Integration Tests

Multiple test jobs will run in parallel. Note success and failure. Categorize (is it transient?).

![image](https://github.com/user-attachments/assets/283799ec-0c4f-47da-950d-48d337a9a2ef)

## Approve Build

A user with `admin` permissions must approve the publish.

![image](https://github.com/user-attachments/assets/f44e4a6d-de0a-4415-9102-85abb733d350)

## Smoke Tests

❗ Optional but recommended.

Download the draft build, install and use to exercise a range of scenarios via CLI. This is generally a team effort.

## Publish draft release

If the prior steps check out, it is time to publish. Traverse to the draft release. Validate the tag that will be used to make the release is correct. Ensure release notes are captured, making any adjustments as necessary. This project uses [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) combined with the GitHub release note generation feature.

![image](https://github.com/user-attachments/assets/c8076676-219e-489f-881b-6bed3316e0c5)

## Update the extension index

Congrats on publishing the new CLI version!

To enable this version to be picked up with `az extension add --name azure-iot-ops [--version] ...` the metadata for this release must be merged with the index located in the [Azure CLI extensions](https://github.com/Azure/azure-cli-extensions) repo.

[Example](https://github.com/Azure/azure-cli-extensions/pull/8871) from a prior release.
