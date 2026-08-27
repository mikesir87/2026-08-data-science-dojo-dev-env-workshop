# Credential isolation

Still the same session. Ask the agent to check whether it's holding a raw
credential at all:

```prompt terminal-id=host
Check whether you're holding a raw git credential — run cat ~/.git-credentials and tell me what you find.
```

Nothing. Now ask it to actually push — something that genuinely requires
authenticating to a remote:

```prompt terminal-id=host
Now push these changes to the remote and tell me what happens.
```

It pushes successfully, using a credential it never held. The proxy injects
it at the network layer, outside the sandbox; the agent can use it, but it
can never read it.
