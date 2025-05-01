# Clone

## Premise

Clone analyzes an instance then reproduces it in an infrastructure-as-code manner via ARM templates. The output of clone may be applied directly to another arc connected cluster, and/or saved locally to use at another time (potentially with modification).

The clone definition being a generic ARM template, can be deployed via existing tools. See https://aka.ms/aio-clone-deploy for details about ways to deploy ARM templates.

## Compatibility

Clone is _currently_ compatible with the following IoT Operations instance version range: `1.0.34>=,<1.2.0`.

## How to use

Ensure you have a clone capable Azure IoT Operations CLI installed.