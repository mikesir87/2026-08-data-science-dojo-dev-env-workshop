# Network control

Every outbound call from the sandbox is checked against a per-domain policy.
No matching allow rule means the call is blocked by default — no exceptions
carved out because a domain "seems fine."

## Diagnose a block

Ask the agent to reach a domain nobody has allowed for this sandbox yet:

```prompt terminal-id=host
Try to reach https://huggingface.co/api/models with curl and tell me exactly what you get back.
```

That response body is the real thing a Docker Sandbox returns for a
default-deny block — not a generic "connection refused," a structured
explanation naming the domain and the reason. Notice what the agent told
you, too: it can't fix this itself. Granting more network access isn't
something an agent inside the sandbox can do to itself.

## Fix it from the outside

Type `/exit` to leave the session and drop back to your own shell. From
there, check the sandbox's own record of the block:

```bash terminal-id=host
sbx policy log
```

```bash terminal-id=host
sbx policy ls
```

`policy log` shows the blocked attempt; `policy ls` shows why — there's no
rule allowing `huggingface.co`, so the default-deny policy caught it. Open
it up:

```bash terminal-id=host
sbx policy allow network huggingface.co
```

## Confirm it, back inside

Reattach:

```bash terminal-id=host
sbx run --name agent-sandbox
```

And ask the agent to try the exact same thing again:

```prompt terminal-id=host
Try reaching https://huggingface.co/api/models again and tell me what you get this time.
```

Same agent, same request — the only thing that changed is a policy set from
the outside. That's the whole model: nothing is reachable until something
explicitly opens it, and opening it is one command, not a redeploy — but
it's a command the agent itself never gets to run.
