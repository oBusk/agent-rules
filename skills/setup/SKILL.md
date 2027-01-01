---
name: setup
description: Check that my global rules and the git settings they rely on are in place, and fix what's missing.
disable-model-invocation: true
---

# Set up obusk-rules

Detect the agent and environment first:

- **Claude Code:** `CLAUDE_PLUGIN_ROOT` is set (or running inside Claude Code). It is a cloud
  session if `CLAUDE_CODE_REMOTE` is `true`.
- **Antigravity:** running inside Antigravity. It is a cloud session if running inside a Remote
  Agent VM, otherwise local.

Run every check that applies, report the results, and wait for my OK before you change
anything. In a cloud session, only check 1 applies.

`~` is the home folder as Bash sees it (`$HOME`). Run the commands in Bash, which is Git Bash
on Windows.

## Checks

### 1. The rules are installed

- **Claude Code:** the plugin's `SessionStart` hook copies its `rules/AGENTS.md` to
  `~/.claude/rules/obusk-rules.md`. Both files should be identical:

  ```bash
  cmp "${CLAUDE_PLUGIN_ROOT}/rules/AGENTS.md" ~/.claude/rules/obusk-rules.md
  ```

  If they aren't, the hook hasn't run with this version of the plugin. The fix is a new
  session. If the check fails there too, the hook itself is failing: look into that instead of
  copying the file by hand.

- **Antigravity (local):** the plugin loads `rules/AGENTS.md` natively when installed. Check
  that either `~/.gemini/config/plugins/obusk-rules/rules/AGENTS.md` exists, or a local clone
  is registered in `~/.gemini/config/plugins.json` (or `~/.gemini/config/rules.json`). If
  neither is found, report it and suggest running
  `agy plugin install https://github.com/oBusk/agent-rules` or adding the clone path to
  `~/.gemini/config/plugins.json`.

- **Antigravity (cloud):** check that `~/.gemini/AGENTS.md` exists and is non-empty (and
  matches `rules/AGENTS.md` if this repo is attached to the project). If it is missing or
  outdated, report it and point to the Setup script snippet in `README.md`.

### 2. The rules load only once

- **Claude Code:** check that the old `~/.claude/rules/obusk-config.md` is not present
  alongside `~/.claude/rules/obusk-rules.md`; if it is, remove it and make sure the old
  `obusk-config` plugin is uninstalled.

  `~/.claude/CLAUDE.md` is for rules that only apply to this machine. It's fine if it doesn't
  exist. Look for what would load the shared rules a second time:

  - an `@` import of the rules from a clone of this repo. The path may reference the current
    repo (`agent-rules/rules/AGENTS.md`) or historical names (`claude-config/CLAUDE.md`,
    `claude-config/obusk-config.md`, or `claude-config/rules/AGENTS.md`). Read the imported
    file to be sure. If it no longer exists, the import is a leftover too.
  - a pasted copy of the rules, whole or in part, possibly an older version.

- **Antigravity (local):** check that an older `~/.gemini/config/plugins/obusk-config` plugin
  isn't installed alongside `obusk-rules`; if it is, uninstall it with
  `agy plugin uninstall obusk-config`. Also check `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`,
  `~/.gemini/config/AGENTS.md`, `~/.gemini/config/GEMINI.md`, and `~/.gemini/config/rules/*.md`
  for duplicate imports (`@[...]` or `@...`) referencing a clone of this repo, or pasted copies
  of the shared rules. Preserve any machine-only rules.

**Fix:** remove only the import or the copy, and keep everything else as it is. If a pasted
part differs from the plugin's `rules/AGENTS.md`, show me the difference first, since it may
be a change I want to keep. Don't remove anything while check 1 fails, or this machine ends
up without the rules. If nothing is left, delete the file.

### 3. Git fails instead of hanging

Commits are SSH-signed with a key that has a passphrase. Without the key in the SSH agent,
git asks for the passphrase and waits, and in the agent's shell nobody sees the question. Two
variables send the question to a program that always refuses, so git fails at once:

- `SSH_ASKPASS_REQUIRE` is `force`.
- `SSH_ASKPASS` is the full path to a `false` program that exists on this machine. Find it
  with `bash -c 'type -P false'`. On Windows, use the output of `cygpath -m "$(type -P false).exe"`,
  for example `C:/Program Files/Git/usr/bin/false.exe`.

- **Claude Code:** `~/.claude/settings.json` should have both under `env`.

  **Fix:** add or correct only these two values. Edit the text in place, so that all other
  settings and the formatting stay the same. Afterwards, check that the file is still valid
  JSON. The change takes effect in new sessions.

- **Antigravity (local):** Antigravity does not read `~/.claude/settings.json` and has no
  agent-scoped `env` config. **Never set or offer to set `SSH_ASKPASS_REQUIRE=force` or
  `SSH_ASKPASS` globally** in OS/User environment variables or a general shell profile —
  `force` overrides interactive terminals too and breaks `ssh-add` in normal shells.

  - Check `printenv SSH_ASKPASS_REQUIRE SSH_ASKPASS` only to catch accidental global setup:
    if `SSH_ASKPASS_REQUIRE` is `force` in the OS/User environment or shell profile (not
    from an `agy`-only wrapper), flag it so I can remove it.
  - Otherwise report OK (skip): rely on `rules/AGENTS.md` checking `ssh-add -l` first, or
    optionally note that `agy` CLI can be wrapped in a shell function if I want those
    variables scoped to `agy` only.

### 4. Commits are signed

Applies to both Claude Code and Antigravity locally. Report only. Never open a private key.
Running `ssh-add` and typing the passphrase is up to me, in a normal terminal.

- `git config --global --get-regexp '^(gpg\.|commit\.gpgsign|user\.signingkey)'` shows
  `gpg.format` as `ssh`, `commit.gpgsign` as `true`, and a `user.signingkey`.
- When `SSH_ASKPASS_REQUIRE` and `SSH_ASKPASS` are configured for the agent (Claude Code, or
  already present from an `agy`-only wrapper), verify that a signed commit without an agent
  fails within seconds. Try it in a temporary repo, with the values that the agent has or will
  get after the fix, and give the command a timeout of 20 seconds. Remove the repo afterwards.
  For local Antigravity without them, check only the `git config --global` signing settings
  above and skip the test commit.

  ```bash
  SSH_AUTH_SOCK=/nonexistent SSH_ASKPASS_REQUIRE=force SSH_ASKPASS="<path to false>" \
    git commit --allow-empty -m test </dev/null
  ```

  An error about the passphrase or the agent is the right result. A timeout is wrong. If the
  commit succeeds, the key has no passphrase, or the agent was still reached: say so.

## Report

One line per check: OK, or what is wrong and the exact change you suggest. If something can be
fixed, ask once for all fixes. After fixing, run the affected checks again and report the
result. If everything is OK, say so and stop.
