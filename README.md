# OpenClaw Clean Install SOP

This SOP is distilled from a clean OpenClaw setup performed on 2026-05-06 on a WSL2 Ubuntu host. It is written to be repeatable and shareable, while avoiding the failure mode that broke earlier OpenClaw installs: manually editing package-managed runtime files.

## Goal

Install or recover OpenClaw onto a clean, update-safe baseline:

- OpenClaw taught the local operating doctrine before it is asked to maintain itself.
- Previous OpenClaw failure modes recorded in workspace memory/reference docs.
- OpenClaw installed through the package manager, not patched in place.
- Gateway service running under a system Node runtime.
- Local state, credentials, workspace files, and memory restored only after the clean runtime is proven healthy.
- `openclaw doctor`, `openclaw gateway probe`, and service logs used as proof gates.

## Non-Negotiables

Do not hand-edit:

- installed OpenClaw package files
- `dist/`
- package-managed `node_modules/`
- generated runtime dependency caches
- generated registries
- lock/cache artifacts
- generated systemd service files, unless OpenClaw does not provide a supported installer path and you are deliberately documenting a temporary workaround

Fixes should go through:

- OpenClaw config commands
- supported OpenClaw install/update/doctor flows
- package managers
- workspace files
- supported secret/auth stores
- upstream PRs

## Teach The Doctrine First

Before asking OpenClaw to fix OpenClaw, make its local workspace agent-first and teach it the known failure mode. This is not cosmetic. The previous bad path was an agent making plausible "small fixes" inside package-managed runtime files, which contaminated future updates.

Create or update the workspace docs under the target user's OpenClaw workspace:

```bash
workspace="${OPENCLAW_WORKSPACE:-$HOME/.openclaw/workspace}"
mkdir -p "$workspace/references" "$workspace/memory"
```

At minimum, the workspace should contain:

- `AGENTS.md`: short operating map and hard rules.
- `MEMORY.md`: durable long-term memory, sanitized and secret-free.
- `memory/YYYY-MM-DD.md`: daily setup notes and proof.
- `references/openclaw-clean-room-recovery.md`: local summary of the previous failure mode and recovery doctrine.

The doctrine to record:

- Humans steer; agents execute.
- Inspect reality before acting.
- Act in small, reversible, verified slices.
- Every meaningful change leaves proof.
- `AGENTS.md` is a map, not an encyclopedia.
- Durable knowledge belongs close to the workspace or code it governs.
- Repeated pain becomes a guardrail.
- Stale harness gets removed rather than preserved as ceremony.
- Never store secrets in memory, docs, git commits, or logs.

If the user already has harness-engineering doctrine, load it and summarize the relevant parts into the OpenClaw workspace:

```bash
sed -n '1,220p' "$HOME/harness-engineering.md" 2>/dev/null || true
sed -n '1,220p' "$HOME/harness-engineering-v3.md" 2>/dev/null || true
```

Then write the local rule. Example language:

```markdown
## OpenClaw Install Integrity

Do not hand-edit installed OpenClaw package files, package-managed node_modules,
dist, generated runtime dependency caches, generated registries, lock files, or
cache artifacts.

Safe changes live in workspace files, OpenClaw config, supported secret/auth
stores, supported plugin/package-manager flows, or upstream PRs.

If startup/update breaks: preserve evidence, isolate state, establish a clean
package-manager baseline, restore selected state incrementally, and validate
after each step.
```

If OpenClaw memory search is available, add the doctrine files and clean-room reference as indexed memory sources or extra paths. Use an environment-backed secret for any embedding key:

```bash
chmod 600 "$HOME/.openclaw/.env" 2>/dev/null || true
openclaw memory status || true
openclaw memory sync || true
```

Proof gate for this phase:

- OpenClaw can read the workspace doctrine.
- The clean-room failure mode is recorded locally.
- The raw secret values are not present in `AGENTS.md`, `MEMORY.md`, daily memory, or reference docs.
- If memory search is configured, a query for "OpenClaw clean-room recovery" returns the local rule.

## Preflight

Record the current state before changing anything.

```bash
set -euo pipefail

date -Is
command -v openclaw || true
openclaw --version || true
command -v node || true
node --version || true
/usr/bin/node --version || true
npm --version || true

systemctl --user status openclaw-gateway.service --no-pager -l || true
systemctl --user cat openclaw-gateway.service || true
openclaw doctor --non-interactive --no-workspace-suggestions || true
openclaw gateway probe --json || true
```

Red flags this SOP is designed to fix:

- gateway service uses `~/.nvm/.../bin/node`
- gateway service `PATH` contains version managers or package-manager paths
- `/usr/bin/node` is older than the required OpenClaw runtime
- `openclaw doctor` says system Node 22 LTS or Node 24 is missing
- OpenClaw exists both under nvm and system npm

## Preserve Evidence And State

Create a timestamped backup before stopping services or reinstalling packages.

```bash
set -euo pipefail

backup_dir="$HOME/.openclaw-setup-backup-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$backup_dir"

cp -a "$HOME/.config/systemd/user/openclaw-gateway.service" \
  "$backup_dir/openclaw-gateway.service.before" 2>/dev/null || true

cp -a "$HOME/.openclaw/openclaw.json" \
  "$backup_dir/openclaw.json.before" 2>/dev/null || true

printf '%s\n' "$backup_dir"
```

If this is a true recovery from a broken install, preserve more state before proceeding:

```bash
cp -a "$HOME/.openclaw" "$backup_dir/openclaw-state.before" 2>/dev/null || true
cp -a "$HOME/.config/systemd/user" "$backup_dir/systemd-user.before" 2>/dev/null || true
```

Do not copy old dependency caches or package-managed runtime directories back into a new install.

## Stop Live OpenClaw Processes

```bash
systemctl --user stop openclaw-gateway.service || true
systemctl --user stop openclaw-memory-guard.timer openclaw-memory-guard.service 2>/dev/null || true

ps -eo pid,ppid,cmd | rg 'openclaw|npm install' | rg -v 'rg' || true
```

If anything OpenClaw-related is still running, identify it before continuing.

## Install System Node

For Ubuntu/WSL2, install Node 24 from NodeSource.

```bash
set -euo pipefail

sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs

/usr/bin/node -v
/usr/bin/npm -v
```

Expected proof:

```text
/usr/bin/node -> v24.x
```

Node 22 LTS can also work if OpenClaw supports it, but Node 24 was the clean target used in this setup.

## Install OpenClaw Through System npm

Install OpenClaw globally using the system npm, not npm from nvm.

```bash
set -euo pipefail

sudo /usr/bin/npm install -g openclaw@latest

/usr/bin/openclaw --version
npm root -g
```

Expected shape:

```text
openclaw resolves to /usr/bin/openclaw
package lives under /usr/lib/node_modules/openclaw
```

If an old nvm global OpenClaw exists, remove it through that nvm npm. Do not delete package files by hand.

```bash
if [ -x "$HOME/.nvm/current/bin/npm" ]; then
  "$HOME/.nvm/current/bin/npm" uninstall -g openclaw || true
fi

hash -r
command -v openclaw
openclaw --version
```

## Regenerate The Gateway Service

Use OpenClaw's supported installer or doctor flow to generate the user service. Do not manually rewrite the service file unless you are documenting a temporary unsupported workaround.

The exact command may vary by OpenClaw version. Check available help first:

```bash
openclaw gateway --help
openclaw doctor --help
```

Then run the supported install/configure flow for your version. In the observed setup, the service ended in this shape:

```text
ExecStart=/usr/bin/node /usr/lib/node_modules/openclaw/dist/index.js gateway --port 18789
```

After regenerating:

```bash
systemctl --user daemon-reload
systemctl --user enable --now openclaw-gateway.service
systemctl --user status openclaw-gateway.service --no-pager -l
systemctl --user cat openclaw-gateway.service
```

Proof gate:

- `ExecStart` uses `/usr/bin/node`.
- `ExecStart` points to `/usr/lib/node_modules/openclaw/...`.
- Service is `active (running)`.

## Configure OpenClaw State Incrementally

Only after the clean runtime starts, restore or configure durable state:

- workspace path
- identity and memory files
- channel credentials
- device identity, if needed
- secret references
- selected OpenClaw config

Avoid restoring:

- old `node_modules`
- runtime dependency caches
- generated registries
- stale lock files
- old service files
- old logs, unless needed for audit
- session transcripts, unless needed for audit

Use OpenClaw config commands where possible:

```bash
openclaw config get
openclaw config patch --help
openclaw doctor --non-interactive --no-workspace-suggestions
```

If using environment-backed secrets, store them outside shareable docs and lock down permissions:

```bash
chmod 600 "$HOME/.openclaw/.env"
```

Do not paste API keys into markdown, git commits, shell history, logs, or memory files.

## Optional Channel Hardening

For Telegram or other remote channels:

- use allowlists for direct messages and groups
- require mentions in groups
- keep gateway bind mode loopback unless remote access is deliberately needed
- do not expose the control UI publicly

In the observed setup, the gateway was local-loopback only on port `18789`, with Telegram configured and running.

## Validation

Run these after every significant restore step.

```bash
set -euo pipefail

command -v openclaw
openclaw --version
command -v node
node --version

systemctl --user status openclaw-gateway.service --no-pager -l
openclaw gateway probe --json
openclaw status || true
openclaw doctor --non-interactive --no-workspace-suggestions || true

journalctl --user -u openclaw-gateway.service --since '2 minutes ago' --no-pager -o short-iso | tail -n 120
ps -eo pid,ppid,cmd | rg 'openclaw|npm install' | rg -v 'rg' || true
```

Healthy proof from the observed install:

- `openclaw` resolved to `/usr/bin/openclaw`.
- `node` resolved to `/usr/bin/node`.
- Node was `v24.15.0`.
- Gateway ran `/usr/bin/node /usr/lib/node_modules/openclaw/dist/index.js gateway --port 18789`.
- `openclaw gateway probe --json` returned `ok: true`.
- Probe had `rpcOk: true`.
- Probe had `scopeLimited: false`.
- Capability was `admin_capable`.
- Plugins loaded without errors.
- Telegram channel was configured and running.

## Known Caveat From This Install

One later live check still showed a doctor warning because the generated user service `PATH` contained:

```text
$HOME/.nvm/current/bin
```

Do not "fix" that by hand-editing the generated service file as a first move. Treat it as a supported-installer or upstream issue unless OpenClaw provides no clean service regeneration path.

The important baseline proof was still correct:

```text
ExecStart=/usr/bin/node /usr/lib/node_modules/openclaw/dist/index.js gateway --port 18789
```

## Recovery Pattern If It Breaks Again

Use the clean-room loop:

1. Preserve evidence and state.
2. Stop live OpenClaw processes.
3. Move old state aside instead of deleting it.
4. Reinstall Node/OpenClaw only through package managers.
5. Prove a blank clean baseline healthy.
6. Restore selected durable state incrementally.
7. Validate after every restore step.
8. Write down the result.

## Shareable Checklist

- [ ] Teach OpenClaw the local harness-engineering doctrine.
- [ ] Record the previous OpenClaw package-contamination failure mode.
- [ ] Verify the doctrine and failure mode are in workspace memory/docs.
- [ ] Read the clean-room rule before touching the install.
- [ ] Capture `doctor`, service, Node, npm, and gateway probe state.
- [ ] Back up `openclaw.json` and the generated service file.
- [ ] Stop OpenClaw user services.
- [ ] Install system Node 24.
- [ ] Install OpenClaw with system npm.
- [ ] Remove old nvm global OpenClaw through nvm npm, if present.
- [ ] Regenerate gateway service through OpenClaw-supported commands.
- [ ] Start and enable the user service.
- [ ] Verify `ExecStart` uses `/usr/bin/node`.
- [ ] Verify OpenClaw package path is under `/usr/lib/node_modules/openclaw`.
- [ ] Restore only durable config, credentials, workspace, and memory state.
- [ ] Run `openclaw gateway probe --json`.
- [ ] Run `openclaw doctor`.
- [ ] Record any remaining warnings as supported-installer/upstream issues, not reasons for package surgery.

## Source Notes

This SOP was built from local setup logs and OpenClaw workspace notes from a clean install performed on 2026-05-06.

Secrets, channel identifiers, tokens, raw credentials, and user-specific paths were intentionally omitted.

Primary evidence categories:

- setup session logs
- OpenClaw workspace memory
- clean-room recovery notes
- configuration snapshots
