# Sequoia-Client

## Overview
Sequoia-Client is a C++17 daemon that runs hardware validation tests on the device and streams the results to a server, buffering them in SQLite when the network is down. It runs on ARM64 or x86_64 Linux; the Makefile cross-builds for ARM64 in Docker.

## How it fits
![How Sequoia-Client fits in](docs/diagrams/system.drawio.svg)

It builds against Sequoia-HAL, streams results to Sequoia-Server over gRPC, and serves a gRPC HalService that Sequoia-PySDK calls. meta-sequoia packages it into the IV&V image.

## Getting started
See [Getting started](docs/getting-started.md).
Background and earlier notes: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
