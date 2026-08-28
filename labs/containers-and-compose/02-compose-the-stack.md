# Compose the stack

Two services to add, both dead simple — you're not building `vectordb` and
`model`, you're just pointing at published images:

- **`vectordb`** — [`qdrant/qdrant`](https://hub.docker.com/r/qdrant/qdrant).
- **`model`** — [`ollama/ollama`](https://hub.docker.com/r/ollama/ollama).

Look back at `agent`'s environment variables: `QDRANT_URL=http://vectordb:6333`
and `OLLAMA_URL=http://model:11434`.

`vectordb` and `model` aren't IP addresses or `localhost` — they're the
**service names** you're about to give these two blocks below. Compose puts
every service in the stack on the same private network and gives each one
DNS: any container in `agent-stack` can reach `vectordb` just by using the hostname
"vectordb." That's also why neither one needs a `ports:` entry — a published
port (like `agent`'s `8000:8000`) is for reaching a container from *outside*
the stack, from your machine. `agent` is the only thing outside callers need
to reach; `vectordb` and `model` only ever need to be reachable from `agent`,
over that same private network, by name.

Save the updated file — this overwrites `compose.yaml` with all three
services defined:

```yaml save-as=compose.yaml
name: agent-stack

services:
  agent:
    build: .
    ports:
      - "8000:8000"
    environment:
      - QDRANT_URL=http://vectordb:6333
      - OLLAMA_URL=http://model:11434

  vectordb:
    image: qdrant/qdrant

  model:
    image: ollama/ollama
```

Confirm Compose sees all three:

```bash terminal-id=host
docker compose config --services
```

Now bring the whole stack up in one command:

```bash terminal-id=host
docker compose up -d
```

One file, one command — three isolated, connected processes.
