---
name: dflow-onboarding
description: Use when taking a person from no dFlow account to a URL with the dflow CLI at https://api.dflow.sh. Signup, a private personal workspace, project, environment, dflow.json, and a platform route.
---

# Account to a URL

Run the existing `dflow` binary. Do not call the Kubernetes API and do not read a kubeconfig. This skill names the commands. `dflow help` shows the flags.

The default API is `https://api.dflow.sh`. Pass `--output json` and read `status`, `code`, `message`, and `request_id`. `--json` is the same as `--output json`, and errors are JSON then too. Text errors are `error: code: message` followed by a `request_id:` line. Do not retry a failed deploy.

Writes are staged. `app create`, `app document`, `app deploy`, `app env set`, `domain add` and most other writes print `staged, not live yet (run: dflow deploy --yes)` and change nothing that runs. `dflow deploy --yes` makes every staged change live and waits for the rollout. `--wait` on a staged write exits 1 and says so. Do not report a URL until a deploy has run.

The path, in order: create an account, create a project, create an environment, write `dflow.json` and apply it, and create a route so the app has a URL. That file is the source of truth. Create it before the first deploy, and put later changes in the same file. Creating the project selects it. Creating the environment selects it. `dflow context use` still saves a workspace, project, and environment when the person wants to set them.

Agents install this skill with `npx skills add dflow-sh/dflow --skill dflow-onboarding`. The full set is `npx skills add dflow-sh/dflow`: `dflow`, `dflow-cli`, and `dflow-mcp` sit beside this skill.

## Steps

1. Account. `dflow auth register --email EMAIL`. When the server is invite-only, `dflow beta join --email EMAIL --ship TEXT --agent TEXT` asks for access first. The reply has no code. The mail has the link `/join/?code=CODE`. Then `dflow auth register --email EMAIL --invite CODE` sets the password and signs in. `--email` is optional when the code is locked to an address. An account created from that invite cannot send invites. `dflow beta invite EMAIL` sends one invite from an account that can. The CLI prints `a password must be 12 to 128 characters`, then `Password:` and `Re-enter password:`. The password is typed at the prompt. Do not pass `--password`. Do not write the password into a tool log, a chat log, or the repository. When the server sets a terms version, the CLI says signing up means you agree to the Terms and Privacy Policy, prints the Terms and Privacy Policy links, then asks whether to continue signup or cancel. A script passes `--accept-terms`. `dflow login --google` and `dflow login --github` are a later sign-in when the server has that provider. They are not this signup step and they are not MCP tools. Signup creates one personal workspace. That workspace is private. `dflow invite create` into it returns `a personal workspace is private` and exits 6. Create another workspace with `dflow workspace create NAME` before the project, then invite into that workspace. A personal workspace can hold a project. An invite still cannot. An API token cannot create a workspace. After signup, the saved login is a user.

2. Project. `dflow project create NAME` in the workspace the person intends to use. `dflow project create NAME --environment ENVIRONMENT` creates that environment too and selects both. `--region` on that command pins the environment's cluster. Otherwise create the environment in the next step.

3. Environment. `dflow environment create NAME` in that project. That command selects the environment. Do not deploy before this step.

4. The file, then the deploy. Write `dflow.json` before the first deploy, with `dflow init` (it writes a valid file and reads the Git remote and a Dockerfile port when it can) or by hand. That file is how this application is changed. It names this application, an image or a GitHub repository, the port, the route, and the env and secret names. Do not put secret values in the file. `dflow app document --validate` checks it offline and names the wrong field. The shortest path from here is `dflow up`: it creates the application, deploys it, asks for the platform hostname and prints the URL. By hand: `dflow app create NAME`, `dflow app document NAME --file dflow.json --yes`, then `dflow deploy --yes`. The apply stages what the file declares and stores the file. `--dry-run` shows the difference first.

   The smallest valid file:

   ```json title="dflow.json"
   {
     "$schema": "https://dflow.sh/schemas/dflow.json",
     "name": "web",
     "summary": "My site",
     "applications": [
       { "name": "web", "image": "nginx:1.27", "port": 80, "route": { "public": true } }
     ],
     "services": []
   }
   ```

   A later change to the image, the repository, the port, the route, or an env name goes in `dflow.json` and is applied again the same way. A one-off image with no file is still `dflow app deploy NAME --image IMAGE`, and that command writes the stored copy. Read `status` from `--output json`. Deploy status `failed`: Stop. Show the message. Do not request a route. Do not print env values.

5. Route. `dflow domain add NAME` with no host asks for the platform hostname. It is staged too: run `dflow deploy --yes` after it. Do not invent a custom domain unless the person asked for one. `dflow domain list NAME` prints `host`. Route returns a hostname: Stop. That hostname is the URL.

`dflow context use --project PROJECT --environment ENVIRONMENT` still saves that pair. `dflow context use NAME` switches a saved login. `dflow context use --api URL` saves the default server. `--project` and `--environment` on another command apply to that command and are not saved. `dflow project link PROJECT --environment ENVIRONMENT` at a repository root writes `.dflow/link.json`; commands in that folder use it before the saved context. Suggest adding `.dflow/` to `.gitignore`.

## When a step fails

| What happened | What the agent does |
| --- | --- |
| Password shorter than 12 characters | Stop. Tell the person the password must be 12 to 128 characters. Do not send the password to the tool log. The command exits 1 and does not call the API. |
| `a personal workspace is private` | Create another workspace. Invite into that workspace. |
| More than one workspace at login | Print the ids. Do not pick one. Ask which workspace, or use the one the person named. |
| More than one project or environment and none is selected | Print the names. Do not pick. Run `dflow project use` or `dflow environment use`, or `dflow context use` when the person wants to set the scope by hand. |
| `staged, not live yet` | Run `dflow deploy --yes`. Read `status` from its JSON. |
| Deploy status `failed` | Stop. Show the message. Do not request a route. |
| Route returns a hostname | Stop. That hostname is the URL. |

The invite token is shown once by the CLI. Give it to the person. Do not store it in the repository and do not write it into a chat log.
