# Omega Skills

Generic, public Hermes agent skills for working with OmegaAI via the query-omega MCP.

Drop a skill's folder into your agent's skills directory.

## Skills

- [`skills/omega-navigation`](skills/omega-navigation) — the standard entry convention for orienting in an OmegaAI workspace (know your Home and Session workspaces, read your memory in the Home workspace's Notes/README, ls the Session workspace's root, enter its Notes/README).
- [`skills/omega-design-documents`](skills/omega-design-documents) — keep a database page of results current from another one with a Design Document block: create, status, update (it merges), resume, rebuild and delete by Path through the `block_design_document_*` tools.
- [`skills/omega-components`](skills/omega-components) — the shared model for components, packages, libraries, and installs (read before any component work).
- [`skills/omega-packages`](skills/omega-packages) — the consumer journey: discover, install, set-component, describe, and run a package.
- [`skills/omega-devcontainers`](skills/omega-devcontainers) — define and build a devcontainer: the features spec (apt/pip/run + mounts), the build-status lifecycle, reading the built image, and git with GitHub through an OAuth sign-in.
- [`skills/omega-present-file`](skills/omega-present-file) — hand the user a public link to a file: copy it into `ARTIFACT_DIR`, reply with `ARTIFACT_BASE_URL/<name>`.
- [`skills/omega-installing-software`](skills/omega-installing-software) — install software the only way an agent can: build a devcontainer with it, run the work on a worker agent in that container, and record the container in Notes for reuse.
- [`skills/omega-repo-work`](skills/omega-repo-work) — write code in a git repository from a container: clone on a volume, branch, test, commit, push only the branch, build or render.
- [`skills/omega-interrupted-turn`](skills/omega-interrupted-turn) — a worker's turn was cut off (the service was restarted, a node was lost): tell the user, send the one message that continues it, stop after two.
- [`skills/omega-long-running-work`](skills/omega-long-running-work) — a shell job longer than ten minutes, or a service (a database, an engine) that later bash calls of your turn use: run it in the background on a volume and check on it every nine minutes.
- [`skills/omega-working-with-images`](skills/omega-working-with-images) — looking at, downloading or rendering images and frames: the 30 MB request limit, and how to stay under it.
- [`skills/omega-dedicated-pod-work`](skills/omega-dedicated-pod-work) — run a job on a Run Pod of its own: `qo run` a method whose Implementation sets `dedicatedPod`, read it with `qo pod status`, stop it with `qo pod stop`, get results out as public links; 20 at once.
- [`skills/omega-run-pod-development`](skills/omega-run-pod-development) — develop a service on Run Pods whose source is in the shared Artifact Dir: a Dev Tree per plan, a Dev Image rebuilt only when dependencies change, a Dev Run per session; the Artifact Dir is public.
- [`skills/omega-devcontainer-services`](skills/omega-devcontainer-services) — two separate things: set a Devcontainer's `executionType` to `"always-on"` so its pod runs all the time, and give a port of a Devcontainer's pod a public web address of its own with `qo service up`, `status` and `stop`; a service starts nothing.
- [`skills/omega-voice-chat`](skills/omega-voice-chat) — the user talks to you in the AI panel's voice mode (a message that begins with `<voice-input>`): answer out loud with `qo agent say`, short and plain.
- [`skills/omega-commander`](skills/omega-commander) — look after the user's other sessions: name them, give them goals, message them, and tell the user which ones need them.

## The skills tree

Skills form a tree. Each skill names its parent in its first line; the root names its children.
Invoke the parent before a child — the parent establishes the context the child assumes.

- **`omega-navigation`** (ROOT) — orientation: list workspaces, `ls` the root, read the README,
  `describe` an unfamiliar page.
  - **`omega-database-pages`** — creating a database page (columns, key, views, README entry) and
    writing to one: rows, row pages, a row's column values.
  - **`omega-components`** — the component / library / install model.
  - **`omega-devcontainers`** — defining and building a devcontainer image.
  - **`omega-packages`** — discovering and installing packages.
  - **`omega-present-file`** — handing the user a public link to a file.
    - **`omega-installing-software`** — installing software: a devcontainer plus a worker, recorded in Notes.
  - **`omega-long-running-work`** — a shell job longer than ten minutes, or a service later bash calls need.
  - **`omega-working-with-images`** — looking at, downloading or rendering images and frames: the 30 MB request limit.
  - **`omega-dedicated-pod-work`** — running a job on a Run Pod of its own: run, read, stop, public-link results, the limit of 20.
  - **`omega-run-pod-development`** — developing a service on Run Pods whose source is in the shared Artifact Dir.
  - **`omega-devcontainer-services`** — always-on Devcontainers (`executionType`) and, separately, Devcontainer Services (a public web address for a port: `qo service up`/`status`/`stop`); a VNC and a Plex recipe.
  - **`omega-repo-work`** — writing code in a git repository: clone on a volume, branch, commit, push, build.
  - **`omega-voice-chat`** — the user speaks in the AI panel's voice mode: answer out loud with `qo agent say`.
  - **`omega-commander`** — looking after the user's other sessions: names, goals, messages, the board.
