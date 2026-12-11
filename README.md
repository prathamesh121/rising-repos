# Rising Repos

A daily snapshot of the most-starred GitHub repositories created in the last 7 days, built from the [GitHub search API](https://docs.github.com/en/rest/search). Each day's top 25 is saved to `data/YYYY/MM/YYYY-MM-DD.md`, so you can look back at what was trending on any date.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Today (2026-12-11)

| # | Repo | Language | Stars |
|---|---|---|---|
| 1 | [larpcity/larp](https://github.com/larpcity/larp) | HLSL | 16,049 |
| 2 | [tiann/iDroid](https://github.com/tiann/iDroid) | C++ | 7,901 |
| 3 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | JavaScript | 6,202 |
| 4 | [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 4,800 |
| 5 | [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | Python | 4,343 |
| 6 | [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | Python | 3,399 |
| 7 | [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) | Python | 3,372 |
| 8 | [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | HLSL | 3,282 |
| 9 | [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) | C++ | 2,992 |
| 10 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | TypeScript | 2,601 |

[Full report](data/2026/12/2026-12-11.md)
