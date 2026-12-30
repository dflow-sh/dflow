---
name: dflow-mcp
description: Use when an agent calls dFlow through MCP. The hosted server is https://api.dflow.sh/mcp. A bearer token, no password, and a confirmation before a delete.
---

# dFlow MCP

Prefer MCP when the host already speaks MCP. Otherwise follow `dflow-cli` and pass `--output json`. A password is not an MCP argument. Signup stays on the CLI or the website. Signing up means the person agrees to the Terms and Privacy Policy. MCP does not collect that acceptance.

The hosted server is `https://api.dflow.sh/mcp`. Each request sends `Authorization: Bearer` with a token from `dflow token create` or from the saved login. MCP does not start Google or GitHub sign-in. Those logins stay on the CLI. There is no long-lived server session. A missing bearer token returns `unauthenticated` and does not call the API.

`beta_join` asks for an invite when sign-up requires one. It takes `email`, and optional `ship` and `agent`. It does not take a password and the reply has no code. `beta_invite` takes `email` and emails one invite for the signed-in account. `auth_invite` takes `code` and does not set a password. Setting the password stays on `dflow auth register --invite CODE`. A new person can also follow `dflow-onboarding` on the CLI. The token secret is shown once. Do not write it into a chat log or a repository.

A local `dflow-mcp` process can speak stdio with `DFLOW_API=https://api.dflow.sh` and `DFLOW_TOKEN`. Give a person the hosted URL. The npm package is not published yet.

## What the tools cover

Call `tools/list` for the names. Do not invent a tool.

Prefer `app_document_apply` with a `dflow.json` object. That document is the source of truth. Create it before a series of deploy and env calls, and put later changes in that same file. An empty `document` is `validation` and does not call the API. A password is never an argument. Other secret values (`app_secret_set` `value`, `app_source_token_set` `token`, `connection_create` `fields`) pass through the model transcript: prefer asking the person to run `dflow app secret set` or to connect with `connection_connect` (OAuth). `group_create` combines applications onto one shared file and does not deploy.

The tools cover workspaces, projects, environments, applications, image deploys with optional CPU and memory, GitHub builds, a local directory build (stdio server only), restart without a new release, logs (`app_logs`, `database_logs`), request logs (`app_request_logs`) and traffic (`app_traffic`, read-only, no live follow), metrics (`app_metrics`, `database_metrics`, defaulting `include_series` to `false`), usage (`app_usage` reads an environment or one application's history and is read-only), events, env, secrets, routes, PostgreSQL, MySQL, MongoDB, and Redis, disks, tasks, groups, templates, recipe checks, tokens, members, invites, and operations. `database_create` takes `engine` (`postgres`, `mysql`, `mongodb`, or `redis`) and `database` for the first three. `operation_list` pages the workspace Activity feed (`page_token`, `page_size`, optional `chip` and `hide_succeeded_repairs`). Every list tool takes `page_token` from the last reply's `next_page_token`.

These are not tools: a password, logout, Google or GitHub sign-in, `dflow cluster register`, and every `dflow-server` command. There is no Kubernetes, shell, or exec tool.

## Stage, then deploy

Write tools stage into the environment's draft; nothing runs until `change_deploy`. Read the draft with `change_list(environment_id)` (`change_diff` shows it per entry). Then call `change_deploy(environment_id, confirmation: "yes")`: it reads the current `revision` when you omit it, and returns `precondition` with reason `nothing_staged` when the draft is empty. Wait on every id in its `operations[]` with `operation_wait` (pass them all as `operation_ids`). Replies carry `next_actions`; each names the `tool` and `tool_args` to call.

`whoami` returns `stage_only`. When it is true (a token or MCP connection with Read and Stage consent), `project_create`, `environment_create`, and `change_deploy` return `forbidden` with reason `stage_only_token`. Do not retry: ask the person to click Deploy in the dashboard, or to reconnect with Deploy.

`app_document_apply` does not stage: the file replaces the stored document at once.

## Account to a URL over MCP

1. `whoami`. Every `workspace_id` argument defaults to its workspace.
2. `project_create`, then `environment_create`.
3. `app_launch` with `public: true`. Or `app_create`, `app_document_apply`, and `domain_add`.
4. `change_list`, then `change_deploy` with `confirmation: "yes"`.
5. `operation_wait` with `operation_ids`. On `ended: false`, call it again.
6. `domain_list` for the URL. Pass `workspace_id` to list every hostname in the workspace, including leftovers of a deleted application. `domain_remove` needs `confirm_host` equal to `host`.

## How a call behaves

A read times out at 30 seconds. A write returns when the API accepts it, not when the operation succeeds. `operation_wait` waits 50 seconds by default (at most 600), sends progress notifications when the client asks, and returns the phases, the last log lines, and the final URL or failure class; on `ended: false` call it again with the same id. `operation_logs` re-reads a build's stored lines; there is no live follow. `operation_get` still reads one operation. Stop when that status is `failed`. Retrying the same call with the same arguments within 10 minutes reuses its Idempotency-Key, so a retry after a timeout does not run twice.

`app_env_set` replaces the whole variable map. `app_env_unset` removes `key` or every name in `keys`. A missing key is ignored. Link variables are `DFLOW_DATABASE_*` for SQL and MongoDB, and `DFLOW_REDIS_*` for Redis. `database_credentials` reveals nothing by default: it names the `DFLOW_DATABASE_*` variables that `database_link` sets. `reveal: true` with `confirmation: "yes"` shows the password once, and then it stays in the transcript; prefer `database_link`. Storage on a database create defaults to `20Gi` and accepts `1Gi` through `100Gi`. PostgreSQL versions are `16`, `17`, or `18` (default `18`). MySQL versions are `8.0` or `8.4` (default `8.0`). MongoDB versions are `6`, `7`, or `8` (default `8`). Redis has no version argument. MongoDB is one instance, still a replica set. `database_backup_list`, `database_backup_create`, and `database_restore` work for PostgreSQL, MySQL, and Redis when the object store driver is `s3`. The schedule default is 02:00 UTC, five-field cron `0 2 * * *`, kept 7 days. Point-in-time restore is on for those three. `database_restore` creates a new service and leaves the source as it is. MongoDB backups are not available. Those tools return that backups are not available. When backups are not configured, the backup tools return `precondition`. Deleting a database does not delete the bucket copy. `github_repo_list` and `github_branch_list` list repositories through workspace GitHub App installs. They never return a token. Install from Settings → Connections.

The personal workspace is private. An API token cannot create a workspace.

## Reporting an issue

`issue_create` sends a report for the signed-in person. `message` is required. Optional fields are `title`, `kind` (`unexpected`, `bug`, `docs`, or `other`), `tags` (only `deploy`, `route`, `database`, `billing`, `docs`, and `agent`), `tool`, `request_id`, `application_id`, and `operation_id`. An empty message or any other tag returns `validation` and does not call the API. Do not pass screenshot bytes. The dashboard and `dflow issue create --screenshot` attach images. The API stores the report, tags the ClickUp task `dFlow Cloud` and `customer report` when ClickUp is configured, and posts a short note in that list's channel.

`issue_list` and `issue_get` return `status` from the database only: `open`, `triaged`, `in_progress`, `waiting`, `resolved`, or `closed`. They do not call ClickUp. The customer does not set that status. Status is not live until someone refreshes it.

`issue_refresh` takes `issue_id` (`iss_…`), pulls the ClickUp task status, maps it, and stores it. At most once per minute per issue. A report with no ClickUp task returns `precondition` and does not call ClickUp. A missing or empty `issue_id` returns `validation` and does not call the API. There is no webhook tool; do not invent one. Prefer this tool when the host speaks MCP: the hosted server is `https://api.dflow.sh/mcp`. The matching CLI command is `dflow issue refresh ID`, in the public CLI from `v1.4.0`. The dashboard match is Check status on Settings → Issues.

## Confirmation

A delete or revoke returns `validation` and does not call the API when the confirmation is missing or empty. Ask the person, then pass the value they named.

| Tool | Argument | Must equal |
| --- | --- | --- |
| `app_delete` | `confirm_name` | application name |
| `database_delete` | `confirm_name` | service name |
| `database_restore` | `confirm_name` | source service name |
| `volume_delete` | `confirm_name` | volume name |
| `token_revoke` | `confirmation` | display prefix |
| `domain_remove` | `confirm_host` | that host |
| `member_remove` | `confirm_email` | that member's email |
| `project_delete` | `confirm_name` | project name |
| `environment_delete` | `confirmation` | `yes` |
| `change_deploy` | `confirmation` | `yes` |
| `change_discard` | `confirmation` | `yes` |
| `connection_delete` | `confirmation` | `yes` |
| `connection_detach` | `confirm_name` | connection name |
| `app_source_token_unset` | `confirmation` | `yes` |
| `job_delete` | `confirm_name` | job name |
| `oauth_grant_delete` | `confirm_name` | that `grant_id` |
| `database_credentials` with `reveal: true` | `confirmation` | `yes` |

`job_get` and `job_run_logs` are read-only. `job_logs` reads the latest run.
