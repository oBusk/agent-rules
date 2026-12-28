# claude-config

My global instructions for Claude Code. `CLAUDE.md` here is the only copy of the shared
rules. Each machine imports it, and adds what only applies to that machine. Cloud sessions
get a copy from the plugin in this repo.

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

## Set up cloud sessions

Cloud sessions can't read `~/.claude` on my machines. The `global-instructions` plugin has a
`SessionStart` hook that copies `CLAUDE.md` to `~/.claude/CLAUDE.md` in the cloud, unless
that file already exists. Local machines keep using the import: the hook does nothing there.

The plugin is meant for my own use, since it installs my personal rules.

Add it once to the claude.ai account:

1. Open [claude.ai/customize/plugins](https://claude.ai/customize/plugins) and select
   **Add** > **Add marketplace**.
2. Enter `oBusk/claude-config` and add the `global-instructions` plugin. While this repo is
   private, claude.ai also needs the GitHub account connected and the Claude GitHub App given
   access to the repo.

**Check:** in a new cloud session, `/context` lists `~/.claude/CLAUDE.md` under Memory files.

## Change a rule

Edit `CLAUDE.md` here, commit and push. Run `git pull` on the other machines. For
cloud sessions, update the marketplace on claude.ai if it doesn't sync automatically. New
sessions use the new version.
