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
- Can fetch content from anywhere it wants
- Can read credential files
- Can spin up more infrastructure

Note: Same box, much bigger contents. A container was designed to isolate one known,
well-behaved process — not an operator that reads, runs, calls out, and provisions
on its own initiative.

---

<!--
layout: split
-->

# What can go wrong?

![Claude deleted home directory](./assets/claude-delete-home-dir.png)

![Hacker used Anthropic's Claude AI to steal Mexican government data](./assets/hacker-steal-mexican-gov-data.png)

<!-- region -->

![AI wiped out the wrong external hard drive](./assets/ai-wiped-out-hard-drive.png)

![AI destroyed months of work](./assets/destroyed-months-work.png)

