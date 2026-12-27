# Getting started with Sequoia-Client

## Prerequisites
Docker usable without sudo, and Sequoia-HAL checked out at `../Sequoia-HAL`.

## Build
```bash
make setup
make build
```

## Run
Deploy to a test device and run the binaries (addresses are `IP_A`/`IP_B` in the Makefile; set `HAL_SSH_USER` and `HAL_SSH_PASS`):

```bash
make run-a
```

The daemon itself takes a configuration file; see `conf/client.conf.sample`:

```bash
sequoia-client --config /etc/sequoia/client.conf
```

## Test
```bash
make test
```

## Troubleshooting
- gRPC connection failures: check `server_address` in `/etc/sequoia/client.conf` and that Sequoia-Server is reachable. More cases are in [overview.md](overview.md).
- `run.sh` currently fails a shell syntax check (`bash -n`); its line breaks appear to be damaged.
