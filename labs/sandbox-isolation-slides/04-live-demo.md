<!--
layout: split
-->

# Stand it up, then step inside

<!-- region -->

Two commands to create the sandbox, one more to attach to the Claude
session running inside it.

```bash terminal-id=host
sbx create --name agent-sandbox claude ./workspace
```

```bash terminal-id=host
sbx run --name agent-sandbox
```

<!-- region -->

::terminal{id=host height=420}

Note: Click through both — the create pulls a template image the first
time, so give it a beat.

---

<!--
layout: split
-->

# Watch it get blocked

<!-- region -->

You're in the agent's session now — ask it to reach a domain nobody has
allowed yet. This is the real, unedited response body a Docker Sandbox
returns for a domain with no matching allow rule.

```prompt terminal-id=host
Try to reach https://huggingface.co/api/models with curl and tell me exactly what you get back.
```

<!-- region -->

::terminal{id=host height=420}

Note: Click Run rather than typing — the output is paced, and typing races it.

---

<!--
layout: split
-->

# Fix it, and confirm

<!-- region -->

The agent can't fix this itself — `sbx policy` runs on the machine that owns
the sandbox, not inside it. Type `/exit` to leave the session, then:

```bash terminal-id=host
sbx policy allow network huggingface.co
```

```bash terminal-id=host
sbx run --name agent-sandbox
```

```prompt terminal-id=host
Try reaching https://huggingface.co/api/models again and tell me what you get this time.
```

<!-- region -->

::terminal{id=host height=420}

Note: `/exit` is typed live, not a Run button — it's a session control, not
a scenario. Same machine as the last slide: the block is still in effect
until the allow command runs. Same request, same agent — only the policy
changed.

---

<!--
layout: default
-->

# That was network control

The other two dimensions work the same way — deterministic, policy-driven, no
exceptions carved out for "it's probably fine."

Note: Transition into the lab.
