<!--
layout: section
theme: dark
logo: assets/mark-light.svg
-->

# Containers isolate processes.

Sandboxes isolate environments — and actors, human or AI.

Note: This is the thesis of the whole two hours. Everything else — Compose,
the three isolation dimensions, kits, sbxenv.yaml — is a supporting detail
under this one sentence. Say it slowly. Let it land before advancing.

---

<!--
layout: split
columns: 1 1
-->

# One decision, asked a different way each time

<!-- region -->

:tag[Container]{accent=blue}

:::card{label="Isolate one process" accent=blue}

- A single dependency (database, cache, queue)
- One known job, one lifecycle
- Compose manages how it starts, stops, connects

:::

<!-- region -->

:tag[Sandbox]{accent=green}

:::card{label="Isolate a whole actor" accent=green}

- A dev environment, a human, or an agent
- Broad capabilities: edit, execute, decide what's next
- Filesystem, credential, and network isolation — around everything it does

:::

---

<!-- layout: default -->

# Ask it this way next time

If you're wrapping **one thing that does one job** — reach for a container.

If you're bounding **something that acts** — with judgment, with broad
access, with the ability to surprise you — reach for a sandbox.
