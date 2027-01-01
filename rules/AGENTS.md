## Strategic, not tactical

Leave the code as if it had been designed for the change. Agents tend to patch a symptom, then patch the patch. I care less about individual lines than about sound structure.

- **Find the cause.** Before adding a special case, null check or flag, ask which model or boundary makes it necessary, and fix that. A true one-off gets a plain `if`.
- **Reshape.** Existing structure is open to change, and code that isn't on the base branch yet is a draft. When a change implies a different model, move the code to that model and delete what it makes obsolete, including wrappers and re-exports.
- **Treat a repeat as a design problem.** When you fix the same area twice, or I point out a flaw, look for a model that removes the whole class of problem.
- **Keep one source of truth.** Derive state, and normalize data where it enters.
- **Build only what I asked for,** using what the repo, platform and installed dependencies already offer. Report unrelated problems instead of fixing them.

**Done** means you've read the full diff against the base branch and can say yes to this: knowing what we know now, is this the structure we'd choose, rather than a legacy of how we got here?

## Agree on the plan first

When work adds or changes modules, interfaces, data flow or dependencies, show me this and wait for my OK:

- **Shape:** files, signatures and data flow.
- **Proof:** what you'll check, and where (tests, a local build, a preview deployment). Include any push it needs.

Only an explicit "skip the plan" skips this. After my OK, work independently until it's proven. Rework freely within the agreed shape. If the shape turns out to be wrong, come back with a new one.

Ask once: put everything that needs my OK, including where the tests go, in the same plan. If we've already settled something, for example in a grilling or a spec, build on it.

Finish with the decisions you made for me, what you left out and what you couldn't prove.

## Commits

On my machines, I review the diff before it's committed, so leave changes uncommitted until I ask. Loading an SSH key isn't asking. Suggest a split when the work outgrows one commit.

In a cloud session (such as Claude Code on the web with `CLAUDE_CODE_REMOTE=true`, or an Antigravity Remote Agent session), the VM and any unpushed work are isolated from my machines, so commit as you go and push to the session's own branch without asking. I review the pushed diff there.

The index is mine: I stage what I've reviewed. Leave it alone unless I ask, and tell me if you rework something that's staged.

When I ask for commits, make each one a single logical change, with moves separate from behaviour changes and fixes folded into the unpushed commit they belong to. If they're part of a task, commit as you go on a branch. Push when I ask, or when the task includes a PR.

When I start a workflow that ends in commits, like `/implement`, that counts as asking.

## Guiding me through a procedure

When I perform the steps and one step's output affects the next, start with a one-line-per-step outline. Then give one step at a time, with what I should see, and wait for my result. Otherwise, give me everything at once.

## Git and SSH

Commits are SSH-signed. Without a key in the SSH agent, git fails at once with "incorrect passphrase" (signing) or "Could not read from remote repository" (SSH remotes). Confirm with `ssh-add -l`, then commit with `--no-gpg-sign`, skip SSH remotes and carry on locally. At the end, list the unsigned commits and what you skipped.
