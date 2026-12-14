# Loaf Achieved: A Flour-Dusted Robot's First Sourdough

![make.fun](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)
![rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/Namskuy/loaf-achieved/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/Namskuy/loaf-achieved/reward.svg)

Entry for the make.fun bounty
[Loaf Achieved: A Flour-Dusted Robot's First Sourdough](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7).

## The scene

A tiny, earnest kitchen robot has lost its fight with a bag of flour —
apron and face dusted white, one glowing eye squinting with pride, the
other wide and sparkling. It stands tiptoe on the overturned, still-spilling
flour sack, using the enemy as a winner's podium, counter-leaning under a
hilariously lopsided sourdough loaf bigger than itself. The loaf sags over
the edge of its board; a floury handprint wiped on its apron pocket signs
the victory. Warm window light, a glowing oven, steam curling off the crust:
one glance, one punchline.

## How it works

`main.ts` is a deterministic, dependency-free rasterizer (Node standard
library only): signed-distance shapes with analytic anti-aliasing, painted
in order, encoded with its own PNG writer. It writes one 1024×1024 PNG to
`$MAKEFUN_OUTPUT_DIR/entry.png` (falling back to `/output/entry.png`).
No network, no assets, no randomness — the same bytes every run.

See `FUNNEL.md` for the concept funnel (30 → 12 → 6 → 3 → 1) behind the scene.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts   # Node 22+
# writes /tmp/out/entry.png (1024×1024)
```

MIT licensed; see `LICENSE`.
