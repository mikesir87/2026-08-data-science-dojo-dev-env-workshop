<!-- layout: section -->

# Compose isolates a whole app, not just one process

One declarative file for every process your app needs — and how they connect.

---

<!-- layout: split -->

# One `docker run` per service gets old fast

<!-- region -->

:tag[Before]{accent=red}

```bash
# Build the container image for the agent
docker build -t agent .

# Deploy everything
docker network create agent-net
docker run -d --name vectordb --network agent-net qdrant/qdrant
docker run -d --name model --network agent-net ollama/ollama
docker run -d --name agent --network agent-net -p 8000:8000 agent
# ...remember the network, the ports, the env vars,
# in order, every time, on every machine.
```

<!-- region -->

:tag[After]{accent=green}

```yaml filename="compose.yaml"
services:
  agent:
    build: .
    ports:
      - 8000:8000
  vectordb:
    image: qdrant/qdrant
  model:
    image: ollama/ollama
```

```bash
docker compose up
```

---

# Declare it once, get it every time

:::card{label="One file" accent=blue}
`compose.yaml` describes every process your app needs and how they talk to each other.
:::

:::card{label="One command" accent=blue}
`docker compose up` builds or pulls, wires the network, and starts everything in the right order.
:::

:::card{label="Same result" accent=blue}
Whoever runs it — you, a teammate, CI — gets the identical stack. That's reproducibility.
:::

---

<!-- layout: quote -->

> A `compose.yaml` is the whole environment, in one file, in git.

Next: the actual stack you'll build today.
