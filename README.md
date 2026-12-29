# claude-config

My global instructions for Claude Code. `obusk-config.md` here is the only copy I edit. The
`obusk-config` plugin in this repo copies it to `~/.claude/rules/obusk-config.md` at the start
of every session, on my machines and in the cloud.

`~/.claude/CLAUDE.md` isn't touched. Use it for rules that only apply to one machine.

**Don't install this plugin unless you're me.** It writes my personal rules to your
`~/.claude/rules/` at the start of every session, including any changes I push later. Among
other things, they tell Claude to push without asking in cloud sessions, and to skip commit
signing when no SSH key is loaded. If you like some of the rules, copy those parts into your
own `~/.claude/CLAUDE.md` instead.

## Set up

1. Add the plugin once to the claude.ai account. Open
   [claude.ai/customize/plugins](https://claude.ai/customize/plugins), select **Add** >
   **Add marketplace**, enter `oBusk/claude-config` and add the `obusk-config` plugin.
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

## License

[MIT-0](LICENSE). Copy, change and reuse anything here, no attribution needed.
