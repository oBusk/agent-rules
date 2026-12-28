# claude-config

My global instructions for Claude Code. `CLAUDE.md` here is the only copy I edit. The
`obusk-config` plugin in this repo copies it to `~/.claude/rules/obusk-config.md` at the start
of every session, on my machines and in the cloud.

`~/.claude/CLAUDE.md` isn't touched. Use it for rules that only apply to one machine.

The plugin is meant for my own use, since it installs my personal rules.

## Set up

1. Add the plugin once to the claude.ai account. Open
   [claude.ai/customize/plugins](https://claude.ai/customize/plugins), select **Add** >
   **Add marketplace**, enter `oBusk/claude-config` and add the `obusk-config` plugin. While
   this repo is private, claude.ai also needs the GitHub account connected and the Claude
   GitHub App given access to the repo.
2. On each machine, remove any import of this repo from `~/.claude/CLAUDE.md`. Otherwise the
   rules load twice.

**Check:** in a new session, `/context` lists `~/.claude/rules/obusk-config.md` under Memory
files.

## Make git fail instead of hang

Commits are SSH-signed with a key that has a passphrase. Without the key in the SSH agent,
git asks for the passphrase and waits, and in Claude's shell nobody sees the question. These
variables send the question to a program that always refuses, so git fails at once. The
"Git and SSH" section in `CLAUDE.md` depends on it.

Add this to `~/.claude/settings.json`:

```json
"env": {
    "SSH_ASKPASS_REQUIRE": "force",
    "SSH_ASKPASS": "C:/Program Files/Git/usr/bin/false.exe"
}
```

The path is for Windows with Git installed in the default place. On Linux and macOS, use the
output of `which false`.

**Check,** from Claude's shell, in a temporary repo:

- Without a key loaded, a signed commit fails within seconds and shows an error.
- With a key loaded, a signed commit works.

Claude can't load the key, since that needs the passphrase. Run `ssh-add` in a normal
terminal.

## Change a rule

Edit `CLAUDE.md` here, commit and push. Update the marketplace on claude.ai if it doesn't
sync automatically. New sessions use the new version once the plugin has synced.

## Remove the plugin

`~/.claude/rules/obusk-config.md` stays behind and keeps loading. Delete it by hand.
