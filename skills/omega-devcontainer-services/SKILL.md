---
name: omega-devcontainer-services
description: Use when a Devcontainer's pod must run all the time instead of only when a session needs it (set `executionType` to `"always-on"`), or when a port of a Devcontainer's pod must answer on a web address of its own (a Devcontainer Service, made with `qo service up`, read with `qo service status`, removed with `qo service stop`). These are two separate things: an always-on Devcontainer needs no service, and a service starts nothing. Covers both, that a Devcontainer has one Execution Type and its sessions run in its always-on pod, who may manage a service (write permission on the Devcontainer; a service has no permission of its own), that visiting one is public, how a session starts your program, a tested VNC recipe and an untested Plex recipe.
---

Announce: "I will read `Notes/Skills/omega-devcontainer-services` first before doing anything."

**Parent skill: `omega-navigation`.** If you have not invoked `omega-navigation` yet, invoke it
first — it establishes how to find your bearings in a workspace — then come back here.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`.

# Always-On Devcontainers and Devcontainer Services

## When to use

- The pod of a Devcontainer must keep running, not start only when a session needs it: set its `executionType` (below, "The ASP Execution Model").
- A port in a Devcontainer's pod must be reached over the web at an address of its own: declare a Devcontainer Service (below, "Devcontainer Services").

These are two separate things. Use either one without the other. A job that runs once and ends is a Run (`omega-pod-runs`); an agent session is a session (`omega-devcontainers`, "Using the image").

## The ASP Execution Model: `executionType`

A Devcontainer's sessions run in its **Agent Service Pod (ASP)**: the pod that runs the agent server on the Devcontainer's image. How that pod runs is its **ASP Execution Model**, chosen by the top-level `executionType` key of the Devcontainer's `devcontainer-json`:

- `"serverless"`, the default when the key is absent: the **Serverless ASP Execution Model**. The ASP starts when a session needs it; it does not run all the time.
- `"always-on"`: the **Always-On ASP Execution Model**. The ASP runs as soon as the Devcontainer is always-on and its build is `ready`, whether or not it has any service. It is a Kubernetes Deployment of one pod: Kubernetes keeps it running, starts it again when it crashes, and starts it on another machine when its machine is lost. OmegaAI adds no start or restart of its own.
- Any other value is refused with `omega/query-omega/devcontainer/UnsupportedExecutionType`.

A Devcontainer has exactly one Execution Type at a time, and no pod of the other type. Every session on an always-on Devcontainer runs in its always-on ASP; no second pod is started for it. Open one as for any Devcontainer: `qo agent create-session --devcontainer "$DC" --json`.

Set it by writing the spec, as `omega-devcontainers` describes:

```bash
qo block devcontainer create "Resources/Containers" web-env
qo write "Resources/Containers@web-env" --data '{"devcontainer-json": "{\"executionType\": \"always-on\", \"features\": {\"apt\": [\"python3\"]}}"}'
qo block devcontainer get "Resources/Containers@web-env"
```

- Every write of `devcontainer-json` builds. When the build is `ready`, the always-on ASP is started, or started again on the new image. `executionType` is not part of the image: changing only it builds the same image again.
- Writing `"serverless"` (or leaving the key out), or deleting the Devcontainer, removes the always-on ASP.
- The always-on ASP runs the same agent server a serverless one runs, and nothing else. OmegaAI starts no program of yours in it and restarts none. A session on the Devcontainer starts your program: send it the commands that start the program, as the recipes below do. A program started this way runs until it exits or the pod starts again; after the pod starts again, a session starts it again.
- There is no limit on the number of always-on Devcontainers per account.
- A session's chat on an always-on ASP is read from its pod, so `qo session wait` and `qo agent get-messages` see its replies while the pod lives. The chat is lost when the pod is replaced (a spec change, a deploy or a lost node): copy anything you need out of it before changing the Devcontainer.
- Files written outside a mounted Volume are lost when the pod starts again. Mount a Volume (`omega-devcontainers`, "Volumes") for anything that must last. A Volume is mounted by one container at a time, and an always-on ASP mounts its Devcontainer's Volumes all the time.

An always-on pod has one owner. The first Account whose session joins it owns it for good. A session of another Account is refused with `always-on-pod-owned`. To clear the owner, set `executionType` back to `"serverless"` and then to `"always-on"` again. There is no takeover, and the owner stays even if its Account is deleted, until `executionType` is set to `"serverless"` and then to `"always-on"` again. No session ever stops an always-on pod: a serverless session of another Account that needs a Volume the pod mounts is refused (`VolumeInUseError`, HTTP 409) and the pod keeps running. Until a session of the owner has joined the pod, its Volumes are not guarded.

## Devcontainer Services

A **Devcontainer Service** is a name and a port on a Devcontainer, and an optional Pod Key: it has no command and no environment variables. It gives that port an address of its own, its **Service Host**: for a service named `web` on a Devcontainer whose id begins `7f3c91aa-`, it is `https://web-7f3c91aa.svc.cloud.queryomega.com` (the service name, a dash, the part of the Devcontainer's id before its first dash). The address has a certificate.

- A service does two things: it makes that address, and it forwards the address to its port in the Devcontainer's always-on ASP. That is all.
- With a Pod Key (`--pod-key`), the service gets its own ClusterIP Service selecting that Run Pod, so the address reaches the Run Pod and not the Devcontainer's always-on ASP. The Pod Key is the `pod_id` that `qo run` printed; read the pod with `qo pod status POD_ID`. With none, the Devcontainer's own Service is used as before. A service whose Run Pod is gone answers an error; it never falls back to the Devcontainer's own Service.
- A service starts nothing and stops nothing. Adding, changing or removing a service never starts, stops or restarts the pod, so the other services of that Devcontainer stay up.
- Something in the pod must listen on the port, on all addresses (`0.0.0.0`), not only on `localhost`. A service does not start that program.
- When the Devcontainer's ASP is not running (it is still starting, or the Devcontainer is serverless), the address answers HTTP status `503`.

```bash
dcid() { qo block devcontainer get "$1" | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const f=o=>o&&typeof o==="object"?(o["devcontainer-id"]||Object.values(o).map(f).find(Boolean)):undefined;console.log(f(JSON.parse(s)))})'; }
DC=$(dcid "Resources/Containers@web-env")
qo service up web --devcontainer "$DC" --port 8000
qo service up engine --devcontainer "$DC" --port 4024 --pod-key "$POD_KEY"
qo service status web --devcontainer "$DC"
qo service stop web --devcontainer "$DC"
```

- A service name is 1 to 20 characters: lower-case letters, digits and dashes, starting with a letter and not ending with a dash. The port is 1 to 65535. A port is unique per Pod Key on one Devcontainer: two services with the same Pod Key (or both with none) cannot share a port (`PortInUseException`), and two services with different Pod Keys can.
- Run `up` again with the same name to change its port or its Pod Key.
- `up` and `status` print the service as JSON, with its `service-id`, `host`, `url`, `port`, `pod-key` and `state`. `state` is read from the service's own address only: `running` when the address exists, `gone` when it does not. It does not say whether the Devcontainer's always-on ASP is running or whether your program answers; when nothing answers, visiting the address gives HTTP status `503`.
- `stop` removes the address and its forwarding. It does not stop the pod or any program in it. Stopping a service that is not stored answers `omega/query/no-return`, so `qo service stop` is safe to repeat.
- A service is stored at the path `system:#service:$DC:web`. `qo service up` is a `qo write` of that path, `status` is a `qo get` and `stop` is a `qo delete`. A write that carries any field but the port and `pod-key` (for example `command` or `env`) is refused with `UnsupportedServiceKeyException`.

## Who may do what

- **Visiting a service is public.** Anyone who has its address can open it. The program behind it must ask for its own password; OmegaAI adds no sign-in.
- **Managing a service is not, and a service has no permission of its own.** A Devcontainer's always-on ASP and every one of its services have no permission of their own, and none can be set: the Devcontainer's permission is theirs (a Resource-Level Access Policy). Every read, change, removal and status of them is decided once, by the Devcontainer's permission, in the OmegaAI API, and nothing else decides it. You may read a service, or list them, only if you may read its Devcontainer; you may change or remove one only if you have write permission on its Devcontainer, whatever Pod Key it names (the Pod Key is not checked against you). Anyone else is refused with `PERMISSION_DENIED_EXCEPTION`.
- **The agent service decides nothing of its own.** Its routes for always-on pods and services take only ids. They read the Devcontainer and its services through the OmegaAI API with your credential, and make the cluster match what is stored. A refusal from the API is passed back to you; a call with no credential is refused with HTTP `401`. Being able to visit an address does not let you manage it.

## Limits

- Deleting a Devcontainer that still has a service is refused with `DevcontainerHasServicesException`: stop its services first. Writing it `"serverless"` is not refused; its services keep their addresses, read `running`, and answer `503` until it is always-on again.
- `qo get "system:#service:$DC"` lists a Devcontainer's services: a `services` list whose items carry `service-id`, `name` and `port`, and `pod-key` only for a service that has one. `qo service status` reads one service by its name, with its `state`.
- An always-on pod is owned for good by the first Account whose session joins it; a session of another Account is refused with `always-on-pod-owned`. To clear the owner, set `executionType` to `"serverless"` and then to `"always-on"` again. There is no takeover, and the owner stays even if its Account is deleted. No session ever stops an always-on pod: a serverless session of another Account that needs its Volume is refused with `VolumeInUseError`, and until a session of the owner has joined the pod, its Volumes are not guarded. Its chat is readable while the pod lives and lost when the pod is replaced.

## Security

A personal Account's login stays in an always-on pod, so never share that Devcontainer's pod. It is the same exposure as holding a secret API key. A service account your teammates already have access to is no worse.

## Recipe: a remote desktop in the browser (VNC), tested

The session you open on the Devcontainer must be the owner's: the Account whose session first joined the pod (see "The ASP Execution Model").

1. The Volume, made once: `qo block volume create "Resources/Volumes" vnc-config`.
2. The Devcontainer: `qo block devcontainer create "Resources/Containers" desktop`, with this as its `devcontainer-json` (write it as `omega-devcontainers` describes and wait for `ready`):

```json
{
  "executionType": "always-on",
  "features": {
    "apt": ["tigervnc-standalone-server", "tigervnc-tools", "novnc", "websockify", "openbox", "xterm"],
    "runAfterFetch": ["mkdir -p /home/agent/.vnc && printf 'exec openbox\\n' > /home/agent/.vnc/xstartup && chmod +x /home/agent/.vnc/xstartup"]
  },
  "mounts": [{"source": "Resources/Volumes@vnc-config", "target": "/home/agent/vnc-config"}]
}
```

3. The service:

```bash
DC=$(dcid "Resources/Containers@desktop")
qo service up desktop --devcontainer "$DC" --port 6080
```

4. Start the desktop with a session on the Devcontainer. The session runs in the always-on ASP, which mounts the Volume:

```bash
SID=$(qo agent create-session --devcontainer "$DC" --json | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const f=o=>o&&typeof o==="object"?(o.sessionId||Object.values(o).map(f).find(Boolean)):undefined;console.log(f(JSON.parse(s)))})')
qo agent send-message "$SID" 'Run these shell commands in this pod, exactly as written, as the agent user, then answer with the single word done. Do not print the contents of password.txt. 1) umask 077; mkdir -p /home/agent/vnc-config; [ -s /home/agent/vnc-config/password.txt ] || head -c 6 /dev/urandom | base64 | tr -d "\n" > /home/agent/vnc-config/password.txt; vncpasswd -f < /home/agent/vnc-config/password.txt > /home/agent/vnc-config/rfbauth 2) vncserver :1 -geometry 1280x800 -localhost yes -SecurityTypes VncAuth -rfbauth /home/agent/vnc-config/rfbauth 3) websockify -D --web /usr/share/novnc 6080 localhost:5901' --async --wait --timeout 600 --json
```

The desktop must have a VNC password, because the address is public. The first command makes a random one, once, and keeps it in the Volume as `/home/agent/vnc-config/password.txt`. From it, it makes `/home/agent/vnc-config/rfbauth`, the file `vncserver` reads, in the format that `vncpasswd -f` (from `tigervnc-tools`) writes. Both files are readable only by the `agent` user. The password is never put in the spec, the image or a service. Only the first 8 characters of a VNC password count. `vncserver` and `websockify -D` keep running after the session's command ends. When the pod starts again, send the same message again: the password in the Volume is kept.

5. Read the password with a session on the Devcontainer (ask it to print `/home/agent/vnc-config/password.txt`). That puts the password in that session's messages, which only those who may read the session can read. Then open the service's `url` with `/vnc.html` added, press Connect, and type the password.

A ready-made, installable version of this recipe is the Remote Control Browser package: one install makes the Volume, the always-on Devcontainer, the service and a service account that starts the desktop and Firefox. Read its docs with `qo search-packages "Remote Control Browser"`, then `qo get-package-docs` (public docs: `Public/Remote Control Browser`).

## Recipe: a Plex Media Server (untested)

Untested: this recipe has not been run end to end. Only the server's start in the base image, as the `agent` user, was checked.

1. The Volume, made once: `qo block volume create "Resources/Volumes" plex-config`. Put media on a second Volume made the same way and add it to the same `mounts` list.
2. The Devcontainer: `qo block devcontainer create "Resources/Containers" plex`, with this as its `devcontainer-json`:

```json
{
  "executionType": "always-on",
  "features": {
    "fetch": [{"download": "https://downloads.plex.tv/plex-media-server-new/1.43.5.11079-b3b13e506/debian/plexmediaserver_1.43.5.11079-b3b13e506_amd64.deb", "sha256": "74e9a71c97e06d6e925cc4398279141fd838ee9df446f90e769614fa2c87a206", "dest": "/opt/src/plexmediaserver.deb"}],
    "runAfterFetch": ["dpkg-deb -x /opt/src/plexmediaserver.deb /home/agent/plex-root"]
  },
  "mounts": [{"source": "Resources/Volumes@plex-config", "target": "/home/agent/plex-config"}]
}
```

3. The service:

```bash
DC=$(dcid "Resources/Containers@plex")
qo service up plex --devcontainer "$DC" --port 32400
```

4. Start the server with a session on the Devcontainer (`qo agent create-session --devcontainer "$DC" --json`, then `qo agent send-message`, as in the VNC recipe). Ask it to run, as the `agent` user, `/home/agent/plex-root/usr/lib/plexmediaserver/Plex Media Server` with `PLEX_MEDIA_SERVER_HOME=/home/agent/plex-root/usr/lib/plexmediaserver`, `LD_LIBRARY_PATH=/home/agent/plex-root/usr/lib/plexmediaserver/lib`, `PLEX_MEDIA_SERVER_APPLICATION_SUPPORT_DIR=/home/agent/plex-config`, `TMPDIR=/tmp` and `TZ=UTC`, in the background, so that it keeps running after the command ends. Once it runs, the service's `url` with `/identity` added answers. Plex asks for its own sign-in.

## See also

`omega-devcontainers` (the spec, the build and Volumes), `omega-pod-runs` (a program that runs once), `omega-long-running-work` (waiting on a job).
