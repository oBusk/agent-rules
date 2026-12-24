# claude-config

My global instructions for Claude Code. `CLAUDE.md` here is the only copy of the shared
rules. Each machine imports it, and adds what only applies to that machine.

## Set up a machine

Claude can do this: open the repo and say "set up this machine". Back up any file in
`~/.claude` before changing it.

### 1. Import the rules

`~/.claude/CLAUDE.md` should contain this line, with the absolute path to this repo:

```markdown
@Z:/Source/oBusk/claude-config/CLAUDE.md
```

If the file already has rules, compare them with `CLAUDE.md` here first. Move what should
apply everywhere into this repo, and keep the rest below the import, under
`## This machine`.

**Check:** a new session, started in another folder, can quote a rule from `CLAUDE.md`
without reading any files.

### 2. Make git fail instead of hang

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

Edit `CLAUDE.md` here, commit and push. Run `git pull` on the other machines. New sessions
use the new version.
