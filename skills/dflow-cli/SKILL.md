---
name: dflow-cli
description: Use when an agent runs dflow, deploys or lists an application, creates a token, or calls the dFlow API at https://api.dflow.sh. Covers --output json, the context to select, exit codes, confirm flags, and the one-time token secret. The account-to-URL path is dflow-onboarding. Lab is https://api.lab.dflow.sh.
---

# dflow for agents

Run `dflow` from the installed CLI. In this source repository, before it is installed, that binary is `./bin/dflow` from the repository root. Do not call the Kubernetes API and do not read a kubeconfig.

A new person with no account follows `dflow-onboarding`. `dflow beta join` asks for an invite when sign-up requires one and does not take a password. `dflow beta invite EMAIL` sends one of that account's invites. The reply has no code. `dflow auth register --invite CODE` sets the password. `--email` is optional when the code is locked to an address. Signup creates one personal workspace. That workspace is private. `dflow invite create` into it returns `a personal workspace is private`. Do not start signup from a workspace API token. An API token cannot create a workspace. After signup, the saved login is a user.

When the host speaks MCP, follow `dflow-mcp`. Prefer MCP tools when the host is MCP; otherwise use this CLI with `--output json`. A password is not an MCP argument.

`dflow help` shows the flags and the command names of the installed binary. Do not invent a flag. Use the names that help prints.

## Every call

```text
dflow --context NAME --output json NOUN VERB
```

`--output json` is the form an agent parses. It prints the API body. Do not parse the text table or the aligned labels.

Pass `--context` on every command that uses a saved login. The saved project and environment come from the last `project create`, `environment create`, `project use`, `environment use`, or `context use`. `--project` and `--environment` override that pair for one command and are not saved. On `project create`, `--environment NAME` creates that environment and selects it, and `--project` is not accepted. When the caller is an API token, that token is required for projects, environments, applications, databases, routes, and logs. A signed-in user uses the saved login from `dflow-onboarding` instead. A platform owner token can run `workspace list` and `token create`. On the other commands it exits 2 with `forbidden`.

## Output

Success is one JSON document on stdout. Failure with `--output json` is also one JSON document on stdout:

```json
{"error":{"code":"forbidden","message":"forbidden","request_id":"req_123"}}
```

The exit code is still set. Read `code`, `message`, and `request_id`. Do not look for the error on stderr when `--output json` is set.

| Exit | What to do |
| --- | --- |
| 0 | Use the document. |
| 1 | The command is wrong. Fix the flag or the missing context. |
| 2 | The token is missing, rejected, or not allowed. |
| 3 | This token cannot see that name or id. |
| 4 | That name already exists. |
| 5 | The operation failed or was cancelled. Read `message`. |
| 6 | A precondition failed. |
| 7 | The wait ended. Call `operation get ID`. |
| 10 | The API could not be reached. |
| 11 | The API answered with a server error or an unknown error code. Report it with the `request_id`. |

## Writes stage; dflow deploy applies

Most writes (`app create`, `app deploy`, `app build`, `app document`, `app env set`, `app secret set`, `domain add`, `database create`, `variable set`, deletes) are staged in the environment draft. They print `staged, not live yet (run: dflow deploy --yes)`, or `{"status":"staged"}` in JSON, and nothing that runs has changed. `dflow deploy --yes` applies every staged change and waits; `change list` shows them; `change discard --yes` drops them. With nothing staged, `deploy` prints `Nothing to deploy.` and exits 0. `--wait` on a staged write exits 1 with that message instead of returning as if it had waited. `--trust-skip` applies one write at once where the command offers it.

## Waiting and deletes

`--wait` defaults to true and blocks. Pass `--wait=false`, then `operation get ID`, when the agent should return before the work finishes.

Destructive commands take `--confirm VALUE` or `--yes`/`-y`. Without either, a terminal asks the person to type the value, and a script exits 1.

| Command | Value for `--confirm` |
| --- | --- |
| `app delete NAME` | application name |
| `database delete NAME` | service name |
| `environment delete NAME` | environment name |
| `domain remove APP HOST` | hostname |
| `domain remove HOST` | hostname |
| `member remove ID` | member email |
| `token revoke ID` | display prefix |

`--confirm-name` and `--confirm-email` still work.

Write `dflow.json` before the first deploy, and put later changes in that same file. It is the source of truth. `dflow init` writes a valid one, and `dflow up` takes it to a URL. `app document --validate` checks it offline and names the field that is wrong; `app document NAME --dry-run` prints the difference from the stored copy and exits 0. Apply it with `app document NAME --file dflow.json --yes`, then `dflow deploy --yes`.

`dflow project link PROJECT --environment ENVIRONMENT` writes `.dflow/link.json` (ids, no token). Every command in that folder or below uses it before the saved context; `--project` and `--environment` still win, and `dflow status` names the link. Add `.dflow/` to `.gitignore` unless the whole team uses the same project. A later `app deploy`, `app build`, or dashboard edit updates the stored copy. When those differ from the repository file, show the difference and update the file. Do not print env values, and do not say whether a name is a secret.

`group create NAME APP [APP...]` combines the stored files into one shared `dflow.json` and does not deploy. `group list` prints those groups. Pass `--output json` to read the file.

## Secrets

`token create` returns the secret once, in the JSON field `token`. Store it outside the repository. Do not write it into a file in git, a pull request, or a chat log. A later command cannot show it again.

A password is typed at the `Password:` prompt. It is not a flag and it is not an MCP argument. Do not write it into a chat log. When the server sets a terms version, `dflow auth register` says signing up means you agree to the Terms and Privacy Policy, prints the Terms and Privacy Policy links, then asks whether to continue signup or cancel. A script passes `--accept-terms`.

`dflow login --google` and `dflow login --github` print a URL and poll. They do not print the token. They are not the signup path. `dflow app deploy` accepts `--cpu-millicores` and `--memory-mi`. `dflow app build APP --path DIR` uploads that directory, at most 100MB after skipping `.git`, `node_modules`, and `.env`. Do not pass `--repo` and `--path` together. `dflow app restart APP` replaces pods and does not create a release. `dflow app metrics APP` and `dflow database metrics SVC` read CPU, memory, and network usage metrics plus metered totals (`--range`, `--from`/`--to`, `--step`, `--metrics`, `--instance`, `--group-by`, `--summary-only`, `--output json`); exit 6 means metrics query credentials are not configured on the API. `dflow app usage` reads CPU and memory for the current environment, or history for one application, and returns `supported` and a reason instead of that exit. `dflow app request-logs` and `dflow app traffic` read requests for the current environment. A request id is shown only when the line has one. There is no live follow. `dflow member list`, `dflow member role`, and `dflow member remove --confirm-email` manage people. A personal workspace refuses a role change and a remove.

## Databases

`dflow database create --engine postgres`, `dflow database create --engine mysql`, `dflow database create --engine mongodb`, and `dflow database create --engine redis` create PostgreSQL, MySQL, MongoDB, and Redis. The Redis provider id is `redis`. PostgreSQL, MySQL, and MongoDB require `--database`. Link variables are `DFLOW_DATABASE_*` for SQL and MongoDB, and `DFLOW_REDIS_*` for Redis.

`--storage` defaults to `20Gi`. Accepted sizes are `1Gi` through `100Gi`. PostgreSQL `--version` is `16`, `17`, or `18` (default `18`). MySQL `--version` is `8.0` or `8.4` (default `8.0`). MongoDB `--version` is `6`, `7`, or `8` (default `8`). Redis has no version flag.

MongoDB is one instance, still a replica set.

Backups and restore work for PostgreSQL, MySQL, and Redis when the object store driver is `s3`. The schedule default is 02:00 UTC, five-field cron `0 2 * * *`, kept 7 days. Point-in-time restore is on for those three. MongoDB backups are not available. The backup commands return that backups are not available. `database delete` and `database restore` need `--confirm-name`. Deleting a database does not delete the bucket copy.

`project create` and `environment create` accept `--idempotency-key`. Repeat the same key and the same body to get the original result.

## Jobs

`dflow job get NAME --app` reads one job. `dflow job logs NAME --app` reads the latest run. `--run OPERATION` reads that run. `--follow` follows that run. Create, schedule, and delete still stage.

## Reported issues

`dflow issue create --message TEXT` stores a report. Optional `--kind`, `--title`, `--tag` (repeatable, fixed set only), `--screenshot` (paths), and `issue refresh` are in the public CLI from `v1.4.0`. Do not invent those flags on an older install.

Status starts as `open`. When the API has ClickUp configured, create also opens a task; a ClickUp failure still returns the stored id.

`dflow issue list` and `dflow issue get ID` read Postgres only. They do not call ClickUp. Status is whatever was last stored.

`dflow issue refresh ID` asks the API to pull ClickUp for that report and store the mapped status. At most once per minute per report. A report with no ClickUp task exits with precondition. Prefer `--output json`. The MCP match is `issue_refresh` on the hosted server at `https://api.dflow.sh/mcp`. The dashboard match is Check status on Settings → Issues.
