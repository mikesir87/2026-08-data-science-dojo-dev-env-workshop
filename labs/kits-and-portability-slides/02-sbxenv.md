<!-- layout: default -->

# `.sbxenv.yaml` — the whole recipe, in one file

Three things it declares:

- **`agent`** — which coding agent runs in the sandbox
- **`workspace`/`additionalWorkspaces`** - the workspaces to mount into the sandbox
- **`kits`** — the list to resolve and attach, in order
- **`ports`** — sandbox port → host port, so your browser can reach in
- **`secrets`** - map service names to secret sources
- **`registries`** - map registry hostnames to pull credentials
- **`mcp`** - register MCP servers and connect them to the sandbox

---

<!--
layout: default
eyebrow: "The real file"
-->

# This is genuinely the file that built this workshop

A simplified excerpt of this repo's own `.sbxenv.yaml` — trimmed to the
illustrative parts:

```yaml filename=".sbxenv.yaml" highlight=1-2
schemaVersion: "1"
agent: claude

kits:
  - docker.io/dockersamples/simspace-authoring-kit:latest
  - git+https://github.com/docker/sbx-kits-contrib.git#dir=github-ssh

ports:
  - sandbox: 5173
    host: 5173
```

Note: The real file has four kits and three port mappings — this is trimmed
for the slide. It's on disk right now at the root of this repo if anyone
wants to see the whole thing.

---

<!-- layout: split -->

# Define once, run anywhere

<!-- region -->

```bash terminal-id=demo
cat .sbxenv.yaml
```

```bash terminal-id=demo
sbx env run
```

Click through both. This one declares just the `hello-cli` kit from the last
module — smaller than this repo's real file, easier to watch resolve. One
command, and it drops you straight into a Claude session inside the result.

<!-- region -->

::terminal{id=demo height=420}

---

<!-- layout: section -->

# `sbx env run` anywhere

Same file, same result — on your laptop, on a teammate's, or in CI. What
runs inside once it's up is a separate question — the next one.
