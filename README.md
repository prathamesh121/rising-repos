# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2027-01-01)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) | C | 9,077 |
| 2 | [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) | JavaScript | 6,343 |
| 3 | [zhinea/tinydroid](https://github.com/zhinea/tinydroid) | Rust | 5,287 |
| 4 | [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) | Python | 5,194 |
| 5 | [everettjf/PocketNT](https://github.com/everettjf/PocketNT) | C++ | 5,189 |
| 6 | [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) | Kotlin | 3,625 |
| 7 | [constantterm/gln](https://github.com/constantterm/gln) | Lean | 3,135 |
| 8 | [mino-minomushi/NatuPy](https://github.com/mino-minomushi/NatuPy) | Python | 2,466 |
| 9 | [rysana-os/ftlc](https://github.com/rysana-os/ftlc) | C++ | 2,329 |
| 10 | [colombo-77/Trapman](https://github.com/colombo-77/Trapman) | JavaScript | 2,304 |

[Full report](data/2027/01/2027-01-01.md)
