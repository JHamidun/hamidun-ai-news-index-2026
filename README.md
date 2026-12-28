# Hamidun AI News Index 2026

Aggregate statistics on how AI news coverage changed in 2026, built from the 20,122 stories processed by [Hamidun AI News](https://news.hamidun.com/en/), a news portal in six languages. The dataset covers story volume by month, mentions of AI vendors and tools by quarter, translation coverage and AI crawler activity.

**Data as of:** 22 December 2026 · **Maintainer:** [Jemal Hamidun](https://hamidun.com/) · **Live index:** [news.hamidun.com/en/research](https://news.hamidun.com/en/research)

## Headline numbers

| Finding | Value |
|---|---|
| Claude, share of stories, Q2 to Q4 | 14.0% to 24.4% |
| OpenAI, share of stories, Q2 to Q4 | 21.1% to 19.7% |
| MCP, share of stories, Q2 to Q4 | 2.3% to 8.3% |
| Codex, share of stories, Q2 to Q4 | 2.8% to 8.3% |
| DeepSeek, share of stories, Q2 to Q4 | 2.2% to 6.5% |
| Raw items collected, stories processed | 102,493 and 20,122 |
| Language versions | 120,725 in 6 languages |
| Requests naming an AI bot, 7 Nov to 22 Dec | 614,601 |

Q4 runs to 22 December 2026. We compare it with Q2 because Q1 counts include many unpublished records, see [Known limitations](#known-limitations).

## What is in the repository

```
hamidun-ai-news-index-2026/
├── README.md
├── LICENSE
└── data/
    ├── benchmark_2026_stats.json    source of truth
    ├── monthly_volume.csv
    ├── vendor_by_quarter.csv
    ├── translations.csv
    └── ai_bot_requests.csv
```

The repository contains aggregates only. It has no article texts, IP addresses or user data. To read the stories themselves, use the public [llms.txt](https://news.hamidun.com/llms.txt), the [latest 500 articles in Markdown](https://news.hamidun.com/llms-full.txt) or the [JSON feed](https://news.hamidun.com/feed.json).

## Schema

### `benchmark_2026_stats.json`

| Key | Type | Meaning |
|---|---|---|
| `total_processed` | integer | Stories in the database, 20,122 |
| `total_raw` | integer | Raw items collected before selection, 102,493 |
| `original_count` | integer | Original pieces by the newsroom, 29 |
| `by_month` | `[month, stories]` | Stories by processing month. September 2026 is absent because nothing was processed |
| `by_category` | array | Empty in this release |
| `translations_by_lang` | `[lang, stories]` | Translated versions per language. Russian is the source text and is not listed |
| `vendor_mentions` | `[name, stories]` | Stories in 2026 that mention the name |
| `vendor_by_quarter` | `{name: [[quarter, stories]]}` | The same count by quarter for nine names |
| `avg_word_count` | `[words, minutes]` | Average story length and reading time |
| `top_viewed` | `[id, views, quality, date, headline]` | Twenty most-viewed stories, headlines in Russian |
| `ai_bot_hits` | `[name, requests]` | Requests by self-declared bot name |

### CSV files

| File | Columns |
|---|---|
| `monthly_volume.csv` | `month`, `stories` |
| `vendor_by_quarter.csv` | `name`, `quarter`, `stories`, `quarter_total`, `share_pct` |
| `translations.csv` | `lang`, `stories` |
| `ai_bot_requests.csv` | `name`, `requests` |

The script below builds all four files from the JSON. Run it from the repository root. It needs only the Python standard library.

```python
import csv, json
from collections import Counter

d = json.load(open("data/benchmark_2026_stats.json", encoding="utf-8"))

def quarter(month):                       # "2026-11" -> "2026-Q4"
    year, m = month.split("-")
    return f"{year}-Q{(int(m) - 1) // 3 + 1}"

totals = Counter()
for month, stories in d["by_month"]:
    totals[quarter(month)] += stories

def save(name, header, rows):
    with open(f"data/{name}.csv", "w", newline="", encoding="utf-8") as f:
        csv.writer(f).writerows([header, *rows])

save("monthly_volume", ["month", "stories"], d["by_month"])
save("translations", ["lang", "stories"], d["translations_by_lang"])
save("ai_bot_requests", ["name", "requests"], d["ai_bot_hits"])
save("vendor_by_quarter",
     ["name", "quarter", "stories", "quarter_total", "share_pct"],
     [[name, q, n, totals[q], round(100 * n / totals[q], 1)]
      for name, series in d["vendor_by_quarter"].items() for q, n in series])
```

## Methodology

- **Corpus.** Every record in the story database of news.hamidun.com on 22 December 2026. These are processed records, not published pages: most Q1 records were held back from publication. The [live index](https://news.hamidun.com/en/research) counts published stories only, so its total is lower.
- **Dates.** Month and quarter refer to the date we processed a story, which can be later than the event.
- **Mentions.** A story counts once per name if the name occurs in the Russian headline or full text. Matching is by substring and ignores case.
- **Shares.** Stories that mention the name divided by all stories in the quarter. One story can mention several names, so shares do not add up to 100%.
- **Bot requests.** Requests that reached the application between 7 November and 22 December 2026, grouped by the name in the user agent.

## Known limitations

- **Monthly volume shows newsroom throughput, not industry output.** Processing slowed or stopped in March, June, August and September while collection continued. Compare shares, not counts.
- **Q1 is not directly comparable.** Most Q1 records were never published, which understates the Q1 share of every name. In Q2 and Q4 every record was approved for publication, so compare those two quarters.
- **The source list grew sharply in Q4.** On sources followed all year, and on headlines alone, Claude still overtakes OpenAI between Q2 and Q4, and Claude, Anthropic, Gemini, MCP, Codex and DeepSeek still grow. OpenAI, Nvidia and Cursor change direction depending on the method.
- **Substring matching is imprecise.** "Llama" includes Ollama and llama.cpp. "Agent" matches only the Latin spelling, so do not read it as coverage of AI agents. "Meta" and "Cursor" can match ordinary words.
- **Bot names are self-declared.** IP addresses were not verified, and some entries are vulnerability scanners. The 181 `Google-Extended` entries cannot be Google: [Google-Extended has no separate HTTP user agent](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers).
- **`MarkdownReader` is not a bot.** It is our label for any client outside the bot list that opened a Markdown page.
- **Cached responses are not logged,** so real crawling was heavier than these counts.

## Citation

```bibtex
@misc{hamidun2026ainewsindex,
  author       = {Hamidun, Jemal},
  title        = {State of {AI} News \& Model Velocity 2026: Analysis of 20,122
                  Curated Multilingual {AI} Stories ({Hamidun AI Index})},
  year         = {2026},
  month        = dec,
  publisher    = {Hamidun AI News},
  howpublished = {\url{https://news.hamidun.com/en/research}},
  note         = {Data as of 22 December 2026}
}
```

In text: *Hamidun AI Index 2026, news.hamidun.com*.

## License

The data is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Hamidun AI News" with a link to https://news.hamidun.com/.

## Related

- [Hamidun AI News](https://news.hamidun.com/en/): AI news in English, Russian, Spanish, Portuguese, French and Arabic
- [LLM API cost calculator](https://news.hamidun.com/en/tools/llm-cost-calculator)
- [AI model comparisons](https://news.hamidun.com/en/compare)
- [Jemal Hamidun](https://hamidun.com/): author, CPO at Alpina Digital, founder of Hamidun AI News
