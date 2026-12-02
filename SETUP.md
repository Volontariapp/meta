# SETUP.md: getting started with Volontariapp

Goal: clone `meta`, run one command, start working. Everything is driven by the `meta` CLI (Node, no dependencies) and by the `repos.json` manifest, the single source for the list of repositories, services and local infrastructure.

## 1. Prerequisites

| Tool | Why | Installed by `setup`? |
| :--- | :--- | :--- |
| Git | cloning the repositories | no |
| GitHub CLI (`gh`), logged in | HTTPS clone without an SSH key, automatic PRs | no (`gh auth login`) |
| Docker (Docker Desktop, Rancher Desktop or Docker Engine), running | PostgreSQL, Neo4j, Redis, MinIO and ClamAV containers | no |
| Node 24.14.0 (`.node-version`) | runs the CLI and every service | yes, by `setup.sh` / `setup.ps1` |
| Yarn 4.12.0 | package manager | yes, through corepack |
| `rg`, `jq`, `mesh-mcp` | search, CI scripts, MCP server for AI agents | no (optional, reported by `doctor`) |

The `@volontariapp/*` packages are public on npm: no registry authentication is needed.

## 2. First run

Clone `meta`, then from its root:

| Environment | Command |
| :--- | :--- |
| macOS, Linux, WSL2 | `./setup.sh` |
| Windows 11 (PowerShell) | `powershell -ExecutionPolicy Bypass -File .\setup.ps1` |

The bootstrap installs Node and Yarn when needed, then runs `meta setup`: clone the repositories (HTTPS), `yarn install`, certificates, Docker infrastructure with a wait on the health checks, migrations of every service, final check. The command is idempotent: running it again breaks nothing. It stops at the first real error with a non-zero exit code.

Useful options: `--yes` (no questions, skips the optional `apps` and `shell` steps), `--no-apps`, `--no-shell`, `--ssh` (SSH clone), `--skip-infra`, `--skip-migrations`, `--build-packages`.

Then: `yarn meta start` (profile `backend-core`, environment `local`).

## 3. Commands

All through `yarn meta <command>` or `./root.sh <command>` (`help` lists everything).

| Need | Command |
| :--- | :--- |
| Check the machine | `doctor` |
| Local infrastructure | `up`, `down`, `nuke-db --yes` |
| Start the stack | `start [profile] [--env local\|dev\|test\|prod] [--delay ms]` (profiles: `backend-core`, `services`, `outbox`, `backend`, `all-no-mobile`, `all`) |
| Logs of one unit | `logs <unit> [--lines N]` (files `logs/<unit>.log`) |
| Migrations | `migrate --all` or `migrate --services user,post` (`--env local` by default) |
| Certificates | `certs` (overwrites nothing), `certs --force` |
| Repository status and updates | `repos list`, `repos status [--fetch]`, `repos sync`, `repos rebase` (`--autostash` for repositories with local changes) |
| build, lint, test everywhere | `run build`, `run lint`, `run test` (`--profile p`, `--with-packages`) |
| Migrations to `npm-packages` | `sync-migrations --dry-run`, `sync-migrations [--packages user,post]`, `sync-migrations --pr` |
| Roll out a published package | `bump [--only repo,repo] [--dry-run]` |
| Announce a PR on Discord | `notify-pr <repo> <number>` |
| Add a dependency | `add-package <package[@version]> --to repo,repo` |
| Clean and complete peerDependencies | `fix-peers` |
| Vulnerability report (high and critical, read-only) | `audit` |
| Open an IDE workspace | `ide <cursor\|code\|idea\|antigravity> <filter>` |
| Regenerate `.workspaces/*.code-workspace` | `workspaces [--check]` |
| Validate `repos.json` | `manifest` |
| Sankey of flows between services from Datadog spans | `trace-flow` (see `help` for its options) |

## 4. Workflow on a shared package

1. Change the code of the `ms-*`, then run `yarn meta sync-migrations --dry-run` and `yarn meta sync-migrations --pr` if migrations changed. The command opens the PR in `npm-packages` and then stops (STOP rule in `AGENTS.md`).
2. Wait for the CI to publish.
3. Run `yarn meta bump`: one PR per consumer, never a direct push to `main`.
4. When the CI is green and there is no conflict: `yarn meta notify-pr <repo> <number>` (1 PR = 1 Discord message; set `DISCORD_WEBHOOK_URL` in `.env.local`, see `.env.example`).

## 5. Troubleshooting per environment

**macOS**: if `fnm` is not in the PATH after `setup.sh`, open a new terminal. Docker: start Docker Desktop or Rancher Desktop before `setup`.

**Linux**: `setup.sh` uses `curl` and `unzip` to install `fnm`; install them first (`apt-get install curl unzip`). Docker Engine must be running and the user must belong to the `docker` group.

**WSL2**: work in the Linux file system (`~/`), not under `/mnt/c` (slow, permission issues). Enable the WSL integration in Docker Desktop. This environment is not tested automatically: test it by hand with `./setup.sh` then `yarn meta doctor`.

**Native Windows 11**: `setup.ps1` installs Node with `winget`. If `winget` is missing, install Node 24.14.0 from nodejs.org and run it again. The `apps` and `shell` steps are skipped (they need bash). The skill hooks (`scripts/install-skill-hooks.sh`) are not installed without bash: use WSL2 to contribute. This environment is not tested automatically.

**`docker info` error**: the daemon is not running. **Ports in use**: one infrastructure instance per machine (fixed container names), run `yarn meta down` first. **Services not healthy after 3 minutes**: `docker compose -f ci-tools/docker-compose.yml logs <service>`.

## 6. AI agents

- Rules and routing: `AGENTS.md` (matrix of MCP tools and `volontariapp-*` skills). Technical guide: `AGENT.md`.
- MCP server `mesh-mcp` (project `causalmesh`), configured by `.mcp.json` and `.agents/mesh-mcp.toml`.
- Skill for the scripts: `.agents/skills/volontariapp-meta-scripts/SKILL.md`.
- After a clone, `setup` runs `scripts/install-skill-hooks.sh`, which enables the skill check pre-commit hook in every repository.

## 7. Manual test procedure (Windows 11 and WSL2)

These two environments are not covered by the automated tests (no Windows or WSL2 runner). Run this on a clean machine, and paste the result in the PR if a step fails:

**WSL2 (Ubuntu)**
1. `wsl --install -d Ubuntu`, then Docker Desktop with the WSL integration enabled for this distribution.
2. In `~/` (never `/mnt/c`): `sudo apt-get update && sudo apt-get install -y git curl unzip`, then `gh auth login`.
3. `git clone https://github.com/Volontariapp/meta.git && cd meta && ./setup.sh`.
4. Expected: Node 24.14.0 installed by fnm, every `[n/N]` step without `[fail]` (7 steps with `--yes`, 9 in an interactive terminal), exit code 0.
5. `yarn meta doctor`: `plateforme: wsl`, every required prerequisite green.
6. `yarn meta start` then `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/api/v1/health`: `200`.
7. Run `./setup.sh` again: exit code 0, no repository modified (`yarn meta repos status`).

**Native Windows 11 (PowerShell)**
1. Install Git, GitHub CLI (`gh auth login`) and Docker Desktop.
2. `git clone https://github.com/Volontariapp/meta.git; cd meta; powershell -ExecutionPolicy Bypass -File .\setup.ps1`.
3. Expected: Node installed by `winget` (or an explicit message if `winget` is missing), then the CLI steps; the `apps` and `shell` steps are skipped with a warning.
4. Check `yarn meta doctor` (`plateforme: windows`), `yarn meta start`, then `Invoke-WebRequest http://localhost:3000/api/v1/health`: `200`.
5. Watch for: CRLF line endings in `setup.sh` (the repository enforces `\n`), paths with spaces, stopping `start` (`taskkill /T`), skill hooks not installed without bash (use WSL2 to contribute).
