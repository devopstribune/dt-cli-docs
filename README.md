# dt CLI Docs

Documentation, recipes and troubleshooting notes for the official DevOps Tribune CLI, [`dt`](https://github.com/devopstribune/dt) — a developer-first DevOps, cloud and SRE terminal companion.

## Install

```bash
# Homebrew (macOS / Linux)
brew install devopstribune/tap/dt

# npm
npm i -g @devopstribune/cli

# Or run it once, without installing
npx @devopstribune/cli
```

## Quickstart

```bash
dt news
dt sys
dt status
dt update
```

## Command reference

- `dt news` — live engineering headlines: DevOps, SRE, cloud and security
- `dt sys` — local system diagnostics
- `dt cert <domain>` — TLS certificate status and expiry warnings
- `dt articles` — latest DevOps Tribune articles in your terminal
- `dt interview` — DevOps interview preparation questions
- `dt status` — system and API health status
- `dt update` — update the CLI

Deeper guides behind each command are published on [DevOps Tribune](https://devopstribune.com/?utm_source=github&utm_medium=repo&utm_campaign=dt-cli-docs).

## Troubleshooting

1. Check you are on the latest version: `dt update`.
2. Re-run the command and capture the full error output.
3. For certificate checks, confirm the hostname resolves publicly and port 443 is reachable.
4. Open an issue with your OS, install method, version and the error — redact tokens and secrets.

## Related repositories

- [dt](https://github.com/devopstribune/dt) — the CLI itself
- [awesome-devops-runbooks](https://github.com/devopstribune/awesome-devops-runbooks) — curated production runbooks
- [runbook-templates](https://github.com/devopstribune/runbook-templates) — incident and deployment templates
- [kubectl-cheat-sheets](https://github.com/devopstribune/kubectl-cheat-sheets) — everyday kubectl commands
- [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples) — TLS and issuer examples

Found a gap? Open an issue or start a discussion. If this helped you, a star helps other engineers find it.
