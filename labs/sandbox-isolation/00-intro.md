# Sandbox Isolation

Module 1 built a reproducible AI app with containers and Compose. This module
asks the harder question: what changes once an AI agent — not you — is the
one typing the commands into that environment?

A **Docker Sandbox** is Docker's answer: a disposable, policy-enforced
environment an agent operates *inside*, not a container wrapping one process.
You'll create one yourself in the next section, attach to the Claude session
running inside it, and then prompt that agent to try the things an
autonomous agent would actually try — reading outside its workspace,
reaching for a credential, calling out to the network. Whatever it can and
can't do, you'll see for real, not take on faith.

The sandbox will only ever see one directory: `workspace/`. That's the
entirety of what an agent inside it can see on disk — not because someone
told it to stay there, but because nothing else is mounted.

:filelink[workspace/config.yaml]{path="workspace/config.yaml"}
:filelink[workspace/notes.md]{path="workspace/notes.md"}

Four things this lab will make you feel, not just read about:

- Standing up a sandbox — and attaching to the agent inside it — is three
  commands
- The filesystem boundary is real, not a suggestion
- The agent can push code to a remote without ever holding a credential
- A blocked network call has one predictable shape you can diagnose from the
  output alone

Open the terminal on the right and start with the next section.
