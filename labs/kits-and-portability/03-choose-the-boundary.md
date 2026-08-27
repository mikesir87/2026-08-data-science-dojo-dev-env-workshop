# Choose the boundary

You now have both halves of this workshop's toolbox: **containers** isolate a
process, and **sandboxes** isolate an environment — and an actor, human or
AI, operating inside it. The hard part isn't knowing the definitions. It's
picking the right one under time pressure.

Below are three situations. For each, decide: does this need a container, or
a sandbox? Type your answer — `choose container` or `choose sandbox` — and
press **Run** to see whether your reasoning holds up. Work through them in
order; each `choose` applies to the scenario you're currently on.

## Scenario 1

You're standing up your app's Postgres database for local development.

```bash terminal-id=host
choose container
```

```bash terminal-id=host
choose sandbox
```

*(Run whichever one you believe — the terminal will tell you what it thinks either way.)*

## Scenario 2

You're letting an AI agent refactor your code and run your test suite,
with permission to edit files and execute commands however it sees fit.

```bash terminal-id=host
choose container
```

```bash terminal-id=host
choose sandbox
```

## Scenario 3

You're onboarding a new teammate and want to hand them a ready-to-code
environment on their first day.

```bash terminal-id=host
choose container
```

```bash terminal-id=host
choose sandbox
```

## The rule of thumb

One process, one dependency, one known job → **container**. A whole actor
operating with broad capabilities — a dev environment, a human, an agent —
→ **sandbox**. Everything else in this workshop is a variation on that one
decision.
