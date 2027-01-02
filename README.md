# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2027-01-02)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [zhinea/tinydroid](https://github.com/zhinea/tinydroid) | Rust | 6,242 |
| 2 | [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) | Python | 6,132 |
| 3 | [everettjf/PocketNT](https://github.com/everettjf/PocketNT) | C++ | 6,083 |
| 4 | [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) | Kotlin | 3,892 |
| 5 | [colombo-77/Trapman](https://github.com/colombo-77/Trapman) | JavaScript | 3,473 |
| 6 | [constantterm/gln](https://github.com/constantterm/gln) | Lean | 3,189 |
| 7 | [mino-minomushi/NatuPy](https://github.com/mino-minomushi/NatuPy) | Python | 3,046 |
| 8 | [chayanforyou/OpenScanner](https://github.com/chayanforyou/OpenScanner) | Kotlin | 2,807 |
| 9 | [anomalyco/bleed](https://github.com/anomalyco/bleed) | - | 2,804 |
| 10 | [indahcajames65/wan-video-cost-comparison](https://github.com/indahcajames65/wan-video-cost-comparison) | HTML | 2,242 |

[Full report](data/2027/01/2027-01-02.md)
