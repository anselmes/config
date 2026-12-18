# Configuration

A collection of configuration files and templates for development environments and system setup.

---

[![OpenSSF Scorecard][ossf-score-badge]][ossf-score-link]
[![Continuous Integration][ci-badge]][ci-link]
[![Review][review-badge]][review-link]

[ossf-score-badge]: https://api.securityscorecards.dev/projects/github.com/anselmes/config/badge
[ossf-score-link]: https://securityscorecards.dev/viewer/?uri=github.com/anselmes/config
[ci-badge]: https://github.com/anselmes/config/actions/workflows/cicd.yml/badge.svg
[ci-link]: https://github.com/anselmes/config/actions/workflows/cicd.yml
[review-badge]: https://github.com/anselmes/config/actions/workflows/required/anselmes/cicd/.github/workflows/review.yml/badge.svg
[review-link]: https://github.com/anselmes/config/actions/workflows/required/anselmes/cicd/.github/workflows/review.yml

---

## Features

Configuration files and templates for development environments and system setup:

- Dotfiles and shell configuration (`.zshrc`, `.bashrc`, `.tmux.conf`, `.ssh/`, `gpg-agent.conf`)
- Dev container definition (`.devcontainer/`)
- Network configuration: `netplan/`, `vyos/`, `ufw/` (application profiles, `before.rules` and `sysctl.conf` for `/etc/ufw/`), `wireguard/`
- Certificate authority template for `cfssl` (`cert.yaml`)
- Vault templates (`vault/`) and policies (`policy/`)
- Homebrew bundle (`Brewfile`) and container runtime config (`containerd.toml`)

## Prerequisites

- Git, with commit signing configured
- [Trunk](https://trunk.io) and [pre-commit](https://pre-commit.com) for linting and formatting
- The `gh` CLI with the `actions-lock` extension, for the workflow lockfile check

## Installation

Clone the repository, then install the pre-commit hooks:

```bash
pre-commit install
```

Copy only the files you need into place; each directory holds one kind of configuration.

## Usage

Browse the repository structure to find the configuration files you need. Each directory contains specific configuration types organized by application or purpose.

## Development

```bash
trunk check   # lint
trunk fmt     # format
```

Commits must be signed and follow the conventional commit format (see `.commitlintrc`).

## License

This project is licensed under the GNU General Public License, version 3 (GPL-3.0). See [LICENSE](LICENSE) for details.
