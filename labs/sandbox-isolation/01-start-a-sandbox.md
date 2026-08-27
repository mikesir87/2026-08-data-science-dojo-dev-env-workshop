# Start a sandbox

Before any of the isolation demos mean anything, you need a sandbox to run
them in — and an agent inside it to actually test the boundary for you. Two
commands to stand it up, one more to step inside.

Create it:

```bash terminal-id=host
sbx create --name agent-sandbox claude ./workspace
```

The first run pulls the sandbox template image, so it takes a moment —
everything after this is fast, since the image is cached.

Confirm it's there:

```bash terminal-id=host
sbx ls
```

One sandbox, one agent, one workspace — `STATUS` says `running`. Now attach
to the Claude session running inside it:

```bash terminal-id=host
sbx run --name agent-sandbox
```

You're in. From here on, you're not typing shell commands directly — you're
prompting the agent, and watching what it can and can't do on your behalf.

> This lab only covers `create`, `ls`, and `run` — enough to know what
> you're looking at. For the full CLI (login, default network policy,
> secrets, running more than one sandbox, MCP, kits, and more), Dan Ndombe's
> [Intro to Docker Sandboxes](https://github.com/DockterDan/intro-to-sbx)
> workshop goes much deeper.
