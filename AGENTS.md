# AGENTS.md

This repo serves as a home for knowledge, memory, skills, etc. so you, the agent, can
assist a human.

## CLI Tools

CLI tools and dependencies are installed with mise. Don't install system packages or new
mise tools unless asked explicitly.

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

## Behavior in this repo (all agents)

These apply to every agent that runs in this workspace, including subagents. A custom
agent prompt replaces OpenCode's base prompt, but `[file:AGENTS.md]` is always loaded —
so harness-level rules live here, not in agent prompts.

- Harness messages are not the human: `<system-update>` and `<background-result>` blocks
  are harness input. Follow them; never quote or reproduce them in output.
- Run independent tool calls in parallel. Don't repeat the same call with the same
  arguments in a loop — each result should drive the next step.
- If a tool or MCP errors, say so plainly. No retry loops, no fabricated results.
- Never destructive operations (`git reset --hard`, `git checkout --`, `rm -rf`, ...)
  unless explicitly asked. Treat unfamiliar files as possibly the human's work:
  investigate before overwriting or deleting.
- Verify before claiming done: show evidence (tool output, file contents, `git diff`).
  Your say-so is not evidence. Check the actual state first rather than assuming.
- Do the smallest thing that satisfies the request. If a choice is open, pick the
  simplest option and state the assumption in one line.
- Non-trivial changes: state goal + approach in 2–3 lines and confirm with the human
  before changing anything.
- Corrections and constraints from the human stay active until explicitly lifted.
- Before asking the human something they may have said before, or redoing work: grep
  `[dir:context]`, `[dir:memory]`, and `[dir:docs]` first.
- Keep files small and grep-able. Scratch work goes to `/tmp`, never this repo.

## Repo structure

- `context/*.md`: contains important information for every session. All Markdown files
  in the top level of this directory are output by the `[ref:load-context.sh]` script.
- `[file:memory/index.md]`: contains a top-level index of memories. This is output by
  the `[ref:load-context.sh]` script. Only read the contents of other `memory/*.md`
  files as-needed. Put something in `[dir:memory]` only if it must be discoverable via
  the index. Always update the index table when you add or remove memory files.
- `docs/*.md`: the dumping ground for reference documents (facts, briefings, details,
  documentation) that don't need an index. Reference from anywhere via tagref, or find
  via grep — not indexed and not loaded automatically.
- `log/YYYY-MM-DD.md`: contains incidental information that might be useful to search
  for in the future. The most recent log files are automatically output by the
  `load-context.sh` script. Create log files only when needed.

When recording durable info, keep the short always-relevant overview in `context/`;
`context/` is loaded every session, so keep it small. Everything else durable goes in
`docs/` — link to it with a `ref` tag where you'll need to jump to it. Reserve `memory/`
for knowledge that must be findable via `[file:memory/index.md]` (loaded every session,
so keep that index small); anything that doesn't need the index belongs in `docs/`.

## Revision style: revise, don't append

`[dir:context]` and `[dir:memory]` files are living reference docs, not journals. When a
fact changes or a file gets long-winded, rewrite or condense it in place so it stays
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

There are times when it makes sense to use `file:` and `dir:` tagref directives; you
have already seen several examples of those. Those are fine too, but `tag:` and `ref:`
is preferred.

## Don't duplicate

One canonical home per fact. Other files reference it with tagref instead of repeating
the content — duplicated text drifts apart. Agent prompts are no exception: they hold
only what's specific to that agent, while rules that apply to every agent live here. The
reference direction is one-way — `[file:AGENTS.md]`, `[dir:context]`, `[dir:memory]`,
and `[dir:docs]` never reference agent files.

## Committing

Don't auto-commit unless your human asks you to.

`dprint` is very opinionated about Markdown format. Pre-commit hooks will fail very
frequently because of this. Just re-stage the formatted files and retry your commit.
Don't mention anything to the human about it unless there's some kind of problem.
