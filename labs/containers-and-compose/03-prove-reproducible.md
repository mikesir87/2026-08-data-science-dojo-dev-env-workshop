# Prove it's reproducible

Three services, started from one file, one command. Check that they're
actually running independently of each other:

```bash terminal-id=host
docker compose ps
```

Three rows, three containers, each with its own status and ports — `agent`
didn't have to know how `vectordb` or `model` were built to talk to them.
Look at the `PORTS` column: only `agent` is published to your machine
(`0.0.0.0:8000->8000/tcp`). `vectordb` and `model` just list their container
ports with no host mapping — nothing outside the stack can reach them
directly, and nothing needs to. `agent` finds them by service name on
Compose's private network, same as before.

Now the actual point of this lab. Tear the whole stack down:

```bash terminal-id=host
docker compose down
```

And bring it back up:

```bash terminal-id=host
docker compose up -d
```

Compare that output with the first time you ran `docker compose up -d`.
Same services, same order, same result — no drift, no "wait, what did I run
last time?" That's what a reproducible environment buys you: `compose.yaml`
is the environment, not your memory of the commands you typed to build it.

One more thing before you move on — you've watched the stack come up three
times now, but never actually talked to it. `agent` published port `8000`,
and its `main.py` has a `/chat` endpoint. Call it:

```bash terminal-id=host
curl -s -X POST "http://localhost:8000/chat?message=hello%20from%20compose"
```

Give it a moment — that pause is standing in for a real round trip to a local
model. When it answers, that's the real, if minimal, payoff: a live HTTP call
into the container Compose just started for you, returning the (deliberately
simple) response its LangGraph node produces. The stub logic doesn't matter —
what matters is that a request from *outside* the stack, through the one
published port, reached a process that can, from the inside, already resolve
`vectordb` and `model` by name.

It's also the seed of a problem the next module picks up: that guarantee
holds because a human read this page and typed these commands in order. What
happens to "same file, same result" once an AI agent is the one running
them instead?
