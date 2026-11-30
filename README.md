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


### Setting up WiFi

Use `iwctl`.

