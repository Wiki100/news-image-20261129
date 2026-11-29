# news-image-20261129

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/Wiki100/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/Wiki100/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

**The World in One Day — 29 November 2026.** One image summing up 29 November 2026's
world news as a newspaper front page: Myanmar's deadly airstrikes, Taiwan's local
elections, Spain's snap election, the blast near a school in Afghanistan, Black
Friday's record online sales, and Ukraine's Benghazi ship attack.

![The World in One Day — 29 November 2026](entry.png)

## The image

`entry.png` is 1024×1024 PNG. The four illustration panels (Myanmar, Taiwan, Spain,
Afghanistan) were generated as illustrations; all headlines, decks and the Black
Friday chart were rendered as crisp text on the page itself, so nothing in the
image is garbled AI text. Every story on the page is verified against a dated
source in [SOURCES.md](SOURCES.md) — six items, no more.

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to the output
directory and prints any gate limit the picture is past (file size, pixel
dimensions) on stderr:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Bounty

- Competition: [news-image-20261129](https://make.fun/bounty/news-image-20261129)
- Prize: $100 total, 50 places (1st $20) — USDC on Solana
- Entries close: 1 December 2026, 08:00 CST (2026-12-01T00:00:00Z)
- Result due: 15 December 2026
