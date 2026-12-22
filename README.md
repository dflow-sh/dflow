# dflow

This repository is the **public install and release home** for the `dflow` CLI used with the new dFlow control plane (the private `dflow-sh/new` source tree). It is not the old `dflow.sh` / `app.dflow.sh` product.

One command installs the CLI. `dflow upgrade` replaces that binary later. You do not install Go.

## Install

```bash
curl -fsSL https://github.com/dflow-sh/dflow/releases/latest/download/install.sh | sh
```

The script checks SHA-256 and writes `~/.local/bin/dflow`. It adds that directory to `PATH` only when the shell config does not already contain it.

On Windows, in PowerShell:

```powershell
irm https://github.com/dflow-sh/dflow/releases/latest/download/install.ps1 | iex
```

## Update

```bash
dflow upgrade --check
dflow upgrade
```

`dflow upgrade --check` prints the current version and the latest version. It does not download a binary. A checksum that does not match leaves the installed CLI in place.

## Sign in

The CLI default is `https://api.dflow.sh`. Leave `--api` off for that server. The lab server for the team is `https://api.lab.dflow.sh`, selected with `--api` or `DFLOW_API`.

The latest release is `v1.4.3`. After install, run `dflow help`. Use the command names that help prints. A later source build can name the same actions with a noun and a verb.

```bash
dflow login
dflow whoami
dflow help
```

`dflow login` asks for the email, then `Password:`. `dflow login --email you@example.com` skips the email question. The password is not shown. Ctrl+C leaves the prompt. `dflow login --google` and `dflow login --github` sign in when the server has that provider. They print a URL and poll. They are not the signup path and they are not MCP tools. Signup prints that a password is 12 to 128 characters before it asks. Signup creates a personal workspace. Create another workspace before you invite people into it.

`dflow version` prints the release. A binary built from source prints `dev`, and `dflow upgrade` refuses it.

The recipe files in [`templates/`](./templates) are the official catalog copies for this CLI: 9router, Adminer, AnythingLLM, code-server, Directus, DocuSeal, Gitea, Grafana, Hasura, Langflow, Memos, Metabase, n8n, NocoDB, Redmine, Stirling PDF, Trilium, Umami, Unleash, and Uptime Kuma.

The manual is `https://dflow.sh/docs`. The lab manual is `https://lab.dflow.sh/docs`.

## Agent skills

```bash
npx skills add dflow-sh/dflow
```

Install one skill:

```bash
npx skills add dflow-sh/dflow --skill dflow
npx skills add dflow-sh/dflow --skill dflow-onboarding
npx skills add dflow-sh/dflow --skill dflow-cli
npx skills add dflow-sh/dflow --skill dflow-mcp
```

| Skill | Use when |
| --- | --- |
| `dflow` | Learn what this CLI can do, and which skill to open |
| `dflow-onboarding` | Create an account, a project, an environment, deploy, and a route |
| `dflow-cli` | Run `dflow`, read JSON, and confirm a delete |
| `dflow-mcp` | Call dFlow through MCP |

The MCP server is `https://api.dflow.sh/mcp`. These skills tell the agent how to use the CLI and that server. They do not connect the server by themselves. Signup stays on the CLI. The host sends a bearer token on each request.

## License

This repository's install script, README, and public templates are under the MIT License. See [LICENSE](./LICENSE).

The previous public application tree (unrelated to this install page) stays on the branch [`legacy`](https://github.com/dflow-sh/dflow/tree/legacy). Platform source is not published here.
