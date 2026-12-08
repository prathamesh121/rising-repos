# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2026-12-08)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 13,890 |
| 2 | [larpcity/larp](https://github.com/larpcity/larp) | HLSL | 11,857 |
| 3 | [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | C++ | 5,720 |
| 4 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | JavaScript | 3,539 |
| 5 | [openai/mcpfs](https://github.com/openai/mcpfs) | Rust | 3,270 |
| 6 | [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) | C++ | 2,341 |
| 7 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 1,926 |
| 8 | [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | Python | 1,872 |
| 9 | [paipiange/uncensored-nsfw-ai-zh](https://github.com/paipiange/uncensored-nsfw-ai-zh) | HTML | 1,412 |
| 10 | [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) | Lean | 1,398 |

[Full report](data/2026/12/2026-12-08.md)
