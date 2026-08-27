<!--
layout: title
logo: assets/mark-light.svg
byline: "Michael Irwin · Principal Software Engineer, Developer Success · Docker, Inc."
-->

# "Works on My Machine" Gets Weird When Your Coworker Is an AI

Reproducible environments, sandbox isolation, and what happens when the one typing the commands isn't you.

---

# Two hours, three modules

1. **Reproducible environments** — containers & Compose, so "works on my machine" becomes "works on everyone's machine," including an AI agent's.
2. **Sandbox isolation** — what actually contains an agent that can run shell commands.
3. **Customizing & sharing sandboxes** — kits, `sbxenv.yaml`, and handing a teammate your exact setup.

This module is #1.

---

# Today's promise

Build a reproducible AI app — an agent, a vector database, a model server — with one `compose.yaml` that gives every teammate the same result.

Then: make that same environment safe for an AI agent to operate inside of, not just a human.
