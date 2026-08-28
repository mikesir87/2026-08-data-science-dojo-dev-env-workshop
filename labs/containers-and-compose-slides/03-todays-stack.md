<!-- layout: section -->

# Today's stack

An agent, a vector database, and a model server — three containers, one file.

---

<!-- layout: stats -->

# Three containers, one `compose.yaml`

:::stat{value="agent"}
<br />
FastAPI + LangGraph — the app logic, exposed over HTTP
:::

:::stat{value="vectordb"}
<br />
Qdrant — stores embeddings for retrieval
:::

:::stat{value="model"}
<br />
Ollama — serves the local model the agent calls
:::

---

<!--
layout: split
columns: 1 1
-->

# `vectordb` and `model` are already images. `agent` isn't — yet.

<!-- region -->

```dockerfile filename="Dockerfile"
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

<!-- region -->

:::card{label="Recall" accent=blue}
"An image is what makes it portable" — this is the file that builds one.
`compose.yaml`'s `build: .` for `agent` points straight at it.
:::

---

<!--
layout: split
columns: 3 2
-->

# One file, same result for every teammate

<!-- region -->

```yaml filename="compose.yaml"
services:
  agent:
    build: .
    ports:
      - 8000:800
  vectordb:
    image: qdrant/qdrant
  model:
    image: ollama/ollama
```

<!-- region -->

:::card{label="The payoff" accent=green}
`docker compose up` gives you — and every teammate, and CI — the exact same three containers, wired the same way, every time.
:::

---

# Reproducible for you. What about for an agent?

One file, `docker compose up`, same result for every human on the team.

But the same problem gets harder once an AI agent — not a person — is the one typing the commands. That's module 2.

---

<!--
layout: split
columns: 1 1
-->

# Watch it come up

<!-- region -->

```bash terminal-id=demo
docker compose up -d
```

Three containers, one command, wired together.

<!-- region -->

::terminal{id=demo height=500}

---

<!-- layout: quote -->

> The whole point of this module: one file, one command, a reproducible AI app.

Now you build it yourself.
