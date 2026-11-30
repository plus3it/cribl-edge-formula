# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

The formula installs and configures the [Cribl Edge](https://docs.cribl.io/edge/about/) agent. The `cribl-edge` state includes three parts. `cribl-edge.package` installs `curl` and `gzip` and extracts the Cribl archive into the install path. `cribl-edge.config` replaces `<install_path>/log` with a symlink to the OS log directory (default `/var/log/cribl-edge`) and sets Edge run mode. `cribl-edge.service` enables and starts the `cribl-edge.service` systemd unit. `cribl-edge.clean` stops the service and removes the unit file, the install directory and the log directory. The default archive is the Linux x64 build, and the service states use systemd.

### Formula-specific files

- `cribl-edge/parameters/defaults.yaml`: default values (archive URL and hash, install path, log directory, service name and unit file). `map.jinja` merges them with grain-based parameter files and the `cribl-edge:lookup` and `cribl-edge` pillar keys.
- `cribl-edge/libmapstack.jinja`, `libmatchers.jinja`, `libsaltcli.jinja`: helpers that `map.jinja` uses to build `mapdata`.

### Deviations from the salt-formula profile

- `.github/workflows/test.yml` calls the generic `test.yml` reusable workflow from plus3it/actions-workflows, not `test-salt-linux.yml`. It has no state or pillar matrix to update.
- There is no `tests/pillar/` directory. `tests/` holds only `.gitkeep`.
