# Migration Guide for v1.1.0

Hyperledger FireFly v1.1.0 is the next planned minor release. Although labeled as "minor", it includes significant new functionality around namespaces and plugins, as detailed in [FIR-12](https://github.com/hyperledger/firefly-fir/pull/12). As a result, upgrading an existing FireFly environment from any prior release may require special steps depending on the functionality used. This guide will attempt to lay out the required steps to migrate a pre-existing environment in all cases.

## Before Upgrading

**Upgrade to latest v1.0.x patch release**

Before upgrading to v1.1.0, it is _strongly_ recommended to upgrade to the latest v1.0.x patch release (v1.0.3 as of the writing this document). Do not proceed any further in this guide until all nodes are successfully running the latest patch release version.

**Fix any deprecated config usage**

All items in FireFly's YAML config that were _deprecated_ at any time in the v1.0.x line are now _unsupported_ in v1.1.0. After upgrading to the latest v1.0.x patch release, you should therefore look for any deprecation warnings when starting FireFly, and ensure they are fixed before upgrading to v1.1.0. Failure to do so will cause your config file to be rejected in v1.1.0, and FireFly will fail to start.