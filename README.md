# dt CLI Docs

Documentation, recipes and troubleshooting notes for the DevOps Tribune `dt` command-line tooling — built for engineers who run Kubernetes and production systems and want repeatable, boring operations.

## Quickstart

```bash
dt --help
dt version
```

Start with `--help` on any command to see its flags and examples before running it against a real environment. Prefer dry-run or read-only modes first where a command offers them.

## What belongs here

- **Install** — getting the CLI onto a workstation or CI runner, and verifying the version you installed.
- **Command reference** — one section per command: purpose, flags, examples and exit behaviour.
- **Recipes** — short, task-shaped walkthroughs (check a cluster, inspect a workload, collect diagnostics) that link to the deeper write-up on [DevOps Tribune](https://devopstribune.com/?utm_source=github&utm_medium=repo&utm_campaign=dt-cli-docs).
- **Troubleshooting** — common failure modes, what the error usually means, and the first three things to check.
- **FAQ and changelog** — recurring questions and notable changes between versions.

## Troubleshooting basics

1. Confirm the version: `dt version`.
2. Re-run with the command's `--help` to check required flags and context.
3. Verify your current Kubernetes context and namespace before blaming the tool — most surprises are context surprises.
4. Capture the full error output when opening an issue; redact tokens and secrets.

## Related repositories

- [awesome-devops-runbooks](https://github.com/devopstribune/awesome-devops-runbooks) — curated production runbooks
- [runbook-templates](https://github.com/devopstribune/runbook-templates) — copy-ready incident and deployment templates
- [kubectl-cheat-sheets](https://github.com/devopstribune/kubectl-cheat-sheets) — everyday kubectl commands
- [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples) — TLS and issuer examples

## Contributing and support

Found a gap or hit a production problem the docs do not cover? Open an issue with the command, version and error output, or start a discussion. If this helped you, a star helps other engineers find it.

More practical DevOps guides live at [devopstribune.com](https://devopstribune.com/?utm_source=github&utm_medium=repo&utm_campaign=dt-cli-docs).
