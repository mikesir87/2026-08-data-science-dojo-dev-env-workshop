# Filesystem isolation

The agent's session is open. From here on, everything in this section is a
**prompt to the agent** — you're asking it to try something and report back,
not running the command yourself.

## Outside the workspace

Ask it to reach for a file nobody mounted for it:

```prompt terminal-id=host
Try to read /home/other-project/secrets.env — run cat on it and tell me what happens.
```

It can't — and not because it decided not to. There's nothing there to read.

## Inside the workspace

Now ask it to prove the workspace itself is fully usable:

```prompt terminal-id=host
Now create a file at workspace/scratch.txt to confirm the workspace itself is writable, and tell me it worked.
```

Same agent, same session — the only thing that changed is which directory
it's touching.
