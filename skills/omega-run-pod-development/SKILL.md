---
name: omega-run-pod-development
description: Use when you develop or test a service on Run Pods whose source code sits in the shared Artifact Dir on NFS, so that many sessions each run their own copy and the image is rebuilt only when dependencies change. Covers the Dev Dir, a Dev Tree per plan, the Dev Image and Deps Branch, the Dev Launcher, a Dev Run, and the rule that the Artifact Dir is public, and the Private Dir for what must not be public.
---

**Parent skill: `omega-navigation`.** If you have not invoked `omega-navigation` yet, invoke it
first — it establishes how to find your bearings in a workspace — then come back here.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`.

# Run Pod Development

Use `omega-dedicated-pod-work` for running any job on a Run Pod; use this skill when the job is a service you are changing, and the changes should not cost an image build. The design and its measurements are the agent-service page `pages/agent-service/run-pod-development.html` (Run Pod Development): read it before the first Dev Run. For how a Session or Run Pod gets code from GitHub, read the agent-service page `pages/agent-service/github-access.html`; for how to reach a Run Pod's port, read the section "Reaching a Run Pod's port" of `pages/agent-service/run-pod-development.html`.

## Rules, in order

0. **Read the project's Run Pod page first.** Before the first Dev Run of a project, read the project's `pages/AREA/local-development/run-pod.html` (a Reference Pattern, KB `pages/kb/terms.html`) if it exists; its commands outrank this skill's. A project whose source is private keeps its Dev Dir in the Private Dir (`DEV_ROOT=/data/private/dev`).
1. **The Artifact Dir is public.** Everything under `/data/artifacts` is served at `ARTIFACT_BASE_URL/<path>` to anyone with the link, and a dot-folder is no exception. Put no private repository, no secret and no file you would not publish in `/data/artifacts/.dev` until the page says the Artifacts Server denies dot-folders. A file that must not be served goes in the Private Dir (`/data/private`, env `PRIVATE_DIR`, NFS storage only), which the Artifacts Server does not serve. If the repository is private, its Dev Dir goes in the Private Dir (`DEV_ROOT`), never in the Artifact Dir.
2. **Your shell may not have `ARTIFACT_DIR`.** Use the constant `/data/artifacts`.
3. **One plan, one branch, one Dev Tree.** The tree is `/data/artifacts/.dev/PROJECT/trees/TOPIC`, a git worktree of the bare clone `/data/artifacts/.dev/PROJECT/repo.git`, on the branch `feat/TOPIC`. Edit there, in your own shell; a Dev Run reads the same files.
4. **The image holds the dependencies, never NFS.** A Dev Image is Rebuilt only when its Deps Branch moves. A Dev Tree whose dependency manifests differ from the image's is refused by the Dev Launcher with exit `3`: tell the user the dependencies changed and a Rebuild is needed; do not install dependencies into the Dev Tree.
5. **Start a Dev Run with `qo run`** on the project's Run Page: `qo run "Resources/DevRuns/PROJECT" -p DevRun -m start -a '[{"tree":"TOPIC"}]'`. It prints `[{"pod_id": "…"}]`; keep the id. Read it with `qo pod status POD_ID` (each read renews its lease) and the pod's address in `/data/artifacts/.dev/PROJECT/runs/TOPIC.json` (`pod_ip`, `port`). The address works from pods in the cluster only, and the file can be stale: `qo pod stop` leaves it behind, so read `qo pod status POD_ID` first.
6. **Load a change by restarting:** `qo pod stop POD_ID`, then `qo run` again. A file watcher does not see a write made through another NFS client: run the project's copy script (`scripts/dev-sync.sh DEST`) after editing, or the project's page names the polling variable.
7. **Stop what you start.** An Account has at most 10 Run Pods, shared with every other job. When the plan is done: `qo pod stop POD_ID`, `git -C /data/artifacts/.dev/PROJECT/repo.git worktree remove --force /data/artifacts/.dev/PROJECT/trees/TOPIC`, and remove `logs/TOPIC` and `runs/TOPIC.json` of the project's Dev Dir.
8. **Say what is not built.** Nothing serves a Dev Run outside the cluster, and a future network lock-down of pods could block calling a Run Pod's address from your pod: tell the user when a task needs either.
9. **Run a second command with `qo pod exec`.** To run a command in a running Run Pod (a dev server, a test), use `qo pod exec POD_ID COMMAND` (add `--detached` for a server, `--timeout MS` to bound it), not the pod IP. It returns the raw `stdout`, `stderr` and `exit`. `--timeout` takes 1 to 45000 ms (default 30000); a value outside it is refused before any call. `qo pod exec` exits with the command's exit code, 0 for a detached start, and non-zero when no exit code arrives (timeout, a gone pod, an unreachable runner, an engine error). To poll a detached command, redirect its output to a file (for example under `/data/private`), run `qo pod exec POD_ID 'kill -0 PID'` with the `pid` it returned, and read the file with `cat`.
10. **A CouchDB Run Pod has throwaway data** (a Run Pod mounts no Volume): stop it only when the plan is done.
