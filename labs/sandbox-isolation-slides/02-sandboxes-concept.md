<!--
layout: quote
-->

> Not a container wrapping one process. A boundary around an actor — and
> everything it does.

**Docker Sandboxes**

Note: This is the reframe. A sandbox isn't a smaller container; it's a different
shape of boundary, drawn around a whole operator's session.

---

<!--
layout: default
-->

# A disposable, policy-enforced environment the agent operates inside

- **Disposable** — thrown away when the task ends, so nothing lingers
- **Policy-enforced** — filesystem, credentials, and network are each scoped
  by rules you set, not by the agent's judgment
- **Inside-out** — the agent operates *inside* the boundary; it never sees
  what the boundary excludes

Note: "Inside-out" is worth pausing on — the agent isn't handed a walled garden
it could reason its way out of. The walls are the fact of the matter, not a
request.
