# Proud Cat, Obvious Crime Scene

[![make.fun bounty](https://make.fun/badge/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8.svg)](https://make.fun/bounty/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8)
[![rank](https://make.fun/badge/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8/auliazqva/proud-cat-crime-scene/rank.svg)](https://make.fun/bounty/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8/auliazqva/proud-cat-crime-scene/reward.svg)](https://make.fun/bounty/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8)

A wordless, funny illustration for the make.fun bounty
**"Proud Cat, Obvious Crime Scene: Wordless Picture Contest"**:
a house cat sitting proudly beside an overturned flowerpot and a spilled
coffee mug, wearing the serene face of a cat that has done nothing wrong.
No caption — the smug expression, the soil spill, the muddy paw-print
trail and the leaf stuck on the cat's head tell the whole story.

## How it works

`main.py` draws the scene programmatically in a flat vector-like style
using **only the Python standard library** (no Pillow): a small scanline
rasterizer fills polygons, ellipses and stroke ribbons on a 2x
supersampled buffer, box-downscales for anti-aliasing, and writes the PNG
with `zlib` + `struct`.

It writes a 1024x1024 PNG to `$MAKEFUN_OUTPUT_DIR/entry.png`
(default `/output/entry.png`).

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
