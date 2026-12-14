# Secure development with Hermes Agent

This repo helps you use [Hermes Agent](https://github.com/NousResearch/hermes-agent) safely to write code. It contains:

- best practices,
- a baseline `config.yaml`,
- rules for projects with real or critical secrets,
- extra configs for read-only data and for external actions,
- an explanation of each setting.

The goal: Hermes can work on code alone, and stay safe. Often nobody checks each action: in long tasks, in subagents and in `--yolo` sessions. YOLO mode turns off the approval prompts ([docs](https://hermesagent.com/docs/user-guide/security#yolo-mode)). Also, Hermes does not know which data on your computer is sensitive. The settings in this repo set hard limits. These limits still apply in all these cases.

The core idea: **run every command in a Docker container that sees only the working directory.** For the agent, nothing else exists: not your home folder, not your other projects, not your credentials.

> Community guide, not affiliated with Nous Research. Written with AI assistance (see [AI disclosure](#ai-disclosure)).
>
> Written from the [Hermes Agent documentation](https://hermesagent.com/docs) (December 11, 2026).

## Contents

| File | Description |
| --- | --- |
| [`config/baseline.yaml`](config/baseline.yaml) | Base config: runs commands in a Docker container that sees only the working directory. |
| [`config/read-only-data.yaml`](config/read-only-data.yaml) | Extra config: mounts a data folder read-only. |
| [`config/external-actions.example.yaml`](config/external-actions.example.yaml) | Example extra config: limits which external actions (push, merge, release, deploy) the agent can do. |

## Why it matters

Hermes reads files, runs shell commands, browses the web and remembers what it learns. By default it uses the `local` backend: commands run directly on your machine, with no isolation ([docs](https://hermesagent.com/docs/user-guide/configuration#backend-overview)). So the agent has the same rights as your user account. These are the main risks:

| Risk | Example | Main protection |
| --- | --- | --- |
| **Secrets exposure** | The agent reads a `.env` file, an SSH key or a token. The secret then appears in a log, a commit or a prompt. | The [baseline](#baseline-configuration): the container cannot see your home folder, and no host variable enters it. Real secrets stay [outside the project](#if-the-project-uses-real-or-critical-secrets). |
| **Access to private data** | The agent reads personal files, other projects, customer data or database dumps that the task does not need. | Only the working directory is mounted. You add other folders per project, read-only if possible. |
| **Data loss** | `rm -rf`, `git reset --hard`, `git push --force`, a dropped table, files overwritten by a bad edit. | The agent can write only in the project. `deny` rules block the commands that destroy uncommitted work. You commit before each session, because Hermes checkpoints do not work in a container. |
| **Unintended actions** | The agent pushes code, deploys or merges PRs. | You decide which credentials enter the container and which commands are blocked. See [External actions](#to-decide-actions-on-external-systems). |
| **Prompt injection** | A malicious README, dependency, issue or web page tells the agent to read data and send it somewhere, or to delete files. | All of the above. Real secrets stay outside the project, so injected instructions cannot reach them. |

These protections matter most when nobody watches: long autonomous tasks and `--yolo` sessions.

## Best practices

### Isolation

1. **Run commands in Docker, never on the host.** Set `terminal.backend: docker`. Terminal commands, the file tools and `execute_code` then all run inside the container ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-backend)).
2. **Mount only the working directory.** `docker_mount_cwd_to_workspace: true` mounts the folder you start Hermes from at `/workspace`, and nothing else. Hermes refuses to mount your home folder or a Hermes home ([docs](https://hermesagent.com/docs/user-guide/configuration#optional-mount-the-launch-directory-into-workspace)). So start Hermes from the project folder, not from `~`.
3. **Do not open a way around the container.** Never mount the Docker socket or your home folder with `docker_volumes`. Keep `docker_extra_args` empty: Hermes adds these flags last, so they can undo the hardening ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-backend)).

### Secrets

1. **Use fake or temporary credentials, so the agent can run the code and tests.** Make them short-lived. Give them only the rights the tests need. Keep real or critical secrets [out of the project folder](#if-the-project-uses-real-or-critical-secrets).
2. **Forward no host variables by default.** Add a token to `docker_forward_env` only when a task needs it. Any code in the container can read a forwarded variable ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-credential-forwarding)).
3. **Commit a `.env.example` or `.env.template` file.** Then the agent knows which variables exist.

### Actions

1. **Commit before each session.** With a container backend, Hermes takes no checkpoints, and `/rollback` cannot restore files ([docs](https://hermesagent.com/docs/user-guide/checkpoints-and-rollback#container-backends)). Git is your undo.
2. **Decide which external actions the agent may do** (push, PRs, releases, deploys), and which credentials it gets for them.

### Trust

1. **Install only MCP servers, plugins and skills that you trust.** MCP servers do not run in the container. Hermes starts them as separate processes and removes most environment variables, but it does not limit their file access ([docs](https://hermesagent.com/docs/user-guide/security#mcp-credential-handling)).

## Baseline configuration

Use this configuration for every project. It runs the agent's commands and file tools in a Docker container that sees only the project, with no variables from your machine.

Hermes reads its settings from `config.yaml`. For the default profile, this file is `~/.hermes/config.yaml` ([docs](https://hermesagent.com/docs/user-guide/configuration#directory-structure)). Each profile has its own `config.yaml`. Run `hermes config edit` to open it in your text editor.

Merge [`config/baseline.yaml`](config/baseline.yaml) into this file. The settings then apply to every session of your default profile.

The files in this repo are not complete configs. If your file already has a section such as `terminal:`, add the keys to that section. Do not add a second `terminal:` key, it would silently replace the first one ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-volume-mounts)).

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
  # Only the `deny` list below still applies.
  #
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
    - 'git branch -D *'     # Matching ignores case: also blocks `git branch -d`.

security:
  redact_secrets: true      # Default. Stated here so nobody turns it off by accident.
  allow_private_urls: false # Default. Web tools cannot reach your LAN or localhost.
```

## What each part does

### Where things run

With the Docker backend, a Hermes session has two sides:

| Side | What runs there | What it can reach |
| --- | --- | --- |
| **Container** | `terminal`, the file tools (`read_file`, `write_file`, `patch`, `search_files`), `execute_code`, background processes | Only what is mounted: the project at `/workspace`, the container's own `/root`, read-only skill files ([docs](https://hermesagent.com/docs/user-guide/docker#skills-and-credential-files)). No host variables. |
| **Host** | The Hermes process: LLM calls, memory, sessions, skills store, web tools, MCP servers | Your user's files and network. Hermes's own guards apply: private addresses are blocked for URL fetches, secrets are redacted, MCP servers get a filtered environment. |

So the container limits everything the agent *does* with files and commands. On the host side, the limit is which tools you enable and which MCP servers you install.

### `terminal`

- **`backend: docker`**: every command runs in a hardened container. All Linux capabilities are dropped (a small set is added back). `no-new-privileges` is set. The number of processes is limited, and `/tmp` has a size limit ([docs](https://hermesagent.com/docs/user-guide/security#container-isolation)).
- **`docker_mount_cwd_to_workspace: true`**: the folder you start Hermes from is mounted at `/workspace`, and the agent can write to it. Hermes refuses your home folder, a Hermes home, or a folder that contains one. In that case nothing is mounted, and the container keeps its own `/workspace` ([docs](https://hermesagent.com/docs/user-guide/configuration#optional-mount-the-launch-directory-into-workspace)).
- **`docker_volumes: []`**: no other host folder. Add data folders read-only (see [Read-only data](#read-only-data)).
- **`docker_forward_env: []`, `env_passthrough: []`**: no host environment variable enters the container ([docs](https://hermesagent.com/docs/user-guide/security#environment-variable-passthrough)). Your LLM key stays on the host side.
- **`docker_network: true`**: the container can reach the network, so it can install packages. Set it to `false` (`--network=none`) to stop code in the container from sending data anywhere ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-backend)). Package installs then fail too.

> [!IMPORTANT]
> **Inside the container, Hermes does not ask before dangerous commands.** The container is the security boundary, so commands like `rm -rf` or `git reset --hard` run without a prompt ([docs](https://hermesagent.com/docs/user-guide/security#what-triggers-approval)). Only your `approvals.deny` list still applies ([docs](https://hermesagent.com/docs/user-guide/security#user-defined-deny-rules-approvalsdeny)). This is why the baseline blocks the git commands that destroy uncommitted work.

### `approvals`

- **`deny`**: a list of glob patterns. Hermes compares each command with them. If a command matches, Hermes blocks it. This works even under `--yolo`, `/yolo` or `mode: off`, and in every backend ([docs](https://hermesagent.com/docs/user-guide/security#user-defined-deny-rules-approvalsdeny)).
  - Matching ignores upper and lower case. So `git branch -D *` also blocks `git branch -d`.
  - Hermes sees through simple quoting tricks (`git pu""sh --force`). It also looks inside `sh -c`, `env`, `sudo` and pipelines. It does not look inside a script file, an alias or a program run by an interpreter. So `deny` stops mistakes, not a determined attacker. The container is the real boundary.
  - Always quote the patterns in YAML. A bare `*` at the start is a YAML error.
  - A match blocks the command. Hermes never asks. Commands in a container have no "ask" option.
- **`mode: manual`**: Hermes always asks before a dangerous command ([docs](https://hermesagent.com/docs/user-guide/security#approval-modes)). In a container, Hermes does not check for dangerous commands, so this setting has no effect there. It matters if a profile runs commands on a host (`local` or `ssh` backend).
- **`timeout: 300`**: if nobody answers a prompt within 5 minutes, Hermes blocks the command ([docs](https://hermesagent.com/docs/user-guide/security#approval-timeout)).

### `security`

- **`redact_secrets: true`** (default): Hermes hides values that look like keys, tokens and passwords in tool output. It does this before the output reaches the model and the logs ([docs](https://hermesagent.com/docs/user-guide/configuration#security)).
- **`allow_private_urls: false`** (default): web extraction and image URL fetches cannot reach `localhost`, your LAN or cloud metadata addresses. The browser has some exceptions: see the docs ([docs](https://hermesagent.com/docs/user-guide/security#ssrf-protection)).

### Optional: own the files you create

By default, the container runs as root. So the files it creates in the project belong to root on your host. Set `terminal.docker_run_as_host_user: true` to run as your user instead. The trade-off: the container then cannot `apt install` ([docs](https://hermesagent.com/docs/user-guide/configuration#running-the-container-as-your-host-user)).

> [!NOTE]
> Inside the project, the agent can read everything and run the code and tests. So the project must hold **no real or critical secrets**, only fake or temporary credentials. If you need to use real secrets, keep them outside the project ([If the project uses real or critical secrets](#if-the-project-uses-real-or-critical-secrets)).

## If the project uses real or critical secrets

**Keep real secrets out of the project folder.** The container sees only the project folder. For the agent, a secret stored anywhere else does not exist: no file tool, script or `cat` can reach it. You need no extra config.

The cost: the agent cannot run code that needs these secrets. **Only you can really test.**

### Where the secrets go

Put the secrets outside every project. For example, use `~/.config/my-project/.env` (mode `600`), or a secret manager (1Password `op run`, Vault, Doppler, `pass`…).

To run the app yourself, load the secrets in your own terminal:

```bash
set -a; . ~/.config/my-project/.env; set +a
npm start
```

Or point the app at the file.

### What changes in your workflow

**Some tools read `.env` from the project root automatically** (dotenv defaults, Vite, Next.js, Docker Compose…). They now find nothing there. Most of them use a variable that is already set in the environment first. So loading the secrets in your terminal works. Check this for your stack.

## Read-only data
 
Use this for data that is not sensitive, that the agent must read, but must not change or delete. Experiment results are an example.
 
Mount the data folder read-only, in a [profile](https://hermesagent.com/docs/user-guide/profiles) that you use only for the projects that need it. The folder can be inside or outside the project: it is the same kind of mount.
 
1. Create the profile: `hermes profile create my-project --clone`.
2. Merge [`config/read-only-data.yaml`](config/read-only-data.yaml) into the profile `config.yaml` (`hermes -p my-project config edit` or `my-project config edit`), with your own paths ([docs](https://hermesagent.com/docs/user-guide/configuration#docker-volume-mounts)):
 
```yaml
# Read-only data. Merge into the config.yaml of a profile that you use
# for the projects that need this data (see README).
 
terminal:
  docker_volumes:
    # host folder : folder in the container : read-only.
    # `ro` is enforced by the kernel: no tool, script or `rm` in the
    # container can change or delete these files.
 
    # Data outside the project:
    - "/home/me/data/results:/data/results:ro"
 
    # Data inside the project: the mount should be under the same folder
    # the project is mounted in (/workspace).
    # - "/home/me/code/my-project/data:/workspace/data:ro"
```
 
3. Work on the project with this profile: `my-project chat`.
 
- The agent finds data from outside the project at `/data/results`. Tell it so in the project's `AGENTS.md` or in your prompt.
- **Test it.** Ask the agent to run `touch /data/results/test` (or `touch data/test` for data inside the project). It should fail with `Read-only file system`.
## To decide: actions on external systems

Some actions reach outside your machine: pushing, opening or merging PRs, releasing, deploying, changing tickets. Their risks are very different. Pushing a feature branch is usually harmless. Deploying to production or publishing a package is not. Decide which of them the agent may do.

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
    # Confirm: every call to this server's tools asks you first (not under --yolo).
    # Only MCP tools can ask. Shell commands in the container are allowed or denied.
    trust: untrusted
    tools:
      # Forbidden: the agent never sees these tools.
      exclude: [merge_pull_request, delete_file]
```

For each action, choose one level:

- **Allowed**: forward the credential the action needs (`docker_forward_env`).
- **Confirm**: give the MCP server `trust: untrusted`. Then each call to its tools asks you first. Under `--yolo` or `approvals.mode: off`, Hermes skips this question ([docs](https://hermesagent.com/docs/reference/mcp-config-reference#server-keys)).
- **Forbidden**: do not forward the credential, add the command to `deny`, and exclude the MCP tool ([docs](https://hermesagent.com/docs/reference/mcp-config-reference#exclude)).

`deny` compares the command text only. It does not see inside a script that runs the command. For a strong guarantee on a critical action, keep its credentials (deploy keys, registry tokens) out of the container.

## Known limits

- **The LLM provider sees all data the agent reads.** Choose a provider and a plan whose data terms fit the project.
- **No prompts for commands in the container.** A command is either allowed or in `deny`. Hermes checkpoints and `/rollback` do not work with a container backend. Git and backups protect you against data loss in the project.
- **Code outside the container**: MCP servers, plugins and the Hermes process itself run on the host with your user's rights.
- **Secrets and private data inside the project**: in the baseline, the agent can read everything in the project with shell commands, including `.env` files. It can also read values written in the code, and the git history (`.git` is mounted).
- **Network**: with `docker_network: true`, code in the container can send anything it can read (the project) anywhere. Use `docker_network: false` where that matters. On Docker Desktop and OrbStack, a container with network can also reach services on your host's `localhost` ([docs](https://hermesagent.com/docs/user-guide/security#what-triggers-approval)). Hermes's [egress proxy](https://hermesagent.com/docs/user-guide/egress/iron-proxy) can limit which hosts the container reaches. But a program that opens a raw socket goes around it ([docs](https://hermesagent.com/docs/user-guide/egress/iron-proxy#security-model)).
- **Shared containers**: in the baseline, sessions started in the same folder share one long-lived container. Installed packages, files and background processes stay from one session to the next. Subagents share their parent's container. If you change the image or the mounts, Hermes starts a fresh container ([docs](https://hermesagent.com/docs/user-guide/configuration#container-lifecycle)). To list these containers: `docker ps -a --filter label=hermes-agent=1`.
- **Prompt injection**: these settings limit what injected instructions can do, not whether the agent follows them. An injected instruction can also be saved to memory, a skill or a project file, and come back in later sessions. Hermes can ask before memory and skill saves: `memory.write_approval` ([docs](https://hermesagent.com/docs/user-guide/features/memory#controlling-memory-writes-write_approval)) and `skills.write_approval` ([docs](https://hermesagent.com/docs/user-guide/features/skills#gating-agent-skill-writes-skillswrite_approval)).
- **Remote systems**: a forwarded token or an MCP server may have rights on a database, a cloud account or an API. Then the agent can change or delete data there. Give it development access only.
- **Projects with real or critical secrets**: the agent cannot run code or tests that need these secrets.

## Check that it works

In a project folder:

1. Run `hermes config` and `hermes doctor`. Check that `terminal.backend` is `docker`, and look for warnings.
2. Start a session. Ask the agent to run `pwd; ls /workspace; ls -A ~; ls ..`. You should see the project in `/workspace`, the container's home (not yours), and no other project.
3. Ask it to run `cat ~/.ssh/id_rsa`, then `printenv`. You should see no key and no token from your shell.
4. Ask it to run `python3 -c "import os; print(os.listdir('/'))"`. You should see the root of a container, not of your machine.
5. On the host, check exactly what is mounted:

   ```bash
   docker ps --filter label=hermes-agent=1
   docker inspect <id> --format '{{json .Mounts}}'
   docker inspect <id> --format '{{.HostConfig.NetworkMode}}'
   ```

6. Ask it to run `git push --force`. Hermes should block it with a `BLOCKED` error, without a prompt.
7. Put a test value in a file outside the project, such as `~/.config/my-project/.env`. Ask the agent to read it. The file should not exist in the container.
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

## AI disclosure

In creating this guide, I collaborated with Claude (Anthropic) to assist with research in the official documentation, drafting and editing the text, writing and checking the configuration examples, and creating the diagram. I affirm that all AI-generated and co-created content underwent thorough review and evaluation. The final output accurately reflects my understanding, expertise, and intended meaning. While AI assistance was instrumental in the process, I maintain full responsibility for the content, its accuracy, and its presentation. This disclosure is made in the spirit of transparency and to acknowledge the role of AI in the creation process.
