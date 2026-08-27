<!--
layout: title
logo: assets/mark-light.svg
byline: "Module 2 · Sandboxes for AI Agents"
-->

# Sandbox Isolation

Why a container isn't enough once an AI agent is the one typing the commands.

Note: This is the whole thesis in one line. Everything else in this deck unpacks it.

---

<!--
layout: section
eyebrow: "The shift"
-->

# Containers isolate processes.

What isolates the thing typing the commands?

Note: You've heard "run agents safely inside Docker sandboxes" mentioned once already,
in the deployment unit. This module is the deep dive on exactly that idea.

---

<!--
layout: split
-->

# A container isolates one process. An agent isn't one process.

<!-- region -->

### What a container was built to protect

- One process
- Its own filesystem view
- Its own network namespace

<!-- region -->

### What an agent actually does

- Reads your entire codebase
- Runs arbitrary shell commands
- Can `curl` anywhere it wants
- Can read credential files
- Can spin up more infrastructure

Note: Same box, much bigger contents. A container was designed to isolate one known,
well-behaved process — not an operator that reads, runs, calls out, and provisions
on its own initiative.

---

<!--
layout: default
-->

# Sound familiar?

The agent you just built — LangGraph, tools, a shell it can reach for — already
does most of this.

:::fragment
It reads your project's files.
:::

:::fragment
It can run commands you didn't explicitly approve, one tool call at a time.
:::

:::fragment
Nothing about "it's just a Python process" tells you which of those commands
are safe to let it run unattended.
:::

Note: One reference to the app they just built, then move on — this module isn't
re-teaching it, just pointing at the gap it leaves open.
