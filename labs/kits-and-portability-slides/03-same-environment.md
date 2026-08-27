<!--
layout: split
theme: tint
-->

# One environment, then it's up to you who's driving

<!-- region -->

:::card{label="Provisioned once" accent=blue}

- A person — or CI — runs `sbx env run`
- Every kit resolves: filesystem, credentials, tools, ports
- The agent doesn't stand this up. It shows up to one that already has

:::

<!-- region -->

:::card{label="Worked in by either" accent=green}

- Open **code-server** or **VS Code** and work by hand
- Or launch **Claude Code** — or another agent — and let it work instead
- Same filesystem, same credentials, same tools either way — a kit put
  them there, not whoever's driving

:::

Note: The split is deliberate: setup is a human (or pipeline) action, but
usage isn't. What's actually available to use — an IDE, a shell, an agent
runtime — is entirely a function of which kits you put in the sandbox.

---

<!-- layout: default -->

# It's not "works on my machine" vs. "works for my agent"

It's one file, resolved the same way, every time. Whoever sets it up and
whatever works inside it after — human hands or an agent's — never compare
notes to get in sync. They were never out of sync.
