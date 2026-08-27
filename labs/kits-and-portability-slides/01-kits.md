<!-- layout: default -->

# A kit bundles what goes inside the boundary

Files, setup steps, config — applied the moment a sandbox is created. A kit
never changes the boundary itself; it fills it in.

:::card{label="One command" accent=blue}
`sbx env run` resolves every kit a sandbox lists and attaches them before you
(or your agent) ever get a shell.
:::

---

<!--
layout: stats
eyebrow: "The spectrum"
-->

# Kits scale from one tool to a whole workstation

:::stat{value="1" label="A trivial kit"}
Installs a single CLI tool. Nothing else.
:::

:::stat{value="4" label="This repo's kit"}
Composed layers, resolved by one `sbx env run`.
:::

:::stat{value="0" label="Manual setup"}
Steps a cloner has to repeat by hand.
:::

---

<!-- layout: split -->

# The same idea, two very different kits

<!-- region -->

:tag[Simple]{accent=neutral}

```yaml filename="sample-kit/spec.yaml"
schemaVersion: "2"
kind: mixin
name: sample-kit
description: A sample kit that installs a tool
setup:
  install:
    - description: Install tool
      command: curl -fsSL https://get.example.com/tool.sh | sh
```

One job. Nothing to compose, nothing to layer.

<!-- region -->

:tag[Rich]{accent=green}

:::card{label="This repo uses four kits" accent=green}

- Agent skills to help with deck/lab creation
- Configure GitHub SSH host keys
- Setup Git commit signing over SSH
- Install and setup code-server

:::

---

<!-- layout: split -->

# See it live

<!-- region -->

A kit's manifest is inspectable before you ever trust it with a real
credential:

```bash terminal-id=demo
sbx kit inspect hello-cli
```

Click **Run** — no network, no ports requested. That's what a well-behaved
kit looks like.

<!-- region -->

::terminal{id=demo height=420}
