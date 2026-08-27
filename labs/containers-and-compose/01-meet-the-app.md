# Meet the app

The stack you're building today is a small AI agent with two dependencies it
hasn't met yet:

- **`agent`** — a FastAPI app wrapping a one-node LangGraph graph. It's a
  stub — the logic doesn't matter for this lab — but it's a real container
  that will need a vector DB and a model server to actually be useful.
- **A vector DB** it will store and search embeddings in.
- **A model server** it will call instead of a hosted API.

Only the first one exists in `compose.yaml` right now. Have a look around
before you add the other two.

```bash terminal-id=host
ls
```

```bash terminal-id=host
cat app/main.py
```

```bash terminal-id=host
cat requirements.txt
```

The `agent` service isn't a published image like the two you're about to add —
it has to be built. This `Dockerfile` is the recipe: start from a slim Python
base, install the dependencies, copy the app in, and run it with `uvicorn`.

```bash terminal-id=host
cat Dockerfile
```

```bash terminal-id=host
cat compose.yaml
```

Notice `compose.yaml` doesn't repeat any of that — it just says `build: .` and
points at this directory. Compose finds the `Dockerfile` on its own.

One service, one file. Ask Compose itself what it thinks that file means —
`config` resolves and prints the fully-merged definition, the same thing
Compose would actually build and run from:

```bash terminal-id=host
docker compose config
```

Notice what's *not* there yet: no `vectordb`, no `model`. That's what you're
adding next.
