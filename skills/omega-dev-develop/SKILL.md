---
name: omega-dev-develop
description: Use when the user wants a written plan carried out — build it, develop it, implement the tasks — or when a Dev Subagent's job message says to follow omega-dev-develop.
---

Announce: "I will read `Notes/Skills/omega-dev-develop` first before doing anything."

**Parent skill: `omega-dev-coordinate`.** If you have not invoked `omega-dev-coordinate` yet, invoke
it first — it says who does what in development work — then come back here.
A Dev Subagent skips that line and goes straight to its part below.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`. If that page tells you to follow another skill, file or command instead, read that and do what it says before anything below: it replaces this skill's method.

# Development Develop

A plan is carried out one task at a time, each by its own Dev Subagent, in order. You do none of the
work yourself.

## Children

- **`omega-dev-develop-surface`** — a task's reply is not clean.

## Coordinator

Your session goal is the Development Goal: Read it with `agent_goal` and your own `session_id` (your system prompt carries the line `This session's id is` followed by your session id); when its `text` is empty, set it now as `omega-dev-coordinate` "The session goal" says, before any other step. If the goal you read is still the Revise Goal, replace it with the Development Goal (`omega-dev-coordinate` "The session goal", step 3).

1. The plan's Plans Index row must have Status `planned` or `developing`. Set it to `developing`.
   Get the Dev Machine (`omega-dev-coordinate` §1).
2. For each task, in order: first read it for a service it needs that an earlier task started (a
   database, an engine, a server). Each task runs in a new container, so that service is gone: the
   task must start it itself as its step 0. When it does not, do not dispatch it; give it to
   `omega-dev-develop-surface` as a `FIND`. Then dispatch a Dev Subagent with part "Task": the plan path, the task
   number, the repository URL, base branch and branch from the plan's row, and the clone directory
   `<Repos>/<repository name>`, and every constraint the user stated for this work, quoted word
   for word (for example "don't push"). Report: the commit hash and subject, each Verify line of
   the task as ONE line (the command, pass or fail, and the last line of its output), each failing test with whether the plan
   names it as already failing, the first line of `git status -sb` after the commit (and the push,
   when there is one), the `created:` and `removed:` lines, and the number of the plan's last task. When the task you dispatched is
   that last task, go to step 4.
3. A reply is **clean** when it reports the task done with its commit, reports no error, every
   Verify line it reports passed, its `created:` and `removed:` lines name the same things, and it meets the user's own constraints: the branch is pushed
   unless the user said not to push, and a failing test the reply says the plan or the user named
   as already failing is not a failure (`omega-dev-coordinate` §4). Tell the user one line and
   dispatch the next task. Anything else → `omega-dev-develop-surface` before you do anything
   else.
4. After the last task, dispatch a Dev Subagent with part "Done check": the plan path and the clone
   directory. Report: each Definition of Done item with its command's output and pass or fail.
5. All pass → set Status `done`. Tell the user the branch and its commits, whether it is pushed, and end with this
   sentence: "Merging it is yours; I don't merge." Any fail → tell the user which. In both cases, when the plan has a plan-only devcontainer, delete it
   as `omega-dev-coordinate` ("Plan-only devcontainer", item 4) says; then stop.

## Dev Subagent — part "Task"

1. Read the plan: its Rules, and the task the job names. If that task already has a `Done:` line,
   change nothing and reply with that line.
2. Sign in and clone exactly as `omega-repo-work` steps 1 and 2 say, with the Repos directory as
   the place the clone goes (`cd <Repos>`). Run only the setup and the check from
   `qo page read "Public/OAuth/devcontainer-git" --app-id 3b12bbed-213d-4945-a7e7-078f47c90ced`;
   installing the OAuth Client and getting a sign-in link are the Coordinator's. If the check fails
   — an error type such as `oauth/NotConnected`, or no OAuth Client in the workspace — stop and
   reply with the exact error.
3. Do the task as `omega-repo-work` steps 3 to 7 say, with the plan as the job's notes: the branch
   from the job, the commit identity (the plan gives none, so it comes from your GitHub sign-in),
   the repo's own docs first, then the task's steps, running each Verify. Add the files the task
   names. Commit with the task's commit message and push the branch — unless the job quotes the
   user saying not to push: then commit only, and say in the reply that the branch is not pushed.
   Follow every other constraint the job quotes. Skip step 8 unless the task asks for a build.
4. The plan file lives on the Dev Volume, outside the clone. Under the task in it, add one line:
   `Done: <git log -1 --format='%h %s'> — <first line of git status -sb> — clone <clone directory>`.
   This is the record `omega-repo-work` step 9 asks for.
5. **Remove what the task created.** Keep a list of what the task creates that the plan does not say to keep (a workspace, a cron, a
   devcontainer block, a test app, and the clone itself): write one line `created:` followed by the names, or `none`, as
   you create each thing. At the end delete only the names on that line (a workspace:
   `qo app delete ID --confirm-name NAME`; a cron: `qo cron delete PAGE-PATH NAME`; a devcontainer
   block: `block_devcontainer_delete`; the clone: `rm -rf <clone directory>` once every task that
   needs it has committed, because the branch is the record and the clone is only a working copy —
   unless the branch was never pushed, because the job quoted the user saying not to push: then the
   clone holds the only copy of the commits, so name it kept in `created:` and say in the reply that
   it is kept because the branch is unpushed),
   read the list again to see each is gone, and write one line
   `removed:` followed by the names. Both lines go in the reply. A thing that cannot be deleted — a
   session record, a built devcontainer image — is named in `created:` and in the reply as kept, and
   its absence from `removed:` is correct.
6. Reply with the Report the job asks for, listing each Verify line you ran as ONE line (the command,
   pass or fail, and the last line of its output), in at most 30 lines. If you stopped, the reply says where and gives the exact
   error.

## Dev Subagent — part "Done check"

Run every Definition of Done command in the clone, in order, and reply with each item, the command's
output and pass or fail. Change nothing.

## Credential boundary

Follow the `omega-llm-login` skill's "Credential boundary": a Claude login lives only in the Account's `LlmLogin` row, and you scan what you touched for a leaked login before finishing.
