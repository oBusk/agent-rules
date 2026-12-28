# claude-config

My global instructions for Claude Code. `obusk-config.md` here is the only copy I edit. The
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
2. On each machine, start a new session and run `/obusk-config:setup`. It checks that the
   rules are installed and load only once, and that git fails instead of hanging when no SSH
   key is loaded. It asks before it changes anything.

**Check:** in a new session, `/context` lists `~/.claude/rules/obusk-config.md` under Memory
files.

## Change a rule

Edit `obusk-config.md` here, commit and push. Update the marketplace on claude.ai if it
doesn't sync automatically. New sessions use the new version once the plugin has synced.

## Remove the plugin

`~/.claude/rules/obusk-config.md` stays behind and keeps loading. Delete it by hand.
