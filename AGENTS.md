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

## Repo structure

- `context/*.md`: contains important information for every session. Read all files here
  at the start of every session. If `context/` starts to use more than 5% of your
  context window, suggest moving things into `memory/`.
- `memory/index.md`: contains a top-level index of memories. Read this every session.
  Only read the contents of other `memory/` files as-needed. The `memory/` folder is
  where you save information that doesn't necessarily need to be in every session, but
  will definitely need to be referred back to later.
- `log/YYYY-MM-DD.md`: contains incidental information that might be useful to search
  for in the future. The only log file that should be loaded automatically is today's
  log file, if it exists. Create log files only when needed.

## Cross-references (tagref)

Memory / knowledge links are tagref tokens. Inline tags and refs in backticks. Example
usage:

```markdown
# Flux capacitor meltdown incident

`[tag:flux-capacitor-meltdown-incident]`

Attempted time travel to year 3072. The flux capacitor was overloaded. Ad-hoc repair
successful with a bit of duct tape and chicken wire.
```

```markdown
# Flux capacitor maintenance tips

From `[ref:flux-capacitor-meltdown-incident]`: Duct tape is perfectly acceptable when
you're in a bind, but never leave it on the flux capacitor for long; it gets all gooey
and causes inaccuracies in time travel.
```

This allows us to maintain link integrity with `just lint`, search for backlinks, etc.
