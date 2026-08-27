<!--
layout: section
logo: assets/mark-light.svg
-->

# One file. Reproducible for anyone — or anything — that opens it.

A new teammate. An AI agent. Whoever ends up working in it, it's the same
environment.

Note: Quick recap of module 2 before moving on — a Docker Sandbox gave us a
boundary: its own filesystem, its own credentials, its own network rules.
This module is about what goes *inside* that boundary, and how you write it
down once so it isn't a boundary you rebuild by hand every time.

---

<!-- layout: split -->

# The boundary was never the whole story

<!-- region -->

A sandbox gives you the *shape* of isolation — filesystem, credentials,
network.

It doesn't, by itself, say **what tools are in there, what skills the agent
has, or what ports come back to your browser.**

<!-- region -->

:::card{label="This module" accent=blue}

- **Kits** — how you shape what's inside the boundary
- **`.sbxenv.yaml`** — how you declare that shape once, and share it
- **The mental model** — containers vs. sandboxes, for good

:::

Note: This is the frame for everything that follows. Kits and sbxenv.yaml
aren't a new isolation primitive — they're how you make the sandbox you
already understand *repeatable*.
