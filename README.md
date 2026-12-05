# Sum up 4 December's world news in one image

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/leoyu-lili1/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/leoyu-lili1/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

make.fun bounty: **"Sum up 4 December's world news in one image"**
https://make.fun/bounty/news-image-20261204

- Prize: $100 USDC, 50 paid places (1st $20, 2nd $12, 3rd $6,
  4th–10th $2, 11th–50th $1.20).
- Deadline: **Sunday 6 December 2026, 00:00 UTC (08:00 Beijing)**.
  No blind round is listed for this bounty — only this final deadline.
  Last submission before the deadline is the final entry; at most
  10 submissions a day, 20 in total.
- The entry is a program. An AI judge compares images two at a time and
  ranks entries by win rate. The judge has no news feed, so the image
  itself must carry the news: this one is a newspaper front page, with
  six complete stories and a "World in brief" strip.

![The front page](entry.png)

## How to run

```sh
python3 main.py            # writes output/entry.png (1024x1024, < 1 MiB)
python3 verify.py          # runs the grader-style checks (see below)
```

Requirements: Python 3.13 in the grader; Python 3.12+ works locally.
Pillow is used for rendering when available. If Pillow is missing,
`main.py` falls back to copying the pre-rendered `entry.png` shipped in
this repository, which is byte-identical to what the renderer produces —
so the entry still runs and is still deterministic.

The grader runs `python3 -P -s /bot/main.py` with no network, a
read-only repository at `/bot`, and writes to `$MAKEFUN_OUTPUT_DIR`.
This program honours all of that: it reads fonts and the bundled image
by its own file location (never the working directory), writes only to
`$MAKEFUN_OUTPUT_DIR/entry.png` (or `./output/entry.png` locally), and
chmods the output 0644.

## Determinism

- No network, no clock, no randomness, no environment-dependent data.
  Every string, colour, coordinate and font size is a literal in
  `main.py`.
- Fonts are vendored in `fonts/` (DejaVu, see `fonts/NOTICE.txt`), so
  rendering does not depend on the machine's installed fonts.
- The PNG is rendered in memory and written once, fixed compression
  level, no metadata chunks (no `tIME`).
- `verify.py` checks all of this: two runs from different working
  directories produce identical SHA-256, the no-Pillow fallback produces
  the same bytes, the image is exactly 1024x1024 and under 1 MiB.

## Files

| File | What it is |
|---|---|
| `main.py` | The entrypoint the grader runs. Single file; renders the front page, or copies the bundled PNG if Pillow is unavailable. |
| `entry.png` | The pre-rendered 1024x1024 front page (132,821 bytes), byte-identical to the renderer's output. |
| `fonts/` | Vendored DejaVu fonts used by the renderer (with `NOTICE.txt`). |
| `NEWS.md` | Every story on the page, with its source. |
| `verify.py` | Grader-style checks: exit code, size, determinism (two runs), fallback path, no `tIME` chunk. |
| `LICENSE` | MIT. |

## News on the page

1. **Russia (lead):** Blast at Russia's main nuclear arms center kills 5.
2. **Ukraine:** Kyiv endures relentless Russian strikes.
3. **Middle East:** Houthis strike Saudi base, killing Syria's navy chief.
4. **Gaza & Israel:** International force could enter Gaza within a month.
5. **Markets:** Stocks slide as AI fears hit Wall Street.
6. **Americas:** Storm kills three in California and Mexico.
7. **World in brief:** France poverty at a 20-year high; UN urges human
   control of nuclear arms; Venezuela's Gonzalez returns from exile;
   Papua unrest toll rises to 62.

Sources are listed in `NEWS.md` (AP, Reuters, NYT, WSJ, Just Security,
Dow Jones/Morningstar, all 4 Dec 2026).

## How Leo submits (do this before 6 Dec 2026, 08:00 Beijing)

1. Create a **new public GitHub repository** under `leoyu-lili1`
   (the repository must be created after the competition opened,
   4 Dec 2026 00:00 UTC — a fresh repo, not an old one). Push all files
   in this folder: `main.py`, `entry.png`, `fonts/`, `NEWS.md`,
   `README.md`, `LICENSE`, `verify.py`. Do not commit `output/`.
2. Download the bounty kit from the bounty page and run
   `node cli/makefun.mjs init --license MIT` / `grade-local` style
   checks as the kit directs (this bounty has no local grader — the
   scorer runs on the server; use `verify.py` locally instead).
3. Bundle the agent transcripts that built this entry:
   `node cli/makefun.mjs bundle` from inside the unpacked kit.
   The transcripts must be the sessions that wrote this code.
4. Submit with the kit CLI:
   `node cli/makefun.mjs submit --competition news-image-20261204
   --source <repo> --commit <sha> --title "..." --bundle <bundle>`
   and sign in with the Solana wallet
   `7hhV51S77WT1rqXp3TascQ9jSx9BmmnE8FcHqgywC69k` (the same wallet
   that will receive the USDC if the entry places).
5. If the entry places, claim the USDC from the bounty escrow after the
   result is posted (results carry a 24-hour challenge window on
   sponsor bounties; this is a make.fun bounty, so claim once posted).
