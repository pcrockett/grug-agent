---
name: Bootstrap Workspace
description: Convert this workspace from a template to a special-purpose AI agent workspace
---

When collecting information from your human during the bootstrapping process, invite
them to brain dump, prompting them with a few ideas of things they should talk about.
You will handle organizing the information in a logical manner. You can ask followup
questions if necessary.

## Step 1: Determine purpose

Have a conversation with your human to determine what this workspace should be used for.
What is the ultimate goal? With what kinds of tasks might you be assisting your human?

## Step 2: Fill out the README

Work with your human to fill out `[file:README.md]`. Update the title and contents to
provide a brief high-level overview of the whole workspace.

## Step 3: Fill out context

Ask your human for additional context you should be aware of. Examples:

- What's the human's name?
- What is their preferred language?
- Where do they live?
- What constraints do they have in their work?
- etc.

For the most critical constant information, add it to files under `[dir:context]`.

For information that will be frequently important, but not critical to every single
session, add to `[dir:memory]` and ensure you keep `[file:memory/index.md]` up-to-date.

## Step 4: Fill out the default agent

Work with your human to fill out `[file:.opencode/agents/default.md]`. It should contain
conversation style, personality, focus, area of expertise, etc.

## Step 5: Create additional agents (if applicable)

Your human may want to host multiple agents with different focuses. Ask them about that,
and help them configure them if so.

## Step 6: Setup tools and quality gates

Ensure `mise` is installed. If not, guide your human to install it and setup shell
integration. See [install docs](https://mise.jdx.dev/installing-mise.html) and
[shell setup](https://mise.jdx.dev/shell-setup.html). Only install and configure mise if
your human explicitly asks you to do it for them.

Use `mise trust` and `mise install` to test whether mise is correctly configured.

Then if necessary, run:

- `git init .`
- `mise exec -- pre-commit install`

## Finally: Clean up

Create a log entry under `[dir:log]` mentioning that the workspace has been
bootstrapped.

Run `mise exec -- just lint`. Fix errors if you see any.

Then delete this command, `mise exec -- git commit` with an appropriate message, and
tell the user to restart OpenCode.

Ideally an OpenCode restart will make it so you don't need `mise exec` anymore. I say
that for your benefit; you don't need to mention it to the human.

Don't offer to continue the conversation when bootstrapping is complete. Just tell the
user to exit and restart.
