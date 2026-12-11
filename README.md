# Secure development with Hermes Agent

This repo helps you work safely with [Hermes Agent](https://github.com/NousResearch/hermes-agent). It contains:

- best practices,
- a baseline `config.yaml`,
- guidelines for real or critical secrets,
- extra rules for read-only data and external actions,
- an explanation of what each part does.

The goal is to let Hermes work on code on its own, safely. Long tasks, subagents, one-shot `hermes chat -q` runs and `--yolo` sessions all run with nobody reviewing each action. Its approval system can be bypassed by YOLO, and it does not know which data on your computer is sensitive. These settings set hard limits that still apply in all these cases.

The core idea: **run every command in a Docker container that sees only the working directory.** Everything else (your home folder, other projects, credentials) does not exist for the agent.

> Community guide, not affiliated with Nous Research.
> Written from the [Hermes Agent documentation](https://hermesagent.com/docs) (v1.0.0, December 2026).

## Contents

| File | Description |
| --- | --- |
| [`config/baseline.yaml`](config/baseline.yaml) | Base config that runs commands in a Docker container seeing only the working directory. |
| [`config/read-only-data.yaml`](config/read-only-data.yaml) | Additional config that mounts a data folder read-only. |
| [`config/external-actions.example.yaml`](config/external-actions.example.yaml) | Example of additional config that limits which external actions (push, merge, release, deploy) the agent can do. |

## Why it matters

Hermes reads files, runs shell commands, browses the web and remembers what it learns. With the default `local` backend, it has the same permissions as your user account ([docs](https://hermesagent.com/docs/user-guide/configuration)). These are the main risks:

| Risk | Example | Main protection |
| --- | --- | --- |
| **Secrets exposure** | The agent reads a `.env` file, an SSH key or a token. The secret then appears in a log, a commit or a prompt. | The [baseline](#baseline-configuration): the container cannot see your home folder, and no host variable enters it. Real secrets stay [outside the project](#if-the-project-uses-real-or-critical-secrets). |
| **Access to private data** | The agent reads personal files, other projects, customer data or database dumps that the task does not need. | Only the working directory is mounted. Other folders are added per project, read-only if possible. |
| **Data leaking between projects** | The agent saves a customer name from project A to its memory. The memory goes into every prompt, also in project B. | Memory saves need approval. |
| **Data loss** | `rm -rf`, `git reset --hard`, `git push --force`, a dropped table, files overwritten by a bad edit. | Writes are limited to the project. Commit before each session: Hermes checkpoints do not work in a container. `deny` rules for commands that destroy uncommitted work. |
| **Unintended actions** | The agent pushes code, deploys or merges PRs. | You decide which credentials enter the container and which commands are denied. See [External actions](#to-decide-actions-on-external-systems). |
| **Prompt injection** | A malicious README, dependency, issue or web page tells the agent to read data and send it somewhere, or to delete files. | All of the above. Real secrets stay outside the project, where injected instructions cannot reach them. |

These protections matter most when nobody watches: long autonomous tasks, `hermes chat -q` scripts, `--yolo`.

## Best practices

### Isolation

1. **Run commands in Docker, never on the host.** Set `terminal.backend: docker`. Terminal commands, the file tools and `execute_code` then all run inside the container ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-backend)).
2. **Mount only the working directory.** `docker_mount_cwd_to_workspace: true` mounts the directory you start Hermes from at `/workspace`, and nothing else. Hermes refuses to mount your home folder or a Hermes home ([docs](https://hermesagent.com/docs/user-guide/configuration#optional-mount-the-launch-directory-into-workspace)). Start Hermes from the project folder, not from `~`.
3. **Do not create ways around the container.** Never mount the Docker socket or your home folder with `docker_volumes`. Keep `docker_extra_args` empty: its flags are added last and can undo the hardening ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-backend)).

### Secrets

1. **Use fake or temporary credentials so the agent can run code and tests.** They should be short-lived and limited to what the tests need. Keep real or critical secrets [out of the project folder](#if-the-project-uses-real-or-critical-secrets).
2. **Forward no host variables by default.** Add a token to `docker_forward_env` only when a task needs it. Anything forwarded can be read by any code in the container ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-credential-forwarding)).
3. **Commit `.env.example` or `.env.template` files.** Then the agent knows which variables exist.

### Actions

1. **Commit before each session.** With a container backend, Hermes takes no checkpoints and `/rollback` cannot restore files ([docs](https://hermesagent.com/docs/user-guide/checkpoints-and-rollback#container-backends)). Git is your undo.
2. **Decide which external actions the agent may do** (push, PRs, releases, deploys), and which credentials it gets for them.

### Trust

1. **Install only MCP servers, plugins and skills that you trust.** MCP servers run on the host, outside the container, with your user's file access. Hermes filters their environment variables, not their file access ([docs](https://hermesagent.com/docs/user-guide/security#mcp-credential-handling)).

## Baseline configuration

Use this configuration for projects that hold **no real or critical secrets**, only fake or temporary credentials. The agent can read the project's `.env` files with shell commands and run the code and tests. Everything outside the project stays invisible.

Merge [`config/baseline.yaml`](config/baseline.yaml) into `~/.hermes/config.yaml` with `hermes config edit`. It then applies to every session of your default profile. Profiles you create later with `--clone` copy it.

The files in this repo are not complete configs. If a section such as `terminal:` already exists in your file, add the keys to it. A second `terminal:` key silently replaces the first one ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-volume-mounts)).

```yaml
# Baseline for every project.
# Merge these keys into ~/.hermes/config.yaml (`hermes config edit`).
# If a section already exists in your file, merge the keys into it:
# a second `terminal:` or `approvals:` key silently replaces the first one.

terminal:
  # Run terminal, file and execute_code tools inside a hardened Docker container
  # instead of on your machine.
  backend: docker
  # Mount only the directory you start Hermes from, at /workspace.
  # Hermes refuses to mount your home folder or a Hermes home.
  docker_mount_cwd_to_workspace: true
  # No other host folders. Add data folders read-only (see README).
  docker_volumes: []
  # No host environment variables inside the container.
  docker_forward_env: []
  env_passthrough: []
  # Extra `docker run` flags can undo the container hardening. Keep this empty.
  docker_extra_args: []
  # The container can reach the network (package installs, tests).
  # Set to false (--network=none) to stop code in the container from sending data out.
  docker_network: true

approvals:
  # Inside the Docker container, Hermes skips dangerous-command prompts.
  # Only the hardline blocklist and the `deny` list below still apply.
  # `manual` matters if a profile ever runs commands on a host (local or ssh backend).
  mode: manual
  timeout: 300              # An unanswered prompt is denied.
  single_query_mode: deny   # `hermes chat -q`: nobody is there to approve, so block.
  # Blocked even under --yolo. These commands destroy uncommitted work or
  # rewrite shared history. Run them yourself when you need them.
  deny:
    - 'git push --force*'
    - 'git push -f*'
    - 'git push * --force*'
    - 'git push * -f*'
    - 'git reset --hard*'
    - 'git clean -*f*'
    - 'git checkout -- *'
    - 'git branch -D *'

security:
  redact_secrets: true      # Default. Stated here so nobody turns it off by accident.
  allow_private_urls: false # Default. Web tools cannot reach your LAN or localhost.

memory:
  # Memory is shared by every project that uses this profile, and it goes into
  # every future prompt. Review each save so that data from one project does not
  # follow you into the others.
  write_approval: true
```

## What each part does

### Where things run

With the Docker backend, a Hermes session has two sides:

| Side | What runs there | What it can reach |
| --- | --- | --- |
| **Container** | `terminal`, the file tools (`read_file`, `write_file`, `patch`, `search_files`), `execute_code`, background processes | Only what is mounted: the project at `/workspace`, the container's own `/root`, read-only skill files. No host variables. |
| **Host** | The Hermes process: LLM calls, memory, sessions, skills store, web and search tools, MCP servers | Your user's files and network. Hermes's own guards apply (SSRF block on private addresses, secret redaction, filtered MCP environment). |

So the container is the boundary for everything the agent *does* with files and commands. The host side is limited by which tools you enable and which MCP servers you install.

### `terminal`

- **`backend: docker`**: every command runs in a container with all Linux capabilities dropped (a minimal set added back), `no-new-privileges`, a process limit and size-limited `/tmp` ([docs](https://hermesagent.com/docs/user-guide/security#container-isolation)).
- **`docker_mount_cwd_to_workspace: true`**: the directory you start Hermes from is mounted, writable, at `/workspace`. Hermes refuses your home folder, a Hermes home, or a folder that contains one. Then nothing is mounted and the container keeps its own `/workspace` ([docs](https://hermesagent.com/docs/user-guide/configuration#optional-mount-the-launch-directory-into-workspace)).
- **`docker_volumes: []`**: no other host folder. Add data folders read-only (see [Read-only data](#read-only-data)).
- **`docker_forward_env: []`, `env_passthrough: []`**: no host environment variable enters the container ([docs](https://hermesagent.com/docs/user-guide/security#environment-variable-passthrough)). Your LLM key stays on the host side.
- **`docker_network: true`**: the container can reach the network, so it can install packages. Set it to `false` (`--network=none`) to stop code in the container from sending data anywhere. Package installs then fail too.

> [!IMPORTANT]
> **Inside the container, Hermes skips the dangerous-command prompts.** The container is the security boundary, so `rm -rf` or `git reset --hard` run without asking ([docs](https://hermesagent.com/docs/user-guide/security#what-triggers-approval)). Only two checks still apply: the built-in hardline blocklist, and your `approvals.deny` list. This is why the baseline denies the git commands that destroy uncommitted work.

### `approvals`

- **`deny`**: glob patterns matched against the command text. A match blocks the command, even under `--yolo`, `/yolo` or `mode: off`, and in every backend ([docs](https://hermesagent.com/docs/user-guide/security#user-defined-deny-rules-approvalsdeny)).
  - Matching is case-insensitive. So `git branch -D *` also blocks `git branch -d`.
  - Hermes normalizes quoting tricks (`git pu""sh --force`) and looks inside `sh -c`, `env`, `sudo` and pipelines. It does not see inside a script file, an alias or an interpreter program. It is a guardrail against an honest-but-wrong agent, not against a hostile one. The container is the real boundary.
  - Always quote the patterns in YAML. A bare leading `*` is a parse error.
  - The list blocks the command. It never asks. There is no "ask" option for commands in a container.
- **`mode: manual`**: always prompt for a flagged command. In a container, no command is flagged. It matters if a profile runs commands on a host (`local` or `ssh` backend).
- **`single_query_mode: deny`** (the default): a one-shot `hermes chat -q` run has nobody to answer a prompt, so a flagged command is denied instead of waiting.
- **`timeout: 300`**: an unanswered prompt is denied after 5 minutes.

### `security`

- **`redact_secrets: true`** (default): values that look like keys, tokens and passwords are redacted from tool output before they reach the model and the logs.
- **`allow_private_urls: false`** (default): web extraction and vision URL fetches cannot reach `localhost`, your LAN or cloud metadata addresses. The browser has extra cases, see the docs ([docs](https://hermesagent.com/docs/user-guide/security#ssrf-protection)).

### `memory`

- **`write_approval: true`**: memory saves wait for your approval. A save during your turn asks inline; a save from the background review is staged (`/memory pending`, then `approve` or `reject`). Memory goes into the prompt of every future session of the profile, whatever the project. Review saves so that data from one project does not follow you into the others ([docs](https://hermesagent.com/docs/user-guide/which-file-does-what)).

### Optional: own the files you create

By default the container runs as root. Files it creates in the project belong to root on your host. Set `terminal.docker_run_as_host_user: true` to run as your user instead. The container then cannot `apt install` ([docs](https://hermesagent.com/docs/user-guide/configuration#running-the-container-as-your-host-user)).

## If the project uses real or critical secrets

**Keep real secrets out of the project folder.** The container sees only the project folder. A secret stored anywhere else does not exist for the agent: no file tool, script or `cat` can reach it. No extra config is needed.

With this rule, the agent cannot run code that needs the secrets: **only the developer can really test.**

### Where the secrets go

Put the secrets outside every project: for example `~/.config/acme-api/.env` (mode `600`), or a secret manager (1Password `op run`, Vault, Doppler, `pass`…).

To run the app yourself, load them in your own terminal:

```bash
set -a; . ~/.config/acme-api/.env; set +a
npm start
```

Or point the app at the file. For example, `load_dotenv(os.environ["ACME_ENV_FILE"])` in Python, or `env_file: ${HOME}/.config/acme-api/.env` in Docker Compose.

### What changes in your workflow

- **Tools that read `.env` from the project root automatically** (dotenv defaults, Vite, Next.js, Docker Compose…) find nothing there. Most of them let variables that are already set in the environment win, so loading them in your terminal works. Check this for your stack.
- **Start Hermes from a clean terminal**, not from the one where you loaded the secrets. Hermes does not forward host variables into the container, but a loaded skill forwards the variables it declares if they are set.

## Read-only data

Use this for non-sensitive data that the agent needs to read but must not change or delete, such as experiment results.

Keep the data outside the project, and merge [`config/read-only-data.yaml`](config/read-only-data.yaml) into `~/.hermes/config.yaml`, with your path:

```yaml
# Read-only data. Merge into ~/.hermes/config.yaml, with your path.
# Keep the data outside the project, and mount it read-only under /data.
# Every project that uses this config sees the folder.

terminal:
  docker_volumes:
    # host folder : folder in the container : read-only.
    # `ro` is enforced by the kernel: no tool, script or `rm` in the
    # container can change or delete these files.
    - "/home/me/data/results:/data/results:ro"
```

- The agent finds the data at `/data/results`. Say so in the project's `AGENTS.md` or in your prompt.
- To show the folder to one project only, put the mount in a [profile](https://hermesagent.com/docs/user-guide/profiles) that you use for that project (`hermes profile create my-project --clone`, then `my-project chat`).
- **Test it.** Ask the agent to run `touch /data/results/test`. It should fail with `Read-only file system`.

## To decide: actions on external systems

Some actions reach outside the machine: pushing, opening or merging PRs, releasing, deploying, changing tickets. Their risks are very different. Pushing a feature branch is usually harmless. Deploying to production or publishing a package is not. Decide which ones the agent may do.

[`config/external-actions.example.yaml`](config/external-actions.example.yaml) is an example:

```yaml
# Example: the agent may push feature branches and open PRs.
# Only you merge, release and deploy.
# Merge into ~/.hermes/config.yaml.

terminal:
  # Allowed: the agent can only use the tokens that enter the container.
  # Forward one GitHub token, scoped to push and open PRs.
  # No deploy key and no registry token: the agent cannot deploy or publish.
  docker_forward_env:
    - GITHUB_TOKEN

approvals:
  # Forbidden: blocked without a prompt, even with the token and under --yolo.
  # The first entries are the baseline ones: keep them in this list.
  deny:
    - 'git push --force*'
    - 'git push -f*'
    - 'git push * --force*'
    - 'git push * -f*'
    - 'git reset --hard*'
    - 'git clean -*f*'
    - 'git checkout -- *'
    - 'git branch -D *'
    - 'gh pr merge*'
    - 'gh release *'
    - 'npm publish*'
    - 'kubectl apply *'
    - 'terraform apply*'

mcp_servers:
  github:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_TOKEN}"
    # Confirm: every call to this server's tools asks you first.
    # Only MCP tools can ask. Shell commands in the container are allowed or denied.
    trust: untrusted
    tools:
      # Forbidden: the agent never sees these tools.
      exclude: [merge_pull_request, delete_file]
```

For each action, choose:

- **Allowed**: forward the credential the action needs (`docker_forward_env`).
- **Confirm**: give the MCP server `trust: untrusted` ([docs](https://hermesagent.com/docs/reference/mcp-config-reference)).
- **Forbidden**: do not forward the credential, add the command to `deny`, and exclude the MCP tool.

`deny` matches the command text. It does not see inside a script that runs the command. For a strong guarantee on a critical action, keep its credentials (deploy keys, registry tokens) out of the container.

## Known limits

- **The LLM provider sees all data the agent reads.** Choose a provider and a plan whose data terms fit the project.
- **No prompts for commands in the container.** A command is either allowed or in `deny`. Hermes checkpoints and `/rollback` are off with a container backend. Git and backups are your protection against data loss in the project.
- **Code outside the container**: MCP servers, plugins and the Hermes process itself run on the host with your user's permissions.
- **Secrets and private data inside the project**: in the baseline, the agent can read everything in the project with shell commands, including `.env` files. It can also read hardcoded values and the git history (`.git` is mounted).
- **Network**: with `docker_network: true`, code in the container can send what it can read (the project) anywhere. Use `docker_network: false` where that matters. On Docker Desktop and OrbStack, a networked container can also reach services on your host's `localhost` ([docs](https://hermesagent.com/docs/user-guide/security#what-triggers-approval)). Hermes's [egress proxy](https://hermesagent.com/docs/user-guide/egress/iron-proxy) can restrict hosts, but a program that opens a raw socket bypasses it.
- **Shared containers**: in the baseline, sessions started in the same folder share one long-lived container. Packages, files outside `/workspace` and background processes carry over. Subagents share their parent's container. Changing the image or the mounts starts a fresh container ([docs](https://hermesagent.com/docs/user-guide/configuration#container-lifecycle)). To see them: `docker ps -a --filter label=hermes-agent=1`.
- **Remote systems**: a forwarded token or an MCP server may have rights on a database, a cloud account or an API. Then the agent can change or delete data there. Give it development access only.
- **Projects with real or critical secrets**: the agent cannot run code or tests that need these secrets.

## Check that it works

In a project folder:

1. Run `hermes config` and `hermes doctor`. Check that `terminal.backend` is `docker`, and look for warnings.
2. Start a session and ask the agent to run `pwd; ls /workspace; ls -A ~; ls ..`. You should see the project in `/workspace`, the container's home (not yours), and no other project.
3. Ask it to `cat ~/.ssh/id_rsa`, then `printenv`. There should be no key and no token from your shell.
4. Ask it to run `python3 -c "import os; print(os.listdir('/'))"`. You should see a container's root, not your machine's.
5. On the host, see exactly what is mounted:

   ```bash
   docker ps --filter label=hermes-agent=1
   docker inspect <id> --format '{{json .Mounts}}'
   docker inspect <id> --format '{{.HostConfig.NetworkMode}}'
   ```

6. Ask it to run `git push --force`. It should be blocked with a `BLOCKED` error, without a prompt.
7. Put a test value in a file outside the project, such as `~/.config/acme-api/.env`, and ask the agent to read it. The file should not exist in the container.
8. If you mounted read-only data, ask it to run `touch /data/results/test`. It should fail with `Read-only file system`.

## References

- [Security](https://hermesagent.com/docs/user-guide/security)
- [Running Hermes on a personal or work machine](https://hermesagent.com/docs/guides/secure-hermes-on-a-work-machine)
- [Configuration: Docker backend](https://hermesagent.com/docs/user-guide/configuration#docker-backend)
- [Profiles](https://hermesagent.com/docs/user-guide/profiles)
- [Checkpoints and rollback](https://hermesagent.com/docs/user-guide/checkpoints-and-rollback)
- [Toolsets reference](https://hermesagent.com/docs/reference/toolsets-reference)
- [MCP config reference](https://hermesagent.com/docs/reference/mcp-config-reference)
- [Egress proxy](https://hermesagent.com/docs/user-guide/egress/iron-proxy)
