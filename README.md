# Draw the Cutest Puppy — Biscuit the Golden Retriever Puppy

[![Competition](https://make.fun/api/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/badge)](https://make.fun/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
[![Rank](https://make.fun/api/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/rank/badge)](https://make.fun/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
[![Reward](https://make.fun/api/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/reward/badge)](https://make.fun/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)

Entry for [Draw the Cutest Puppy](https://make.fun/competitions/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8) on make.fun ($2 winner-takes-all).

## The entry

`main.py` (Python 3.13, stdlib only, no network) draws an original
illustration of "Biscuit", a golden retriever puppy, and writes it to
`/output/entry.png` (1024×1024 PNG, deterministically — two runs are
byte-identical).

Biscuit sits on a sage-green blanket in a sunny garden: huge head tilted
slightly, big dark-brown glossy eyes looking straight at the camera, long
floppy golden ears, cream muzzle, tiny pink tongue peeking out, red collar
with a round gold tag, front paws tucked together, tail curling out with a
cream tip, and a small pink butterfly on one ear.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (~32 KB, 1024x1024)
```

## Files

- `main.py` — the entry program (draws the PNG with a hand-written PNG encoder)
- `STRATEGY.md` — the concept and why it should win on the judge brief
- `REVIEW.md` — mock-judge review (Gemini) and revision notes
- `LICENSE` — MIT
