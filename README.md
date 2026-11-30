### Dotfiles

Managed using `chezmoi`.

### Global agent instructions

Edit `.chezmoitemplates/container-runtime.md` to update the shared WSL2
instructions. Add Claude Code or Codex-specific instructions to the corresponding
`CLAUDE.md.tmpl` or `AGENTS.md.tmpl`. Add Cursor-specific rules as `.mdc` files in
the local plugin's `rules` directory.

From WSL, apply the three instruction targets with their parent directories:

```sh
chezmoi apply --parent-dirs ~/.claude/CLAUDE.md ~/.codex/AGENTS.md \
  ~/.cursor/plugins/local/development-instructions
```

In a Cursor window connected to WSL, run `Developer: Reload Window` and look for
`development-instructions` in Customize. Local plugin imports must be allowed.
The plugin is installed in the WSL home, which is visible to the WSL extension
host. A native Windows window uses its own home directory.

### Podman storage cleanup

Chezmoi manages the Linux user timer, its service, and the cleanup scripts in
`~/.local/bin`. The timer runs weekly and catches up after missed runs. The
service removes Buildah working containers older than 7 days, prunes stopped
Podman containers older than 30 days and unused images older than 14 days, and
removes unused anonymous volumes.

After applying on a new Linux system with Podman, Buildah, and a systemd user
session, reload user units and start the timer for the current session. Chezmoi
installs the enablement symlink for future sessions.

```sh
systemctl --user daemon-reload
systemctl --user start podman-prune.timer
```


### Setting up WiFi

Use `iwctl`.

