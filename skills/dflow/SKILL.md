---
name: dflow
description: Use when a person asks what this dFlow CLI can do, which skill to follow, where the docs are, or why this control plane exists. The API is https://api.dflow.sh. The website is https://dflow.sh. The motto is that dFlow runs the machines and bills deploys by use.
---

# dFlow

This is the dFlow command line and its MCP server. The API is `https://api.dflow.sh`. The lab API for the team is `https://api.lab.dflow.sh`. The product word is workspace. A project contains environments. An application runs in one environment. A route gives that application a hostname.

The motto for this control plane: nothing to bring. dFlow runs the machines and bills the deploys you use. Attach a cluster only if you already have one. Billing is not built. The full story, including the running cloud and the public install repository, is `docs/PRODUCT.md`.

Do not call the Kubernetes API. Do not read a kubeconfig. `dflow-server` installs a cluster. A developer does not use it to deploy an application.

Install the CLI:

```bash
curl -fsSL https://dflow.sh/install.sh | sh
```

On the lab, the same script is `https://lab.dflow.sh/install.sh`.

Install the agent skills from the same repository:

```bash
npx skills add dflow-sh/dflow
```

| Skill | When to use it |
| --- | --- |
| `dflow-onboarding` | The person has no account. Signup through a hostname. |
| `dflow-cli` | Run a command, read JSON, or delete something. |
| `dflow-mcp` | The host speaks MCP. |
| `dflow-cli` workspace stream | `app list --watch` and `app get --watch` follow `GET /v1/workspaces/{id}/events` when available, else `/watch`. |

## What a developer can do

- Account. When the server is invite-only, `dflow beta join` asks for access and the reply has no code. Register and sign in with a password typed at the prompt. `dflow beta invite EMAIL` sends one invite from an account that can. `dflow login --google` and `dflow login --github` sign in when the server has that provider. Those two are not MCP tools.
- Workspace. The personal workspace is private. Create another workspace before inviting someone. `dflow member list`, `dflow member role`, and `dflow member remove` manage people on a workspace that is not personal. Remove requires `--confirm EMAIL`.
- Project and environment. `dflow project create` and `dflow environment create` select what they create. `dflow project create NAME --environment ENVIRONMENT` creates both and selects both. No environment is invented. `dflow context use` still saves a workspace, project, and environment when you set them yourself. `--region` on `dflow environment create`, or on `dflow project create --environment`, picks the cluster. The application and its database stay on that cluster.
- Application. Write `dflow.json` first, and keep working through that file. It is the source of truth. `dflow init` writes it and `dflow up` takes it to a URL. Apply it by hand with `dflow app document NAME --file dflow.json --yes`. Writes are staged: nothing runs until `dflow deploy --yes`. The file names the image or the GitHub repository, the port, the route, and the env and secret names. A later change goes in `dflow.json` and is applied again. A one-off `dflow app deploy` or `dflow app build` still updates the stored copy. When the dashboard changes that copy, write the difference back into the repository file. Do not print env values, and do not say whether a name is a secret.
- Data. PostgreSQL, MySQL, MongoDB, and Redis. Redis is `dflow database create --engine redis` with provider id `redis`. MySQL is `dflow database create --engine mysql`. MongoDB is `dflow database create --engine mongodb`. Link variables are `DFLOW_DATABASE_*` for SQL and MongoDB, and `DFLOW_REDIS_*` for Redis. Disks, jobs, templates, and `dflow group create` when several applications share one `dflow.json`.
Jobs are created from the service Jobs tab, or with `dflow job create` and `dflow job schedule`. `dflow job get NAME --app` reads one job. `dflow job logs NAME --app` reads the latest run.
- Access. Workspace tokens and operations.

## Docs

Use these skills and `dflow help` for this CLI. The manual is `https://dflow.sh/docs`. The lab manual is `https://lab.dflow.sh/docs`. `https://docs.dflow.sh` is the older cloud. Do not use it for these commands. The browser client is `/dashboard` on `https://dflow.sh`. The public install repository is `dflow-sh/dflow`.
