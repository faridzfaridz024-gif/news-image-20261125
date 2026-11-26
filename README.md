# The World Today — 25 November 2026

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/faridzfaridz024-gif/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/faridzfaridz024-gif/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

A single 1024×1024 poster summing up Wednesday, 25 November 2026 in world
news, built for the make.fun `news-image-20261125` competition (program/v1).

## The six stories

- **Hero — Trade / Top story:** US proposes new tariffs on 14 trading
  partners — headline rates of 20–40%, China capped at 20% (rising to 40%
  if the trade truce fails); a public hearing is set for 25 January.
- **Middle East:** Iran says two tankers hit mines near Hormuz — Iran's
  Revolutionary Guards say two tankers exploded after hitting sea mines in
  the Strait of Hormuz; the claim is unconfirmed.
- **Asia:** Pakistan's first astronaut reaches China's space station —
  Muhammad Zeeshan Ali flies on Shenzhou-24, the first foreign astronaut
  on Tiangong and the first Pakistani in orbit.
- **Technology:** Huawei convicted on 10 of 12 charges in Brooklyn — a
  federal jury finds Huawei guilty of bank and wire fraud, sanctions
  violations and trade-secret theft; sentencing is set for 14 September 2027.
- **Africa:** At least 31 dead in Cairo fuel tanker fire — a fuel tanker
  overturns and burns on Cairo's Ring Road in Warraq, killing at least 31
  and injuring 21; more than 24 vehicles burn.
- **Europe:** Poland to set up no-fly zone on Ukraine border — Poland
  announces a no-fly zone along its eastern border after three missiles
  land in Poland and a Russian drone enters its airspace.

The selection spans regions and fields: trade, the Middle East, Asia,
technology, Africa, and Europe — six stories, six regions.

## How it was built

- `poster.html` — the authored 1024×1024 layout: masthead with the date,
  a hero photo with a dark caption bar, five story rows with coloured region
  tags, bold headlines and one-line summaries, and a sources footer.
- `hero.jpg` — an AI-generated image of a container cargo port at dusk
  (a cargo ship loaded with shipping containers, cranes, no close-up faces,
  no text).
- `entry.png` — a headless-Chromium screenshot of `poster.html` at
  1024×1024 (600,266 bytes, RGB, ≤1 MiB).
- `main.ts` — the program. It is a pure copy program: it validates that
  `entry.png` starts with the PNG magic bytes, then copies it to
  `$MAKEFUN_OUTPUT_DIR/entry.png` and verifies the copy is byte-identical
  (same size). It uses only the Node 22 standard library, makes no network
  calls, and is deterministic — two runs produce byte-identical output.

## Checks passed

- 300 px downscale legibility: the date is the most prominent element; the
  hero caption, headlines, region tags and summaries stay readable; no
  garbled text.
- PNG integrity: signature OK, every chunk CRC valid, IEND present, decodes
  fully, 600,266 B ≤ 1 MiB.
- `main.ts` run twice: byte-identical output, matching the repo `entry.png`.

Sources: Reuters, AP, Nature, Aviation Week — 25 November 2026.
