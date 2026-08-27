<!--
layout: split
-->

# What changes when the operator is an LLM instead of a human

<!-- region -->

:::card{label="Behavior" accent=red}
Runs commands it wasn't told to
:::

<!-- region -->

:::card{label="Behavior" accent=red}
Moves faster than a human would notice
:::

<!-- region -->

:::card{label="Behavior" accent=red}
Can't be assumed to know which secrets are sensitive
:::

Note: Grounded, not alarmist — these are just true properties of an autonomous
operator, not a claim that agents are malicious.

---

<!--
layout: stats
-->

# Docker Sandboxes draw the boundary in three places

:::stat{value="3" label="isolation dimensions"}
Filesystem, credentials, and network — each enforced independently.
:::

Note: Bridge slide into the concept, then the three dimensions that follow.
