# Unit Testing Jumpvalley's code

This document explains the current approach to unit-testing Jumpvalley. Note that it explains this as if unit-testing has already been set-up for the Jumpvalley project.

## NUnit

Jumpvalley uses [NUnit](https://nunit.org) for unit testing. NUnit is a popular unit testing framework for applications written in C#. Its popular usage decreases the chance that a contributor of the Jumpvalley project will have to learn a new unit testing framework in order to write unit tests for Jumpvalley.

## Separate folder for test code

Relative to Jumpvalley's repository root, the unit testing code is placed under the `src/test` directory.

`src/test` also contains two subdirectories, `core` and `app`. This is to separate the unit tests for the Jumpvalley Core API and the unit tests for the Jumpvalley App. The reason for this is that Jumpvalley's core API must be written with backwards-compatibility in mind (unlike the code written specifically for the Jumpvalley app).

### src/test/core

Relative to `src/test` as mentioned above, the `core` subdirectory contains the code that performs unit testing on Jumpvalley's Core API. This code is under the `JumpvalleyCoreTest` namespace.

Because code under this namespace performs unit testing on the core API (and isn't part of the core API itself), backwards-compatibility does not have to be taken into consideration for code under the `JumpvalleyCoreTest` namespace.

Code under `JumpvalleyCoreTest` is in its own assembly that's located in this directory and is named `jumpvalley_core_test.csproj`.

### src/test/app

Relative to `src/test` as mentioned above, the `app` subdirectory contains the code that performs unit testing on the code written specifically for the Jumpvalley app. This code is under the `JumpvalleyAppTest` namespace.

Code under `JumpvalleyAppTest` is in its own assembly that's located in this directory and is named `jumpvalley_app_test.csproj`.

## Excluding unit testing stuff from release builds

To optimize the file size of Jumpvalley releases, these are excluded from release builds of Jumpvalley:

- NUnit dependency
- Unit tests for the core API
- Unit tests for the code written specifically for the Jumpvalley app

To achieve this, the NUnit dependency is only listed in `jumpvalley_core_test.csproj` and `jumpvalley_app_test.csproj`.
