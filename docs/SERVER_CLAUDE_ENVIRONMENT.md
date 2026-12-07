# Runbook: turn the server into a Claude Code environment

**Audience:** a Claude Code agent with a root shell on the server, working alongside Luc.
**Goal:** run Claude Code sessions on this box, in any of several project folders, and
reach them from Claude Desktop, claude.ai/code and the Claude mobile app.

Steps marked **[HUMAN]** need Luc. Examples: a browser login, an admin toggle, or a key that
only exists on his laptop. When you reach one, stop and ask him. Don't work around it. Every
phase ends with a **Check**. Don't start the next phase until the check passes.

Facts are from the official docs as of Dec 2026. Things the docs don't confirm are marked
**(unverified)**. Test those before you rely on them.

---

## 0. Pick the route

There are three documented ways to make a Linux box a place Claude sessions run:

| Route | What you get | Plan needed | Runs when the laptop is closed? |
|---|---|---|---|
| **A. Remote Control server** (`claude remote-control`) | An always-on process. Sessions show up in claude.ai/code, the mobile app and the Claude app's Code list. | Pro / Max / Ultra / Team / Enterprise | Yes |
| **B. Claude Desktop SSH environment** | Desktop's Code tab runs sessions on the box over SSH. Desktop installs Claude Code there itself. | Not documented | No (unverified): Desktop drives the session |
| **C. Self-hosted environment** (`claude self-hosted-runner`) | The box shows up in the **environment picker**, like the cloud environments, as `ccpool_…` | **Team or Enterprise only**, public beta, an org Owner must turn it on | Yes |

**Default plan:** do A, with one long-running server per project, and add B for
interactive work from the laptop. Do C only if Luc confirms the account is on a
Team/Enterprise org and he's an Owner. **[HUMAN]** Ask him which plan the account is on
before Phase 6.

Docs:
- Remote Control: https://code.claude.com/docs/en/remote-control
- Desktop (SSH): https://code.claude.com/docs/en/desktop
- Self-hosted environments: https://code.claude.com/docs/en/self-hosted-environments
- Install and auth: https://code.claude.com/docs/en/setup and https://code.claude.com/docs/en/authentication

---

## 1. Base host prep (as root)

Supported: Ubuntu 20.04+, Debian 10+, Alpine 3.19+. You need **at least 4 GB RAM**, on
x86_64 or arm64.

```bash
# Facts first: report these to Luc before changing anything
cat /etc/os-release; uname -m; free -h; df -h /home; nproc

apt-get update && apt-get -y upgrade
apt-get install -y git curl ca-certificates tmux ufw unattended-upgrades
git --version   # need >= 2.24 (required by the self-hosted runner)

# Dedicated non-root user that owns all Claude work
adduser --disabled-password --gecos "" claude
mkdir -p /home/claude/.ssh && chmod 700 /home/claude/.ssh
```

**[HUMAN]** Ask Luc for his SSH **public** key (`~/.ssh/id_ed25519.pub` on the laptop).
Append it to `/home/claude/.ssh/authorized_keys`, then:

```bash
chown -R claude:claude /home/claude/.ssh && chmod 600 /home/claude/.ssh/authorized_keys
```

SSH hardening. **Keep your current root session open until you've confirmed key login as
`claude` works from Luc's laptop.** Otherwise you can lock everyone out.

```bash
# /etc/ssh/sshd_config.d/10-claude.conf
cat > /etc/ssh/sshd_config.d/10-claude.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
MaxSessions 10
Subsystem sftp internal-sftp
EOF
sshd -t && systemctl reload ssh
```

`MaxSessions ≥ 2` and the SFTP subsystem are **required** by the Desktop SSH route (B).

Firewall: Remote Control and the runner connect out to Anthropic, so inbound only needs SSH.

```bash
ufw default deny incoming && ufw default allow outgoing
ufw allow OpenSSH && ufw --force enable && ufw status
```

Optional: put the box on Tailscale and limit SSH to the tailnet. Ask Luc first.

**Check:** from the laptop, `ssh claude@<server>` works with the key, and password login is
refused.

---

## 2. Install Claude Code (as `claude`)

```bash
sudo -iu claude
curl -fsSL https://claude.ai/install.sh | bash     # native installer, no Node needed, auto-updates
exec $SHELL -l
claude --version
claude doctor
```

Self-hosted runners (route C) need **v2.1.224 or later**.

**Check:** `claude --version` prints a version and `claude doctor` reports no errors.

---

## 3. Authenticate (as `claude`)

**[HUMAN]** Remote Control needs a **claude.ai subscription login**. API keys don't work,
and neither does `claude setup-token` / `CLAUDE_CODE_OAUTH_TOKEN`.

```bash
claude auth login
```

The box is headless. When the login flow prints a URL, press `c` to copy it. Send it to
Luc, he opens it in his browser and sends back the code, and you paste it into the prompt.
Never write the code or any token into a file in a repo or into chat logs you persist.

**Check:** `claude auth status` (or `/status` inside `claude`) shows the right claude.ai
account.

---

## 4. Projects and git access (as `claude`)

Put every project under one root:

```bash
mkdir -p ~/projects && cd ~/projects
```

**[HUMAN]** Git credentials. Ask Luc which he wants:
- **`gh` CLI** with a fine-grained token scoped to the repos the box should touch:
  `sudo apt-get install -y gh` (or the GitHub apt repo), then `gh auth login` and
  `gh auth setup-git`.
- **Per-repo deploy keys**: `ssh-keygen -t ed25519 -f ~/.ssh/<repo>_deploy`, then Luc adds the
  public key to the repo with write access. Map each one in `~/.ssh/config`.

Set an identity: `git config --global user.name "…"`, `git config --global user.email "…"`
(ask Luc which values).

Clone each project, for example `git clone git@github.com:l2succes/claire.git ~/projects/claire`.

### Project toolchains

Install only what the projects need. For **claire** (see its `CLAUDE.md`):
- **Bun**: `curl -fsSL https://bun.sh/install | bash`
- **Docker Engine** with the compose plugin, for Supabase, Synapse, Redis and the mautrix
  bridges. Install it as root from Docker's apt repo, then `usermod -aG docker claude`.
  ⚠️ Membership of the `docker` group is **root-equivalent**. Tell Luc and get a yes before
  you add it.
- Note: iOS Simulator and Electron testing **can't run on this Linux box**. Claire's mobile
  and desktop verification still has to happen on the Mac.

**Check:** in each project, `git pull` and `git push --dry-run` work as `claude`.

---

## 5. Route A: Remote Control server, always on (as `claude`)

### 5a. Try it in the foreground first

```bash
cd ~/projects/claire
claude remote-control --name "server-claire"
```

The command prints a URL and a QR code. **[HUMAN]** Luc opens the URL at claude.ai/code, or
finds "server-claire" in the Code list of the Claude app (mobile or Desktop), and sends a
test prompt. The session should run on the server and see `~/projects/claire`.

Flags worth knowing (run `claude remote-control --help` for the full list):
- `--name`
- `--capacity N`: concurrent sessions, default 32
- `--spawn same-dir|worktree`: use `worktree` so parallel sessions don't trample each other
- `--permission-mode`
- `--settings <file>`: use this for sandbox settings, since the `--sandbox` flag was removed
  in v2.1.300
- `--no-create-session-in-dir`

Behaviour to know about:
- Ctrl+C **archives** sessions. Running `claude remote-control` again within about 4 hours
  brings them back.
- In server mode the process **exits** after about 10 minutes of HTTP 403s. A supervisor
  should restart it.
- Transcripts are stored on Anthropic's servers.
- On Team/Enterprise, an Owner must enable Remote Control in admin settings.

### 5b. One server per project, kept alive

The docs only show `tmux`/`screen` for keeping it running. A systemd unit is our own setup
**(unverified)**.

**Option 1: systemd user template (preferred, try first)**

```bash
# as root, once: let claude's user services run without a login session
loginctl enable-linger claude
```

```bash
# as claude
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/claude-rc@.service <<'EOF'
[Unit]
Description=Claude Remote Control for ~/projects/%i
After=network-online.target

[Service]
WorkingDirectory=%h/projects/%i
Environment=PATH=%h/.local/bin:%h/.bun/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=%h/.local/bin/claude remote-control --name server-%i --spawn worktree
Restart=always
RestartSec=15

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now claude-rc@claire
journalctl --user -u claude-rc@claire -f
```

Check `which claude` and fix `ExecStart` if the binary isn't in `~/.local/bin`. If the
process exits because it wants a TTY, change `ExecStart` to
`/usr/bin/script -qfec "<same command>" /dev/null` and try again. If it still won't stay up,
use Option 2.

**Option 2: tmux (the documented route)**

```bash
tmux new -d -s rc-claire -c ~/projects/claire 'claude remote-control --name server-claire --spawn worktree'
```

Add a `@reboot` crontab line for each project so they come back after a reboot.

For each new project: clone it into `~/projects/<name>`, then
`systemctl --user enable --now claude-rc@<name>`.

**Check:** reboot the box (**[HUMAN]** ask first). After it comes back, "server-claire"
shows up again in claude.ai/code and in the app's Code list, and a prompt runs.

---

## 6. Route B: Claude Desktop SSH environment (on the laptop)

**[HUMAN]** Luc does this on his laptop. Your job is to make sure the server meets the
requirements:
- SFTP enabled and `MaxSessions ≥ 2` (Phase 1)
- About 1 GB free in `/home/claude`
- `~/.claude/remote/` not on a `noexec` mount
- `git` and `gh` installed (Phase 4)
- A login shell that runs commands sent over SSH, with nothing interactive in `.bashrc`
  that blocks

Steps for Luc, in the Desktop Code tab:
1. Open the environment selector and choose **New environment**, then the **SSH** tab.
2. Choose **Add SSH connection** and enter `claude@<server>` (or a `~/.ssh/config` alias),
   the port and the key.
3. Pick the remote folder (for example `/home/claude/projects/claire`) and choose
   **Create environment**.

Desktop installs Claude Code on the host. Repeat the steps for each project folder.

Limits of this route:
- No Browser pane or dev-server preview.
- The Files pane is view-only.
- Skills come from the remote `~/.claude/skills/`.
- No "Continue in cloud" or "Merge when ready".

**Check:** a session started from that environment runs `pwd` and `hostname` and gets the
server's values.

---

## 7. Route C (optional): self-hosted environment, Team/Enterprise only

Do this only if Phase 0 confirmed the plan.

1. **[HUMAN]** An Owner turns on **Allow self-hosted environments** under claude.ai admin
   → Cloud environments. This needs cloud sessions enabled, and orgs with ZDR or HIPAA are
   excluded. Then the Owner goes to **Self-hosted environments → New** and copies the
   **environment key**. It's shown once and expires in 365 days.
2. As root, store the key. Luc pastes it directly into this prompt, never into chat:
   ```bash
   mkdir -p /etc/claude && (umask 077 && cat > /etc/claude/environment-secret)
   chown claude:claude /etc/claude/environment-secret
   ```
3. Give the runner its own base directory, then do a test run as `claude`:
   ```bash
   mkdir -p /srv/claude-runner && chown claude:claude /srv/claude-runner
   claude self-hosted-runner --environment-secret-file /etc/claude/environment-secret --base-dir /srv/claude-runner
   ```
4. **A runner exits after it serves one session.** Run it under a supervisor that restarts
   it: systemd with `Restart=always`, or the Compose or Kubernetes recipes in
   https://code.claude.com/docs/en/self-hosted-environments-deploy. Use `--capacity` and
   `--drain-grace-sec` to tune concurrency.

Constraints:
- Repos must be cloneable over HTTPS, from GitHub or GitHub Enterprise Server.
- The runner ignores `ANTHROPIC_API_KEY` and `apiKeyHelper`.
- Usage counts against the org.
- Read the deploy page's hardening section before you go live.

**Check:** at claude.ai/code, the new environment shows up in the picker, and a session on
it runs `hostname` and gets the server's value.

---

## 8. Safety rails (apply throughout)

- Everything runs as `claude`, never as root. Use root only for the steps in Phases 1 and 7.
- Turn on sandboxing for Bash commands through a settings file, either `/sandbox` or
  `--settings`. Prefer the default permission mode for always-on servers. Bypassing
  permissions is only for disposable boxes.
- Secrets (claude login, git tokens, the environment key) go in files with mode `600`, owned
  by `claude`. Never put them in a repo, a unit file or a log.
- Only add `claude` to the `docker` group if Luc agrees. It's root-equivalent.
- Leave `unattended-upgrades` on. Claude Code updates itself.
- Report back to Luc with:
  - which routes were set up
  - the project list and the name of each server
  - anything left **[HUMAN]** or **(unverified)** that still needs a decision
