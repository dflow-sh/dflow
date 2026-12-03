---
name: dflow-mcp
description: Use when an agent calls dFlow through MCP. The hosted server is https://api.dflow.sh/mcp. A bearer token, no password, and a confirmation before a delete.
---

# dFlow MCP

Prefer MCP when the host already speaks MCP. Otherwise follow `dflow-cli` and pass `--output json`. A password is not an MCP argument.

The hosted server is `https://api.dflow.sh/mcp`. Each request sends `Authorization: Bearer` with a token from `dflow tokens:create` or from the saved login. MCP does not start Google or GitHub sign-in. Those logins stay on the CLI. There is no long-lived server session. A missing bearer token returns `unauthenticated` and does not call the API.

Signup is not an MCP tool. A new person follows `dflow-onboarding` on the CLI. The token secret is shown once. Do not write it into a chat log or a repository.

A local `dflow-mcp` process can speak stdio with `DFLOW_API=https://api.dflow.sh` and `DFLOW_TOKEN`. Give a person the hosted URL. The npm package is not published yet.

## What the tools cover

Call `tools/list` for the names. Do not invent a tool.

Prefer `apps_document_apply` with a `dflow.json` object. That document is the source of truth. Create it before a series of deploy and env calls. An empty `document` is `validation` and does not call the API. Do not put secret values in the arguments. `groups_create` combines applications onto one shared file and does not deploy.

The tools cover workspaces, projects, environments, applications, image deploys with optional CPU and memory, GitHub builds, a local directory build, restart without a new release, logs, metrics (`apps_metrics`, `db_metrics`, defaulting `include_series` to `false`), events, env, secrets, routes, PostgreSQL, MySQL, MongoDB, and Redis, disks, tasks, groups, templates, recipe checks, tokens, members, and operations. `db_mysql_create` and `db_mongodb_create` create MySQL and MongoDB and take `database`. `db_redis_create` creates Redis. The Redis provider id is `redis`. `workspace_operations_list` pages the workspace Activity feed (`page_token`, `page_size`, optional `chip` and `hide_succeeded_repairs`).

These are not tools: a password, signup, logout, Google or GitHub sign-in, an invite, `environments_delete`, `dflow clusters:register`, and every `dflow-server` command. There is no Kubernetes, shell, or exec tool.

## How a call behaves

A read times out at 30 seconds. A deploy or other change returns when the API accepts it. It does not wait until the operation succeeds. Call `operations_wait` with the operation id. It returns the phases, the last log lines, and the final URL or failure class. `operations_logs` without `follow` re-reads a finished build from Better Stack when the API has query credentials (else Postgres chunks). `follow: true` streams live chunks. `operations_inspect` still reads one operation. Stop when that status is `failed`.

`apps_env_set` replaces the whole variable map. `apps_env_unset` removes one key. A missing key is ignored. Link variables are `DFLOW_DATABASE_*` for SQL and MongoDB, and `DFLOW_REDIS_*` for Redis. `db_credentials` reveals a connection once. Storage on a database create defaults to `20Gi` and accepts `1Gi` through `100Gi`. PostgreSQL versions are `16`, `17`, or `18` (default `18`). MySQL versions are `8.0` or `8.4` (default `8.0`). MongoDB versions are `6`, `7`, or `8` (default `8`). Redis has no version argument. MongoDB is one instance, still a replica set. `db_backups_list`, `db_backups_create`, and `db_restore` work for PostgreSQL, MySQL, and Redis when the object store driver is `s3`. The schedule default is 02:00 UTC, five-field cron `0 2 * * *`, kept 7 days. Point-in-time restore is on for those three. `db_restore` creates a new service and leaves the source as it is. MongoDB backups are not available. Those tools return that backups are not available. When backups are not configured, the backup tools return `precondition`. Deleting a database does not delete the bucket copy. `github_repos_list` and `github_branches_list` list repositories through workspace GitHub App installs. They never return a token. Install from Settings → Connections.

The personal workspace is private. An API token cannot create a workspace.

## Reporting an issue

`issues_create` sends a report for the signed-in person. `message` is required. Optional fields are `title`, `kind` (`unexpected`, `bug`, `docs`, or `other`), `tags` (only `deploy`, `route`, `database`, `billing`, `docs`, and `agent`), `tool`, `request_id`, `application_id`, and `operation_id`. An empty message or any other tag returns `validation` and does not call the API. Do not pass screenshot bytes. The dashboard and `dflow issues:create --screenshot` attach images. The API stores the report, tags the ClickUp task `dFlow Cloud` and `customer report` when ClickUp is configured, and posts a short note in that list's channel.

`issues_list` and `issues_inspect` return `status` from the database only: `open`, `triaged`, `in_progress`, `waiting`, `resolved`, or `closed`. They do not call ClickUp. The customer does not set that status. Status is not live until someone refreshes it.

`issues_refresh_status` takes `issue_id` (`iss_…`), pulls the ClickUp task status, maps it, and stores it. At most once per minute per issue. A report with no ClickUp task returns `precondition` and does not call ClickUp. A missing or empty `issue_id` returns `validation` and does not call the API. There is no webhook tool; do not invent one. Prefer this tool when the host speaks MCP: the hosted server is `https://api.dflow.sh/mcp`. The matching CLI command is `dflow issues:refresh-status ID`, in the public CLI from `v1.4.0`. The dashboard match is Check status on Settings → Issues.

## Confirmation

A delete or revoke returns `validation` and does not call the API when the confirmation is missing or empty. Ask the person, then pass the value they named.

| Tool | Argument | Must equal |
| --- | --- | --- |
| `apps_delete` | `confirm_name` | application name |
| `db_delete` | `confirm_name` | service name |
| `db_restore` | `confirm_name` | source service name |
| `volumes_delete` | `confirm_name` | volume name |
| `tokens_revoke` | `confirmation` | display prefix |
| `apps_route_delete` | `confirm_host` | that host |
| `members_remove` | `confirm_email` | that member's email |
