# CIS & Russia News Headlines Dataset (daily CSV)

A daily, **deduplicated** dataset of the most important news headlines from **Russia, Ukraine, Belarus, Kazakhstan, Uzbekistan, Kyrgyzstan, Tajikistan, Armenia, Georgia, Azerbaijan, Moldova**, plus Poland, Germany, Spain and the US.
The data is collected from 780+ local news sites. A new file is added every day at ~01:00 UTC.

Use cases: NLP / LLM fine-tuning and evaluation on Russian-language news, topic modeling, media monitoring research, OSINT, regional news analysis, event detection, and news classification benchmarks.

## Format

`data/YYYY/MM/YYYY-MM-DD.csv` contains the top 100 stories per country for that UTC day, ranked by importance. Duplicate reports of the same story are merged.

| column | description |
|---|---|
| `published_at` | ISO 8601, UTC |
| `country` | ISO 3166-1 alpha-2 (RU, KZ, UZ, …) |
| `region` | ISO 3166-2 for Russian regions (RU-MOW, RU-SPE, RU-TA, …), when known |
| `lang` | language of the source (ru, uk, kk, uz, hy, ka, en, …) |
| `topic` | topic/subtopic, e.g. `politics/elections`, `economy/finance`, `incidents/fire` |
| `importance` | 0–100 importance score |
| `source` | publication name |
| `title` | headline |
| `url` | link to the original article |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/Gnevilkoko/cis-news-headlines-dataset/main/data/2026/12/2026-12-13.csv")
df[df.country == "KZ"].head()
```

## Need more?

This dataset is a free sample. The **[Gazetka News API](https://news.scan-dish.tech/en/?utm_source=github&utm_medium=dataset&utm_campaign=dataset)** provides:

- every article (30,000+ per day), not just the top 100
- full text and summaries
- real-time access with filters by country, Russian region, topic, keyword and importance
- webhooks, RSS, and an MCP server for AI agents

It has a 24-hour free trial.

Hourly human-readable pages and RSS are at [cis-news-today](https://gnevilkoko.github.io/cis-news-today/).

Python: `pip install git+https://github.com/Gnevilkoko/gazetka-python` gives you a `gazetka` CLI and client.

## License

The dataset structure and metadata (topics, regions, importance, dedup) are released under CC BY 4.0. Headlines and linked articles belong to their publishers. The dataset contains only headlines and links, for research and indexing purposes.
