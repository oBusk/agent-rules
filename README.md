# claude-config

My global agent instructions for Claude Code and Google Antigravity. `rules/AGENTS.md` here is
the only copy I edit.

- **Claude Code:** the `obusk-config` plugin copies `rules/AGENTS.md` to
  `~/.claude/rules/obusk-config.md` at the start of every session, on my machines and in the
  cloud. `~/.claude/CLAUDE.md` isn't touched — use it for rules that only apply to one machine.
- **Antigravity:** the `obusk-config` plugin loads `rules/AGENTS.md` natively as an always-on
  rule. `~/.gemini/AGENTS.md` isn't touched — use it for rules that only apply to one machine.
  Antigravity ignores `hooks/hooks.json` (it only loads a root `hooks.json`), so Claude's copy
  hook doesn't run there.

**Don't install this plugin unless you're me.** It loads my personal rules into every session,
including any changes I push later. Among other things, they tell the agent to push without
asking in cloud sessions, and to skip commit signing when no SSH key is loaded. If you like
some of the rules, copy those parts into your own `~/.claude/CLAUDE.md` or
`~/.gemini/AGENTS.md` instead.

## Set up

### Claude Code

1. Add the plugin once to the claude.ai account. Open
   [claude.ai/customize/plugins](https://claude.ai/customize/plugins), select **Add** >
   **Add marketplace**, enter `oBusk/claude-config` and add the `obusk-config` plugin.
2. On each machine, start a new session and run `/obusk-config:setup`. It checks that the
   rules are installed and load only once, and that git fails instead of hanging when no SSH
   key is loaded. It asks before it changes anything.

**Check:** in a new session, `/context` lists `~/.claude/rules/obusk-config.md` under Memory
files.

### Antigravity

#### Local (App, CLI, IDE)

Install from GitHub (re-run to update):

```bash
agy plugin install https://github.com/oBusk/claude-config
```

Or clone the repository and register it in `~/.gemini/config/plugins.json` so `git pull`
applies rule changes on the next turn without reinstalling:

```json
{
  "entries": [{ "path": "~/path/to/claude-config" }]
}
```

Then run `/setup` to verify the rules load only once and check git signing and `SSH_ASKPASS`
settings.

#### Cloud (Remote Agents)

Remote Agents don't support custom GitHub plugins or account-global rule files yet. To load
these rules in a remote project, add this to **Project Settings → Environment → Setup script**
(requires the GitHub plugin to be connected):

```bash
mkdir -p ~/.gemini
gh api repos/oBusk/claude-config/contents/rules/AGENTS.md --jq .content | base64 -d > ~/.gemini/AGENTS.md
```

Alternatively, use **Remote Control** instead of Remote Agents to drive your local Antigravity
setup (with all local plugins, rules, and SSH settings) from web or mobile.

## Change a rule

Edit `rules/AGENTS.md` here, commit and push.

- **Claude Code:** update the marketplace on claude.ai if it doesn't sync automatically. New
  sessions use the new version once the plugin has synced.
- **Antigravity:** `git pull` (if registered via `plugins.json`), re-run
  `agy plugin install https://github.com/oBusk/claude-config`, or start a new Remote Agent
  session using the setup script above.

## Remove the plugin

- **Claude Code:** `~/.claude/rules/obusk-config.md` stays behind and keeps loading. Delete it
  by hand.
- **Antigravity:** run `agy plugin uninstall obusk-config` or remove the entry from
  `~/.gemini/config/plugins.json`; nothing is left behind.

## License

[MIT-0](LICENSE). Copy, change and reuse anything here, no attribution needed.
