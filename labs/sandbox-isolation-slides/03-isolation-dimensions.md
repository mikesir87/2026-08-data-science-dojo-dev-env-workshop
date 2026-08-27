<!--
layout: split
-->

# Three isolation dimensions

<!-- region -->

:::card{label="1 · Filesystem"}
The agent's view of disk is scoped to its workspace, not your whole machine.
:::

<!-- region -->

:::card{label="2 · Credentials"}
Secrets are injected at the network layer. The agent's process never holds
the raw token.
:::

<!-- region -->

:::card{label="3 · Network"}
An allow/deny policy per domain — default-deny unless explicitly opened.
:::

Note: One slide overview, then one slide each on the details.

---

<!--
layout: split
-->

# Filesystem isolation

<!-- region -->

- The agent's workspace *is* the whole visible disk — not a permission it
  has to respect, a boundary it can't see past
- Paths outside the workspace simply don't exist to it
- Files *inside* the workspace stay fully readable and writable — this isn't
  a lockdown, it's a scope

<!-- region -->

```bash filename="sandbox terminal"
$ cat /home/other-project/secrets.env
cat: /home/other-project/secrets.env: No such file or directory
```

Note: No special "permission denied" wrapper needed — the path is outside the
mount, so as far as the agent's process can tell, it never existed.

---

<!--
layout: split
-->

# Credential isolation

<!-- region -->

- Secrets are injected at the network/proxy layer — for example, Git HTTPS
  auth
- The agent's process never holds the raw token, so it can't leak, log, or
  paste what it never had
- The credential is set up once, from the **host** — never typed inside the
  sandbox

<!-- region -->

```bash filename="host terminal"
$ sbx secret set github --sandbox my-agent \
    -t "$(gh auth token)"
```

```bash filename="sandbox terminal"
$ cat ~/.git-credentials
cat: ~/.git-credentials: No such file or directory

$ git push
...
   a1b2c3d..d4e5f6a  main -> main
```

Note: Two different terminals, deliberately — the host sets the secret up, the
sandbox authenticates without ever seeing it.

---

<!--
layout: split
-->

# Network control

<!-- region -->

- Every outbound call is checked against a per-domain allow/deny policy
- **Default-deny** — a domain has to be explicitly opened before the agent
  can reach it
- A block returns the same structured response every time: scriptable,
  auditable, no guessing

<!-- region -->

:::card{label="Every blocked call" accent=neutral variant=outline}
Same shape, every time — an HTTP 403 with a body that says exactly why.
:::

Note: Set this up, then hand off to the live demo — don't spoil the exact 403
body here.
