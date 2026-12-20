# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2026-12-20)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Python | 35,548 |
| 2 | [anthropics/rattle](https://github.com/anthropics/rattle) | Rust | 24,433 |
| 3 | [the-shop/mitnc](https://github.com/the-shop/mitnc) | - | 9,702 |
| 4 | [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | C | 7,033 |
| 5 | [saadkamal/opensky](https://github.com/saadkamal/opensky) | JavaScript | 6,481 |
| 6 | [azakhary/humanoit](https://github.com/azakhary/humanoit) | JavaScript | 5,133 |
| 7 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Rust | 4,340 |
| 8 | [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | JavaScript | 2,375 |
| 9 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | Python | 2,160 |
| 10 | [emberian/swarmholler](https://github.com/emberian/swarmholler) | Python | 1,845 |

[Full report](data/2026/12/2026-12-20.md)
