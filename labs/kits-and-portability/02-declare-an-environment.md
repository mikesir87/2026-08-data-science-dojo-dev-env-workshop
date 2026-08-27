# Declare an environment

A kit shapes one ingredient. `.sbxenv.yaml` is where you declare the whole
recipe: which agent runs in the sandbox, which kits get layered in, and which
ports get published back to your machine. One file, checked into the repo,
so `sbx env run` produces the same sandbox for anyone (or anything) that
clones it.

You already have a kit worth using: `hello-cli`, the one you just inspected.
This is where it stops being a folder you looked at and starts being part of
an actual environment.

## Write it

Save this as `.sbxenv.yaml`:

```yaml save-as=.sbxenv.yaml
schemaVersion: "1"
agent: claude
kits:
  - ./kits/hello-cli
ports:
  - sandbox: 5173
    host: 5173
```

Click **Save**, then check it landed in the filesystem:

```bash terminal-id=host
cat .sbxenv.yaml
```

`./kits/hello-cli` — a local path, not a registry reference or a git URL.
Kits don't have to live anywhere special; this one's sitting right next to
`.sbxenv.yaml` in this same repo.

## Bring it up

One command resolves every kit in the list, builds the sandbox, and — because
`agent: claude` is set — drops you straight into a Claude session inside it:

```bash terminal-id=host
sbx env run
```

## Use it

That session isn't empty. `hello-cli`'s setup script already ran, and the
`say-hello` skill it installed is sitting in `/home/agent/.claude/skills/` —
the exact file you read back in the last section. Ask for it by name and
watch the agent reach for the tool the kit gave it:

```prompt terminal-id=host
Say hello to the workshop using whatever tool you have for that.
```

That's the whole story end to end: a kit declared what a sandbox should
contain, `.sbxenv.yaml` declared which kits a sandbox should have, one
command resolved both, and the skill the kit installed is what the agent
just used to answer you. Type `/exit` when you're done looking around.

`agent`, `kits`, and `ports` are the entire surface of the format — and you
just watched all three matter. Someone still has to run `sbx env run`, but
what they get back is identical whether they open it themselves in
code-server or VS Code, or point an agent at it instead, like you just did.
