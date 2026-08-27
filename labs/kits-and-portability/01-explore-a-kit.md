# Explore a kit

In the last module, you saw what a Docker Sandbox is: a boundary around an
actor — human or agent — with its own filesystem, credentials, and network
rules. A **kit** is how you shape what's *inside* that boundary before anyone
(or anything) sets foot in it. A kit bundles files, setup steps, and
configuration that get applied when the sandbox is created.

Kits range from trivial to rich. The simplest kit does one small thing —
install a CLI tool, drop in a skill file. A richer kit composes several
concerns at once. You'll see a real example of a rich, composed kit set
(four of them, layered together) in the next section.

## Look inside a kit

This lab seeded a tiny example kit under `kits/hello-cli/`. Take a look
around — `ls` and `cat` work here just like a real shell:

```bash terminal-id=host
ls kits/hello-cli
```

Every kit needs one required file: `spec.yaml`, the manifest. Without it,
this is just a folder of files — `spec.yaml` is what makes it a kit at all:

```bash terminal-id=host
cat kits/hello-cli/spec.yaml
```

`kind: mixin` means this kit layers onto whatever sandbox it's attached to,
rather than defining one from scratch.

Everything else a kit ships has to live under `files/`, in one of exactly
two places: `files/home/` lands in `/home/agent/`, `files/workspace/` lands
in the project workspace. There's no third option and no custom path —
that's the whole convention. This kit only uses `home/`:

```bash terminal-id=host
ls kits/hello-cli/files/home
```

Its `setup.install` step runs a script that got deployed right along with
everything else under `files/home/`:

```bash terminal-id=host
cat kits/hello-cli/files/home/setup.sh
```

And the skill file lands the same way — no separate config needed to say
where it goes, just its path under `files/home/`:

```bash terminal-id=host
cat kits/hello-cli/files/home/.claude/skills/say-hello/SKILL.md
```

That's the whole kit: a manifest, plus everything under `files/` deployed
into the sandbox at creation — a script that runs once, and a skill file
that lands in the agent's skills directory. Nothing exotic — a kit is just
files landed in the right place, plus a manifest declaring what it needs.

## Inspect it before you trust it

Before a kit gets attached to a sandbox, it's worth seeing what it's actually
going to do. `sbx kit inspect` reads a kit's manifest and reports its files
and the permissions it's asking for:

```bash terminal-id=host
sbx kit inspect hello-cli
```

Notice it asked for **no network, no ports**. A well-behaved kit only
declares what it needs — and now you have a way to check that before you
ever attach it to a sandbox that holds real credentials.
