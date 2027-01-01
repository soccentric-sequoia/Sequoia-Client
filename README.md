# Sequoia-Client

On-device gRPC client that runs Sequoia hardware tests and reports the results.

Sequoia-Client is a C++17 daemon for Intel x86 (LattePanda). It takes run commands from Sequoia-Server, runs the tests through Sequoia-HAL and streams the results back. Test scripts can also call it directly through Sequoia-PySDK.

## Features

- Outbound gRPC stream to Sequoia-Server (port 50051 by default) that carries run commands, results, logs and status, and reconnects with exponential backoff
- Inbound `HalService` gRPC endpoint (port 50052 by default) that Sequoia-PySDK calls directly
- Run modes: single-shot, long-term, monitoring and event-based, with pause, resume and stop
- Test adapters for 35 hardware modules, calling the Sequoia-HAL C++ library
- SQLite spool that keeps results until the server acknowledges them and replays them after a reconnect
- Log forwarding from `/dev/kmsg` and `/var/log/syslog`
- Unix diagnostic socket that returns the connection state, spool size and active runs as JSON

## Status

- Tested by the repository: unit tests for result serialisation and the run orchestrator. They run in an ARM64 container under QEMU.
- Not recorded: any test result on Intel x86 (LattePanda) hardware.
- `systemd/sequoia-client.service` is malformed. Its `[Service]` line is joined to the line before it, so systemd finds no start command. The Yocto recipe installs the same file. Repair it before you rely on the service.
- `conf/client.conf` is rejected because its `server_address` line is part of a comment. Start from `conf/client.conf.sample`.
- The module list in Sequoia-HAL (`protos/registry/modules.yaml`) currently contains only comments. The client starts with a warning and reports no modules, so Sequoia-PySDK cannot discover any.
- Modules without a real adapter report a skipped result. A skipped result is not evidence that hardware works.
- TLS with certificate file paths does not work: the client passes the paths to gRPC instead of the file contents. Only plaintext is usable.
- `HalService` calls ignore the module configuration, event expression and monitor items in the request.
- `log_paths` is accepted but not used.
- The Docker build produces ARM64 binaries. They do not run on the x86-64 board. Build for the board with the Yocto recipe.
- `run.sh` has a shell syntax error and does not run. Start the binary directly.

## Quick start

You need:

- A Linux host with Docker, usable without sudo, and Make
- Sequoia-HAL checked out next to this repository; `make setup` clones it if it is missing

```bash
git clone https://github.com/soccentric-sequoia/Sequoia-Client.git
cd Sequoia-Client
make setup
make build
```

The binaries are in `build/cross/bin`. They are for ARM64, not for the Sequoia board (see Status). On the board, use the client that the Yocto image installs.

## Configuration

The client reads `/etc/sequoia/client.conf` (TOML) unless you pass `--config`. Options: `--config PATH` and `--debug`. Put `--debug` first.

Minimal configuration for the board, in `/etc/sequoia/client.conf`:

```toml
server_address = "192.168.1.100"   # your Sequoia-Server
server_port    = 50051
```

| Key | Default |
|---|---|
| `server_address` | required |
| `server_port` | `50051` |
| `hal_service_bind` | `0.0.0.0` |
| `hal_service_port` | `50052` |
| `spool_path` | `/var/lib/sequoia/spool/spool.db` |
| `result_spool_cap_bytes` | 2 GiB |
| `log_spool_cap_bytes` | 500 MiB |
| `client_id_path` | `/var/lib/sequoia/client_id`, created at first start |
| `modules_yaml_path` | `/etc/sequoia/modules.yaml` |
| `tls_ca`, `tls_cert`, `tls_key` | empty; see Status |

For a local trial, `conf/client.conf.dev` binds to loopback and expects a server on `127.0.0.1:50051`.

`HalService` is meant for a trusted lab network. On any other network, set `hal_service_bind = "127.0.0.1"` or restrict the port with a firewall.

### Service

The unit file is `systemd/sequoia-client.service`; it is meant to run `/usr/bin/sequoia-client` as the user `sequoia`, but it does not load correctly at present (see Status). After you repair and install it, manage it as usual:

```bash
systemctl status sequoia-client
journalctl -u sequoia-client
```

The meta-sequoia recipe installs the client in `sequoia-image-ivv`, not in the production image.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Check Docker, buildx and ARM64 emulation, and clone the HAL if it is missing |
| `make build` | Build in Docker for ARM64 |
| `make test` | Run the unit tests in Docker (ARM64 under QEMU) |
| `make list` | List the built programs |
| `make deploy`, `make deploy-a`, `make deploy-b` | Copy the build to both boards, or to one |
| `make run-a [name]`, `make run-b [name]` | Run one program on a board, or all of them without a name |
| `make docker-shell` | Open a shell in the build container |
| `make clean` | Remove the build directory |
| `make ci` | Run the setup, build, test and lint stages through `bootstrap.sh` |
| `make help` | List all targets |

`make format`, `make lint` and `make doc` exist, but the Docker image does not contain clang-format, cppcheck or Doxygen, so they fail.

Deployment copies to `/tmp/acu-test` on the boards given by `IP_A` and `IP_B`, for example `make deploy-a IP_A=192.168.1.50`. The SSH user comes from `HAL_SSH_USER` (default `root`) and an optional password from `HAL_SSH_PASS`, which needs `sshpass`. Use it only on a trusted lab network.

## Testing

```bash
make test
```

This runs the unit tests for result serialisation and the run orchestrator in Docker. No board or server is needed. Add or change tests in `tests/`.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Daemon: configuration, stream, spool, run orchestrator, adapters, `HalService`, logs |
| `conf/` | Example configuration files |
| `systemd/` | Service unit |
| `tests/` | GoogleTest unit tests |
| `cmake/` | CMake helper modules |
| `docker/` | Build image |
| `docs/` | Guides and the system diagram |
| `bootstrap.sh` | Runs the CI stages |

## How it fits
![How Sequoia-Client fits in](docs/diagrams/system.drawio.svg)

It builds against Sequoia-HAL, streams results to Sequoia-Server over gRPC, and serves a gRPC HalService that Sequoia-PySDK calls. meta-sequoia packages it into the IV&V image.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
