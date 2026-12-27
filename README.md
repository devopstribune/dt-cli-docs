<div align="center">

# 💻 dt CLI Docs

**Documentation for [`dt`](https://github.com/devopstribune/dt) — the DevOps, cloud and SRE terminal companion.**

[![Stars](https://img.shields.io/github/stars/devopstribune/dt-cli-docs?style=for-the-badge)](https://github.com/devopstribune/dt-cli-docs/stargazers)
[![Forks](https://img.shields.io/github/forks/devopstribune/dt-cli-docs?style=for-the-badge)](https://github.com/devopstribune/dt-cli-docs/forks)
[![Issues](https://img.shields.io/github/issues/devopstribune/dt-cli-docs?style=for-the-badge)](https://github.com/devopstribune/dt-cli-docs/issues)
[![Last commit](https://img.shields.io/github/last-commit/devopstribune/dt-cli-docs?style=for-the-badge)](https://github.com/devopstribune/dt-cli-docs/commits/main)
[![DevOps Tribune](https://img.shields.io/badge/DevOps%20Tribune-read%20more-blue?style=for-the-badge)](https://www.devopstribune.com/?utm_source=github&utm_medium=referral&utm_campaign=dt-cli-docs)

[🚀 Install](#install) · [⌨️ Commands](#command-reference) · [🔥 Trending](#trending-on-devops-tribune) · [💬 Discussions](https://github.com/devopstribune/dt-cli-docs/discussions) · [⭐ Star](https://github.com/devopstribune/dt-cli-docs)

[![Watch: DevOps Tribune Is Live](https://img.youtube.com/vi/TkOe-j00IiY/maxresdefault.jpg)](https://youtu.be/TkOe-j00IiY)<br>▶️ **Watch:** [DevOps Tribune Is Live: 144 Kubernetes, SRE & Platform Engineering Runbooks](https://youtu.be/TkOe-j00IiY)

</div>

## Table of Contents

- [Install](#install)
- [Quick Start](#quick-start)
- [Command Reference](#command-reference)
- [Recipes](#recipes)
- [Troubleshooting](#troubleshooting)
- [Trending on DevOps Tribune](#trending-on-devops-tribune)
- [Official Docs](#official-docs)
- [Explore the Pack](#explore-the-pack)

## Install

| Method | Command |
|---|---|
| Homebrew (macOS / Linux) | `brew install devopstribune/tap/dt` |
| npm | `npm i -g @devopstribune/cli` |
| Try once, no install | `npx @devopstribune/cli` |

## Quick Start

```bash
dt news
dt sys
dt status
dt update
```

## Command Reference

| Command | What it does | Try it |
|---|---|---|
| `dt news` | Live DevOps, SRE, cloud and security headlines | `dt news` |
| `dt sys` | Local system diagnostics | `dt sys` |
| `dt cert <domain>` | TLS status and expiry warnings | `dt cert example.com` |
| `dt articles` | Latest DevOps Tribune articles | `dt articles` |
| `dt interview` | Interview preparation questions | `dt interview` |
| `dt status` | System and API health | `dt status` |
| `dt update` | Update the CLI | `dt update` |

<details>
<summary><b>🔐 Recipe: check a certificate before it pages you</b></summary>

```bash
dt cert app.example.com
kubectl get certificate -A
```

Pair with [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples) for automated renewal.

</details>

<details>
<summary><b>📰 Recipe: morning terminal briefing</b></summary>

```bash
dt status && dt news && dt articles
```

Health first, headlines second, deep dives third.

</details>

## Recipes

- [ ] Install via Homebrew or npm
- [ ] Run `dt status` and confirm API health
- [ ] Check your production domains with `dt cert`
- [ ] Bookmark `dt news` in your shell startup

## Troubleshooting

1. Update first: `dt update`.
2. Re-run and capture the full error output.
3. For `dt cert`, confirm the hostname resolves publicly on port 443.
4. Open an issue with OS, install method, version and error — redact secrets.

## Trending on DevOps Tribune

| Article | Pair it with |
|---|---|
| [Automated TLS renewal](https://www.devopstribune.com/articles/cert-manager-digicert-traefik/?utm_source=github&utm_medium=referral&utm_campaign=dt-cli-docs) | `dt cert <domain>` |
| [CrashLoopBackOff troubleshooting](https://www.devopstribune.com/articles/kubernetes-crashloopbackoff-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=dt-cli-docs) | `dt sys` diagnostics |
| [Load testing with k6](https://www.devopstribune.com/articles/kubernetes-load-testing-k6/?utm_source=github&utm_medium=referral&utm_campaign=dt-cli-docs) | `dt status` baselines |
| [Golden Signals, RED and USE](https://www.devopstribune.com/articles/golden-signals-red-use-method/?utm_source=github&utm_medium=referral&utm_campaign=dt-cli-docs) | Health dashboards |

## Official Docs

- [Homebrew](https://docs.brew.sh/) — tap installation and updates
- [npm CLI](https://docs.npmjs.com/cli/) — global packages and `npx`
- [Node.js](https://nodejs.org/en/docs) — runtime reference
- [GitHub Discussions](https://docs.github.com/en/discussions) — questions in the open

## Explore the Pack

| Repository | Use it for |
|---|---|
| [dt](https://github.com/devopstribune/dt) | The CLI itself |
| [awesome-devops-runbooks](https://github.com/devopstribune/awesome-devops-runbooks) | Production runbooks |
| [kubectl-cheat-sheets](https://github.com/devopstribune/kubectl-cheat-sheets) | Commands by symptom |
| [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples) | TLS automation |
| [runbook-templates](https://github.com/devopstribune/runbook-templates) | Incident templates |

---

⭐ **Useful in your terminal? [Star the repo](https://github.com/devopstribune/dt-cli-docs) and [star dt](https://github.com/devopstribune/dt).** 💬 Feature ideas belong in [Discussions](https://github.com/devopstribune/dt-cli-docs/discussions).
