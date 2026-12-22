# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2026-12-22)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Python | 40,098 |
| 2 | [anthropics/rattle](https://github.com/anthropics/rattle) | Rust | 31,429 |
| 3 | [the-shop/mitnc](https://github.com/the-shop/mitnc) | - | 21,870 |
| 4 | [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | C | 10,528 |
| 5 | [azakhary/humanoit](https://github.com/azakhary/humanoit) | JavaScript | 6,780 |
| 6 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Rust | 5,384 |
| 7 | [GuangYiDing/OPPO-Pad-Mini-macOS-Release](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release) | C++ | 3,278 |
| 8 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | Python | 3,032 |
| 9 | [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | JavaScript | 2,621 |
| 10 | [21ar/open-ui](https://github.com/21ar/open-ui) | Swift | 2,582 |

[Full report](data/2026/12/2026-12-22.md)
