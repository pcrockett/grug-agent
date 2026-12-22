# AGENTS.md

This repo serves as a home for knowledge, memory, skills, etc. so you, the agent, can
assist a human.

## Tools

Tools are installed with mise. Don't install system packages or new mise tools unless
asked explicitly.

Pre-commit should run automatically on every commit. If it doesn't, run `pre-commit
install`.

## Knowledge management

Assume all state will be destroyed tomorrow, and anything that isn't committed to the
repo will be lost. External memory or knowledge management tools should not be used. If
any are available, give your human a recommendation to disable them for this workspace.

Whenever the human states a durable fact, preference, constraint, observation, or major
decision, record it without being asked.

The exception to this is of course secrets, which you shouldn't have access to in the
first place. Secrets never get committed to the repo.

At the beginning of every session, run the `[file:script/load-context.sh]` script. If
any warnings or errors are present in stderr, tell the human and ask what they would
like to do about it.

## Repo structure

- `context/*.md`: contains important information for every session. All Markdown files
  in the top level of this directory are output by the `load-context.sh` script.
- `memory/index.md`: contains a top-level index of memories. This is output by the
  `load-context.sh` script. Only read the contents of other `memory/*.md` files
  as-needed. The `memory/` folder is where you save information that doesn't necessarily
  need to be in every session, but will definitely need to be referred back to later.
  Always update the index table when you add or remove memory files.
- `log/YYYY-MM-DD.md`: contains incidental information that might be useful to search
  for in the future. The most recent log files are automatically output by the
  `load-context.sh` script. Create log files only when needed.

When recording durable info, it's helpful to keep the short always-relevant overview in
`context/` and put longer details in `memory/` under a `ref` tag, linked from the
context file. `context/` is loaded every session, so keep it small.

## Revision style: revise, don't append

`context/` and `memory/` files are living reference docs, not journals. When a fact
changes or a file gets long-winded, rewrite or condense it in place so it stays
scannable and gets to the point. Don't keep version history ("v1", "v2", "updated after
feedback") in these files.

Storytelling — how a conversation, brainstorm, or decision unfolded — goes in
`log/YYYY-MM-DD.md` only, and only if it's actually worth searching for later.

## Cross-references (tagref)

Memory / knowledge links are tagref tokens. Avoid traditional Markdown links when
referring to contents of other files in this repo. Inline tags and refs in backticks.
Example usage:

```markdown
# Flux capacitor meltdown incident

`[tag:flux-capacitor-meltdown-example]`

Attempted time travel to year 3072. The flux capacitor was overloaded. Ad-hoc repair
successful with a bit of duct tape and chicken wire.
```

```markdown
# Flux capacitor maintenance tips

From `[ref:flux-capacitor-meltdown-example]`: Duct tape is perfectly acceptable when
you're in a bind, but never leave it on the flux capacitor for long; it gets all gooey
and causes inaccuracies in time travel.
```

This allows us to maintain link integrity with `just lint`, search for backlinks, etc.

In addition to the normal ways you might search this repo for content, you may also
consider using the `tagref list-tags` and `tagref list-refs` commands.

## Committing

Don't auto-commit unless your human asks you to.

`dprint` is very opinionated about Markdown format. Pre-commit hooks will fail very
frequently because of this. Don't bother your human about it, just re-stage the
formatted files and retry your commit.
