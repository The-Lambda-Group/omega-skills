---
name: omega-installing-software
description: Use when a task needs a program, library, or tool that is not installed in your own sandbox (a `command not found`, a missing interpreter or library), or when the user asks you to install software. You cannot install into your own container — software is installed by building a devcontainer that has it and handing the work to a worker agent that runs in that container. Covers checking your notes for a container you already built, building one, creating its worker, sending it a job, waiting for the answer, and recording the container in your notes so a later session reuses it.
---

Announce: "I will read `Notes/Skills/omega-installing-software` first before doing anything."

**Parent skill: `omega-navigation`.** If you have not invoked `omega-navigation` yet, invoke it
first — it establishes how to find your bearings in a workspace — then come back here.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`.

# Installing Software

## The model

You run in a sandbox built from a fixed image. You are not root, and the image of your own
container cannot change while you are in it. So you never install software into yourself.

Software is installed by **building a container** and **running the work in it**:

1. A **devcontainer** block describes a container image: the base image plus the packages you add
   (`omega-devcontainers` covers the spec and the build).
2. A **worker** is a service account whose sessions are bound to that devcontainer. When you open a
   session on the worker with the devcontainer, the worker's agent runs inside a container with
   your software installed. You send it the job; it runs the software and replies.
3. Your **notes** record which containers exist, what is in each, and which worker runs it, so any
   later session reuses them instead of building again.

Everything lives under your **working root**: the workspace root, or the folder the user told you
to work in. Below, `<root>` means that folder, `<name>` the short name you give a container, and
`<package>` a package the job needs.

Your working root is a folder of OmegaAI pages, not a directory on disk. Nothing you or a worker
runs writes files into it: a worker's files stay in the worker's container, and what you want to
keep goes into your notes as text.

This skill is the complete recipe. Read and create only under your working root — do not open
other folders to look for examples. Use only the steps below. Add no `mounts` or volumes of your
own: a job whose results come back as text in the worker's reply needs neither. A container you
reuse may already mount a volume; keep its `mounts` exactly as they are.

## 1. Check your notes first

Read your Home workspace's `Notes/README` — your memory — and then `<root>/Notes/README`, the index
of this workspace's notes, and open the pages they link that could be about installed software. A container entry names its devcontainer block, what it installs, and
its worker.

- **A container already has the software:** read its devcontainer with `block_devcontainer_get`.
  If `build-status` is `ready`, skip to step 4 and reuse its worker.
- **A container exists but lacks a package you need:** add the package to its `features` (step 2's
  write, with the full new spec — its existing `features` and `mounts` plus the new package) and wait
  for `ready` again. Its worker stays the same.
- **A container's volume is too small for the job:** grow it (`omega-devcontainers`, "Volumes")
  before you open the worker's session; it grows when the worker's container starts.
- **No container has it:** continue with step 2.

## 2. Build the container

Say what you are doing in one sentence: what is missing, that you are building a container with
it, and that this takes a few minutes. If the user only asked a question, answer it and do not
build.

1. Work out which packages provide what the job needs. The base image is Debian-based: system
   programs come from `apt`, Python libraries from `pip` (add `python3-pip` to `apt`), and anything
   else from `run` shell steps.
2. `block_devcontainer_create` with `page` = `<root>/Resources/Containers` and `name` = `<name>`.
   Create the pages `<root>/Resources` and `<root>/Resources/Containers` first with `add_page` if
   they do not exist.
3. `write_data` on `<root>/Resources/Containers@<name>` with the patch
   `{"devcontainer-json": "{\"features\":{\"apt\":[\"<package>\"]}}"}` — the value is a JSON
   **string**; list every package the job needs.
4. Every 30 seconds (`sleep 30` in bash between reads), read `block_devcontainer_get` on the same
   path until `build-status` is `ready` or `failed`. A build takes from under a minute to about ten.
   On `failed`, stop and tell the user the `build-error`.
4.1. Before any worker is created or messaged, reboot onto the new image: run `qo block devcontainer rebuild PATH`, poll `qo block devcontainer get PATH` until `build-status` is `ready`, then run `qo block devcontainer reboot DEVCONTAINER_ID`. A worker on the same Devcontainer is also rebooted: a Reboot restarts every pod on the Devcontainer.

## 2.5 Or run it as a Run (no worker)

If the job is one program, or the same program many times, and needs no thinking, skip the worker: put the program in the image and follow `omega-pod-runs`. Use a worker (section 3) only when an agent has to read, decide or write.

## 3. Create the worker

`block_service_account_create` with `page` = `<root>/Resources/Containers` and
`name` = `<name>-worker`. One worker per container.

## 4. Send the worker the job

1. `block_service_account_create_session` with exactly two arguments besides `app_id`:
   `block_path` = `<root>/Resources/Containers@<name>-worker` and `devcontainer` =
   `<root>/Resources/Containers@<name>`. Leave `model` and `sandbox` out — the tools already point
   at the right agent service and model. The result carries the new `sessionId`. Below, `<app_id>` is the same `app_id` you passed to
   `block_service_account_create_session`, and `<session_id>` the `session_id` it returned (the
   result's `sessionId`). Only open the
   session once `build-status` is `ready` — before that the worker would start without your
   software.

   The first session on a new or rebuilt container can take ten minutes or more: its machine may
   still be starting, and the image is pulled the first time. If `block_service_account_create_session`
   times out, do not try another way. Wait (`sleep 300` in one bash call), then run this in bash:

   ```bash
   qo block service-account list-sessions "<root>/Resources/Containers@<name>-worker" --app-id <app_id> --limit 1 --json --host "${OMEGA_URL:-https://db.queryomega.com}"
   ```

   If it lists a session, use that one; otherwise call `block_service_account_create_session` once more. If that times out too, stop and
   tell the user.
2. If the session already has messages, first read its newest message with
   `qo block service-account get-messages "ROOT/Resources/Containers@NAME-worker" SESSION_ID --app-id APP_ID --limit 1 --json --host "${OMEGA_URL:-https://db.queryomega.com}" --base-url "${AGENT_URL:-https://agent.cloud.queryomega.com}"`
   and write down the `info.id` of the last message in `data.result[0].messages` (or `none` if `messages` is empty; if the output is
   an error instead of `messages`, use MCP `block_service_account_get_messages` with `limit` 1 and write down `info.id`).

   Then `block_service_account_send_message` with `block_path`, `session_id`, `async: true`, and a
   `message` that is the whole job. Start the message with these two sentences, word for word,
   then the job:

   > You are a worker running in a container built for this job. Do not use Omega tools and do
   > not orient yourself in the workspace — use your shell, do the job below, and reply with the
   > results.

   Then say what to run, where to write files, and exactly what to report back — the measured
   values and the key lines of command output, not a summary, in at most 30 lines (no file
   contents, and no command output beyond a command's last 20 lines). If the job will run longer
   than ten minutes, add:
   `This job takes a long time: follow your omega-long-running-work skill.`
3. Wait for the answer with `qo session wait`, whatever the job's length. It returns as soon as the worker has finished its turns, so a reply that takes ten seconds is read after ten seconds. Each round is ONE bash call with
   `timeout` `400000`, using the worker block path, session id and app id of steps 4.1 and 4.2 and the `info.id` you wrote down in step 4.2 (leave out `--after-id INFO_ID` when you wrote down `none`):

   `qo session wait SESSION_ID --service-account "ROOT/Resources/Containers@NAME-worker" --app-id APP_ID --after-id INFO_ID --timeout 300 --json --host "${OMEGA_URL:-https://db.queryomega.com}" --base-url "${AGENT_URL:-https://agent.cloud.queryomega.com}"`

   The answer is `data.state`, `data.message` and `data.text`: a state, a sentence that explains it, and the worker's last reply. Every state exits 0, so read `data.state` and do what this list says:
   - `done` — the worker has finished and is idle. `data.text` is its answer.
   - `error` — the worker's turn failed (`data.reason` says how). Tell the user `data.reason` and `data.text` exactly, and stop. `after-id-not-found` means INFO_ID is not a message of this session: read the newest message again (step 4.2) and wait again.
   - `not-started` — the worker has not begun your message. Do the next round. `not-started` in 3 rounds in a row (about 15 minutes) → tell the user the session id and that the job did not start, and stop.
   - `busy` — the worker is still working. This is this wait's own 300 second timeout, which is deliberate and not an error: the worker is not broken and nothing failed. Do not re-send the job and do not open a new session. A message you do send to a busy session is queued and runs after its turn, never refused, so a re-sent job runs twice. `data.activity` is what it is doing now (the newest part's tool name plus its status, or the first 200 characters of its text); when that says something new, write the user one line from it. Then the next round, the same command. If `data.activity` is the same for 12 rounds in a row (one hour) and the job message did not carry the omega-long-running-work sentence, tell the user the session id and what it is doing, and stop. If it did carry it, the limit is 36 rounds (three hours). Keep your turn open until `done`, `error` or one of the stops above.
   - `interrupted` — the worker's turn was cut off (the service was restarted, a node was lost). Stop the rounds and follow `omega-interrupted-turn`.
   - `needs-input` — the worker asked a question and nothing answers it. Tell the user what it asked (`data.activity`), and stop.

   **An error instead of `data`** (not logged in, a network error, anything else): the shell read did not work. Read THAT round immediately with `block_service_account_get_messages` with
   `limit` 1 and nothing else (no `skip`, no `sort`, no `before`, no `include_reasoning`). Its newest message is read with these rules: DONE — `info.role` is `assistant`, `info.time.completed` is set and `info.finish` is `stop` (its `text` parts, joined, are the answer); ERROR — `info.error` is set, or `info.finish` is set and is neither `stop` nor `tool-calls`; anything else is WORKING. If that read fails too, tell the user its error exactly and stop. The NEXT round is again the full `qo session wait` call.

   If what the worker is doing now is the same for 3 rounds in a row, make ONE extra shell call after that round: `qo block service-account get-messages "ROOT/Resources/Containers@NAME-worker" SESSION_ID --app-id APP_ID --limit 5 --json --host "${OMEGA_URL:-https://db.queryomega.com}" --base-url "${AGENT_URL:-https://agent.cloud.queryomega.com}"` (never MCP `limit`
   above 1, never more than 5 messages, never the whole transcript), read what each message was
   doing, and go on. Do this at most once per job. With `--limit 5` the LAST message in `data.result[0].messages`
   is the newest.
   Send the worker nothing while it works. Until it is DONE, everything in its messages is work
   in progress: a failed command in one of them (a `git fetch` before it has signed in, a test it
   is still fixing) is the worker's to handle, not your answer. Never call
   `block_service_account_list_sessions` or `qo block service-account list-sessions` to see how the
   worker is doing: the CLI one is only for step 4.1's timed-out create.

   The worker runs in its own container: files it writes stay there, and you cannot read, list or
   copy them from your sandbox. So write the job so that everything you need comes back in the
   worker's reply text.

   If the job could create a cron (a scheduled block), tell the worker in the job message to name it with a fixed name, to delete it with `qo cron delete` before it answers, and to put a `created:` and a `removed:` line for crons in its reply; a cron it leaves behind keeps firing after its container is gone. The general cleanup rule for everything a worker creates is in `omega-dev-develop` (step "Remove what the task created"); this line only names the cron case.

   When the job produces a file the user should open (a document, an image, a video, a page),
   tell the worker, in the job message, to publish that file with its `omega-present-file` skill
   and to put the link it gets in its reply. Give the user that link. The link is public and
   stays valid after the worker's session ends. Otherwise report what the worker replied, and say
   the file was made in the worker's container.

4. For a later job, reuse the same worker: send the new job to the session id kept in your
   notes, or open a new session exactly as in step 4.1; never look for a session with
   `block_service_account_list_sessions`. Note the newest message's `info.id` first, as step 4.2 says.
   Every job message — including one to a worker you are reusing — starts with the two worker
   sentences from step 4.2, word for word; without them the worker orients itself in the
   workspace instead of doing the job.

## 5. Record it in your notes — before you answer

Your answer is not finished until all of these are done. Notes are pages: `<root>/Notes/README`
is the index (one line per note page, linking it), and every note is its own page under
`<root>/Notes`. Create each missing page with `add_page`, and write each page's content with
`set_html` into the block named `Content`.

1. **The note page.** `add_page` with `parent_path` `<root>` and name `Notes` if it is missing,
   then `add_page` with `parent_path` `<root>/Notes` and a name for installed software (for
   example `Containers`). Write one entry per container — keep the entries already there — with:
   the devcontainer's full block path, what it installs (its `features`), the worker's full block
   path, the worker session id you used (so a later job reuses it), and how to use it (open a
   session with the devcontainer, send the job async, read its newest message with the step 4.3
   command), the date, and the
   `build-status`.
2. **The index.** `add_page` with `parent_path` `<root>/Notes` and name `README` if it is missing.
   Keep its existing lines and make sure one line links the note page, e.g.
   `<li><a href="Containers">Containers</a> — software installed here, with its workers</li>`.
3. **The link from Home.** If `<root>` is not in your Home workspace, `read` the Home workspace's
   `Notes/README` (create it with `add_page` there if it is missing) and keep its existing lines;
   make sure one line links this workspace's notes by the workspace's name, its app id and the full
   path, e.g. `<li><p><strong><workspace name></strong> (<code><app-id></code>) —
   <code><root>/Notes/README</code>: this workspace's notes, including its containers</p></li>`.

Write full block paths in notes, never paths relative to a guess.

## 6. Answer the user

Give the result the worker reported, and say which note page records the container so the next
session reuses it.
