---
name: omega-devcontainers
description: How to define and build a devcontainer in OmegaAI — a reproducible per-container image built from a small features spec (apt/pip/run + mounts). Covers the spec shape, the build-status lifecycle, reading the resulting image, and the common gotchas (locked base image, no pip preinstalled, supported keys only).
---

Announce: "I will read `Notes/Skills/omega-devcontainers` first before doing anything."

**Parent skill: `omega-navigation`.** If you have not invoked `omega-navigation` yet, invoke it
first — it establishes how to find your bearings in a workspace — then come back here.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`.

# Omega Devcontainers

## When to use

When an agent or account needs to run in a container with extra tools installed — a python package, an apt package, a setup command — instead of the stock sandbox. You describe what you want in a **devcontainer block**, OmegaAI builds a real image for it, and pods for that block boot from your image.

Prerequisite vocabulary (block, page, `@path`): see `omega-skills:omega-navigation`.

## The model

- A **devcontainer** is a block on a page (`Page@Name`, e.g. `Resources/Containers@my-env`). It holds a spec and, after a build, a pointer to a built image.
- Writing a spec **triggers a build**. A builder renders your features into an image layered on the locked base sandbox image, builds it, and stores it. You never manage the build yourself — you write the spec and read the status.
- The build is **idempotent**: an unchanged spec reuses the existing image (no rebuild). Change the spec and it builds again.
  Writing the same `devcontainer-json` again builds again when OmegaAI has been updated since the last build (the image
  is keyed by your spec and OmegaAI's base image): that is how a container picks up updated skills.
- Once the status is `ready`, pods for that devcontainer boot from **your** image, with your tools baked in.

## The spec

The spec is a JSON string on the block's `devcontainer-json` field. Only five top-level keys are supported (`features`, `mounts`, `hostRequirements`, `executionType`, `privileged`); anything else is rejected (see Gotchas):

```json
{
  "features": {
    "apt": ["python3-pip", "jq"],
    "pip": ["six", "requests"],
    "run": ["echo hello > /etc/motd"]
  },
  "mounts": []
}
```

- **`features.apt`** — apt packages to install (`apt-get install`).
- **`features.pip`** — pip packages (installed with `pip3`).
- **`features.run`** — arbitrary shell commands, run in order, after the package installs.
- **`mounts`** — volumes to attach (see your volume/mount setup).
- **`features.fetch`** — sources fetched while the image builds, into `/opt/src/`. Two entry shapes: `{"repo": "OWNER/NAME", "ref": "branch-or-tag", "dest": "/opt/src/NAME"}` clones a GitHub repository with the grant the user connected under "Git with GitHub" below; `{"download": "https://example.com/tool.tgz", "sha256": "the 64 hex digits of the file's sha256sum", "dest": "/opt/src/tool.tgz"}` downloads a file and checks its checksum. No other keys (a `token` key is rejected with `InvalidFetchEntry`). Example: `{"features": {"fetch": [{"repo": "The-Lambda-Group/query-omega-oql", "ref": "production", "dest": "/opt/src/oql"}]}}`. Do not put a command that needs the fetched tree in `run`: `run` executes before the fetch copy, so `cd /opt/src/oql` there fails. Use `runAfterFetch`.
- **`features.runAfterFetch`** — shell commands that run after the fetch copy, as the `agent` user, in order, each as one Dockerfile `RUN` line. This is where a fetched project's dependencies get installed, so a pod that boots from the image starts with them in place: `{"features": {"fetch": [{"repo": "The-Lambda-Group/query-omega-oql", "ref": "production", "dest": "/opt/src/oql"}], "runAfterFetch": ["cd /opt/src/oql && npm ci --no-audit --no-fund"]}}`. Like `run`, it has no credential. A moved fetch ref re-runs these commands on the next build.
- **`hostRequirements`** — the pod size a Run or session on this image asks for: `{"cpus": 2, "memory": "4gb", "storage": "20gb"}`. Any other key is rejected (`UnsupportedKey`). Changing it does not rebuild the image.
- **`executionType`** — the Devcontainer's ASP Execution Model: `"serverless"` (the default when the key is absent; its pod starts when a session needs it) or `"always-on"` (its pod runs all the time once its build is `ready`, and Kubernetes starts it again when it crashes). Any other value is rejected with `UnsupportedExecutionType`. It is not part of the image. A session on an always-on Devcontainer is read from its pod: `qo session wait` and `qo agent get-messages` work while the pod lives, and the chat is lost when the pod is replaced (a spec change, a deploy or a lost node); the session itself stays listed. See `omega-devcontainer-services`.
- **`privileged`** — `true` makes the Devcontainer a Privileged Devcontainer: it runs as a Run Pod only, as a privileged container so Docker works inside it (see Privileged Devcontainers in the agent-service docs). Any Account may request it. Any value but `true` is rejected with `UnsupportedPrivileged`.

Each entry becomes a build step, applied in order: apt first, then pip, then each `run` command, then the `fetch` copy, then each `runAfterFetch` command.

## Writing the spec (what triggers the build)

Set `devcontainer-json` on the block — via the CLI (`qo write "Resources/Containers@my-env" --data '{"devcontainer-json":"…"}'`) or the MCP `write_data` patch. The write returns immediately with `build-status: pending`; the build runs in the background.

Create the block first if it doesn't exist (get-or-create), then write the spec onto it.

## Build-status lifecycle

Read the block back (`qo block devcontainer get "Resources/Containers@my-env"`, or MCP `block_devcontainer_get`) and watch `build-status`:

| Status | Meaning |
|--------|---------|
| `none` | No spec written yet — nothing built. |
| `pending` | Spec accepted; build queued. |
| `building` | Image is being built. The block is **locked** — writing again throws `BuildInProgress`. |
| `ready` | Done. `image-tag` now holds the built image reference; pods boot from it. |
| `failed` | Build failed. `build-error` holds the build log — read it to see which step broke. |

Three fields carry the result: `build-status`, `image-tag` (set on `ready`), and `build-error` (set on `failed`).

`qo block devcontainer rebuild PAGE@NAME` builds again from the same definition (add `--force` to build even when the registry already holds an image for that content). A build that fails keeps the last good image; `build-status: failed` with the old `image-tag` still boots (see `omega-pod-runs`). A rebuild is never blocked by an earlier build's leftover pod or ConfigMaps: the bridge deletes a leftover that answers HTTP 409 and creates it again, and retries a failed Kubernetes call up to 6 times. When a build still ends `failed`, read `build-error` and do not delete build objects by hand.

A typical build takes from tens of seconds up to a couple of minutes, longer if you install a lot via apt.

**Waiting for `ready`.** `building` and `pending` are not failures: keep waiting. Read the block about every 30 seconds — run `sleep 30` in your shell between reads, never read it back to back — for up to 15 minutes. Only `failed` (read its `build-error`) or a block still `building` after 15 minutes is a result to report.

Install software for yourself: change the Devcontainer's features, run `qo block devcontainer rebuild PATH`, poll `qo block devcontainer get PATH` until `build-status` is `ready`, then run `qo block devcontainer reboot DEVCONTAINER_ID`. The reboot needs write access to that Devcontainer block, restarts every pod running that Devcontainer, and cuts you off like a power cycle; you are woken in this same chat by a message that says the computer restarted. If `build-status` is `failed`, do not reboot: nothing changed.

## Gotchas

- **The base image ships minimal — no `pip3` preinstalled.** A `pip`-only spec fails with `pip3: not found`. Install it first: put `"apt": ["python3-pip"]` in the same spec, which pulls in python3 + pip3, then your `pip` entries work.
- **Only five top-level keys are supported: `mounts`, `features`, `hostRequirements`, `executionType` and `privileged`; nothing else.** Any other devcontainer.json key (e.g. `postCreateCommand`, `image`, `build`) is rejected with a typed `omega/query-omega/devcontainer/UnsupportedKey` error naming the offending key. Inside `features`, only `apt`, `pip`, `run`, `fetch` and `runAfterFetch` are allowed.
- **The base image is locked — you cannot override the `FROM`.** You layer onto the standard sandbox base; you don't pick a different one. That's what keeps every devcontainer consistent and buildable.
- **You can't write while a build is in flight.** A save during `building` throws `omega/query-omega/devcontainer/BuildInProgress`. Wait for `ready`/`failed`, then write again.
- **Read `build-error` on failure.** It's the actual build log, so the failing step (a missing apt package, a pip resolution error, a bad `run` command) is visible directly.
- **`privileged` is `true` or absent, never `false`.** `"privileged": false` and `"privileged": "yes"` are rejected at write with `omega/query-omega/devcontainer/UnsupportedPrivileged`; to turn it off, remove the key.
- **A Privileged Devcontainer runs as a Run Pod only.** A privileged spec used by an ASP is refused with `PrivilegedNotRunPodError` when the pod starts and no pod is made. `privileged` with `executionType` `always-on` is refused at write with `PrivilegedAlwaysOn`. The key does not change the image.

## A minimal end-to-end

1. Create the block: `Resources/Containers@my-env`.
2. Write `{"features":{"apt":["python3-pip"],"pip":["six"]}}` onto `devcontainer-json`.
3. Poll `build-status` until `ready`.
4. `image-tag` now names your image; pods for this devcontainer boot from it.

If it comes back `failed`, read `build-error`, fix the spec, and write again.

## Volumes

A devcontainer's `mounts` attach volume blocks: each entry is `{"source": "<Page>@<volume name>", "target": "<path in the container>"}`. A volume is persistent disk — files under its `target` outlive every container that mounts it.

A volume is mounted by one container at a time. When a session needs a volume another account's container holds, it takes the volume if that container is idle — no turn running, no open chat, no method call: the idle container is stopped first, which can add up to a minute to `create-session`. While that container's turn is running, `create-session` fails with `volume <id> is in use by session <account>`: wait for that turn to finish (`block_service_account_get_messages`), then create again.

- **Read a volume:** `block_volume_get` on its `Page@Name` (or `qo get "<Page>@<Name>"`). Its `volume-spec` holds `name`, `description` and `size`, an integer number of bytes (1 GiB is `1073741824`; 20 GiB is `21474836480`).
- **Grow a volume:** `write_data` on its `Page@Name` with the whole `volume-spec`, changing only `size`. The write replaces `volume-spec` as a whole, so copy `name` and `description` from what you read: `{"volume-spec": {"name": "<its name>", "description": "<its description>", "size": <new size in bytes>}}`. A volume only grows: a smaller size is rejected with `QO_VOL_SHRINK_FORBIDDEN`.
- **When it takes effect:** the disk grows the next time a container that mounts the volume starts, not at the write. Check it from inside that container with `df -BG <target>`.
- **Rename a volume:** the same write with a new `name` (and its `size` unchanged). Its path becomes `<Page>@<new name>`; its files stay. A container finds a volume by that path, so then write every devcontainer that mounts it with the new `source` in its `mounts`.

## Renaming a devcontainer

`write_data` on its `Page@Name` with the whole `devcontainer-spec` as you read it, changing only `name`: `{"devcontainer-spec": {…every field as read…, "name": "<new name>"}}`. A patch without a top-level `devcontainer-json` rebuilds nothing — the image belongs to the devcontainer's id, not its name. Its path becomes `<Page>@<new name>`; use the new path from then on, including for a worker's sessions. Rename before you change its spec, not while it is `building`.

## Using the image

A built image does nothing until something runs in it. To run work with the installed software,
open a session on a **worker** (a service account) bound to this devcontainer and send it the job —
see `omega-installing-software`. Your own session cannot switch to it.

To run a program on the image with no agent, use `omega-pod-runs`. To keep this Devcontainer's pod running all the time, set `executionType` (above). To give a port of a Devcontainer's pod a web address of its own, declare a Devcontainer Service (`omega-devcontainer-services`). The two are separate.

## Git with GitHub (OAuth sign-in)

To clone or push GitHub repositories — from your own session's container or any devcontainer — never ask the user for a password, an SSH key or a token, and never store one. Use the OmegaAI **OAuth** package instead: the user signs in to GitHub once, from any browser (a phone works), and git asks for a fresh token each time. **You do not need a devcontainer or a worker for this:** git, qo and node are already in every OmegaAI container, so set it up in the shell you are in.

1. Read the package docs. They are public, so this works from any workspace:
   `qo page read "Public/OAuth/README" --app-id 3b12bbed-213d-4945-a7e7-078f47c90ced`
2. Follow its **Connect** section: install an OAuth Client in your workspace (at `Component Installs/OAuth/GitHub`, a row of the table `Component Installs/OAuth`) from the `github` entry of `Public/OAuth Servers`, then send the user the link `get-auth-url` answers. Page props need the `qo` CLI; there is no MCP verb for them.
3. Follow `qo page read "Public/OAuth/devcontainer-git" --app-id 3b12bbed-213d-4945-a7e7-078f47c90ced`: it installs a git credential helper that asks the OAuth Client for the token on every HTTPS git operation. Use `https://github.com/...` remotes, not `git@github.com:...`.

If the helper prints `oauth/NotConnected`, `oauth/TokenExpired` or `oauth/BadState`, the user needs a new sign-in link: run `get-auth-url` again and send it.
