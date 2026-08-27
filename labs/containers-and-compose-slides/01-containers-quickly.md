<!-- layout: section -->

# Containers, quickly

The five-minute review — not the point of today, just the floor we're building on.

---

<!-- layout: split -->

# A container is an isolated process, not a VM

<!-- region -->

:::card{label="A VM" accent=neutral}
- Its own kernel
- Boots an entire OS
- Heavyweight, minutes to start
:::

<!-- region -->

:::card{label="A container" accent=blue}
- Shares the host kernel
- Just an isolated process
- Lightweight, starts in milliseconds
:::

---

# An image is what makes it portable

A container **runs** from an image — a frozen, versioned filesystem plus the command to start.

Same image, any machine, same result. That's the whole trick: "works on my machine" becomes "works everywhere this image runs."

---

<!-- layout: quote -->

> Containers solved "works on my machine" for one process at a time.

**The problem today's app has:** it isn't one process.
