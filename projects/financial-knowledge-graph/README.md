# Financial News Knowledge Graph

I built a research prototype that links CFO appointments and departures to dated source evidence in Neo4j. The project compares deterministic extraction rules with a constrained local Qwen fallback and checks both routes against the same database records.

## eBay CFO transition

| Date | CFO role in Neo4j |
| --- | --- |
| April 30, 2025 | eBay announces the change. Steve Priest remains CFO. |
| May 11, 2025 | Steve Priest serves his last day as CFO. |
| May 12, 2025 | Peggy Alford becomes CFO. |

The reviewed replay wrote two events. Reprocessing the same input returned both records unchanged.

[Download the standalone HTML demo](demo/index.html) and open it in a browser. [Official eBay announcement](https://www.ebayinc.com/stories/news/ebay-announces-cfo-transition-and-executive-leadership-changes/) · [Recorded Neo4j output](evaluation/cfo-ebay-replay.json)

## Prompt and evaluation

In ten previously unused full sources with 14 labeled CFO events, both approaches finished at **0.222 F1** in Neo4j. Qwen proposed three additional correct events before validation. Their evidence failed the shared checks, so Neo4j rejected those proposals.

[Test design, exact Qwen prompt and error analysis](evaluation/cfo-context.md) · [Selected benchmark results (JSON)](evaluation/cfo-context-fresh.json)
