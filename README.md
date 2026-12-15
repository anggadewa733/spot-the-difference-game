# Twin Peeks — Spot the Difference

A complete, original spot-the-difference game that runs in the browser from
its own files. Two near-identical pictures sit side by side; a handful of
details have quietly changed in the right-hand one. Find them all.

![Cozy Café, mid-game: three differences ringed, four still hiding](screenshots/01-cafe-midgame.jpg)

## Levels

| Level | Scene | Differences |
|---|---|---|
| 1 | Cozy Café | 7 |
| 2 | Sunny Harbor | 6 |
| 3 | Moonlit Garden | 8 |

![Sunny Harbor](screenshots/02-harbor.jpg)
![Moonlit Garden](screenshots/03-garden.jpg)
![Level complete](screenshots/04-level-complete.jpg)

## How to play

- **Mouse / touch:** click (or tap) a spot that differs, in either picture.
  A green ring marks the difference on both panels; a red ✕ marks a miss.
- **Keyboard:** arrow keys move the aiming ring, `Enter` guesses, `H` spends
  a hint, `R` restarts the level, `1`–`3` jump between levels.
- The HUD tracks how many differences are **found**, how many are **still
  hiding**, the timer, your score, and your misses.
- Scoring: +100 per find, −25 per miss, −50 per hint (3 per level), plus a
  speed bonus for finishing under par. Finish a level to earn 1–3 stars.
- Deep links open a level mid-game, e.g. `index.html#level=2&found=3&time=42`.

## Run it

No build step and no network: open `game/index.html` in a desktop browser,
or serve the folder:

```sh
node serve.ts            # http://localhost:4173
```

All artwork is original and drawn in code as inline SVG — each level is one
scene function rendered twice, once plain and once with its differences
applied. Sound effects are synthesized with WebAudio; there are no image,
font, or audio assets.

## Hand-in program

`main.ts` at the repository root is the make.fun kit starter: it copies
`game/` and `screenshots/` to the output directory (`/output`, or
`MAKEFUN_OUTPUT_DIR` outside the grader) and writes `dossier.json` with
`buildDossier` from `vendor/makefun-game.ts` (the kit copy, unchanged).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/mf-out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
