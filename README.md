# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2026-12-31)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [fursonek/smooth](https://github.com/fursonek/smooth) | Rust | 14,125 |
| 2 | [yetone/alma](https://github.com/yetone/alma) | Go | 8,463 |
| 3 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) | C | 8,348 |
| 4 | [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) | JavaScript | 5,834 |
| 5 | [zhinea/tinydroid](https://github.com/zhinea/tinydroid) | Rust | 4,295 |
| 6 | [everettjf/PocketNT](https://github.com/everettjf/PocketNT) | C++ | 4,178 |
| 7 | [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) | Python | 3,599 |
| 8 | [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) | Kotlin | 3,210 |
| 9 | [constantterm/gln](https://github.com/constantterm/gln) | Lean | 2,901 |
| 10 | [rysana-os/ftlc](https://github.com/rysana-os/ftlc) | C++ | 2,249 |

[Full report](data/2026/12/2026-12-31.md)
