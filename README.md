# fussymen

I work on reproducible evaluation and the data pipelines behind it.  
我关注评测结果如何复现，以及数据更新后，分数变化该怎样解释。

## [DynamicBenchmark · 可复现的版本对照](https://github.com/fussymen/dynamic-benchmark/tree/651aa961e61e243fbfa2ed74d104418fe5ee3a71)

**What would make a score fall from 75% to 50% while every original case still gets the same result?** Two new cases fail. The [side-by-side view](https://github.com/fussymen/dynamic-benchmark/blob/651aa961e61e243fbfa2ed74d104418fe5ee3a71/replay/desktop.png) keeps the original panel visible as the full set grows.

[My pull request](https://github.com/fussymen/dynamic-benchmark/pull/1) adds an offline Python and SQLite workflow. It validates each batch, records a version and its activation in one transaction, and preserves history on rollback. The example uses synthetic outcomes and needs no model or API key.

[中文复现步骤](https://github.com/fussymen/dynamic-benchmark/blob/651aa961e61e243fbfa2ed74d104418fe5ee3a71/README.zh-CN.md) · [Quick start](https://github.com/fussymen/dynamic-benchmark/blob/651aa961e61e243fbfa2ed74d104418fe5ee3a71/README.md) · [Versioned results](https://github.com/fussymen/dynamic-benchmark/blob/651aa961e61e243fbfa2ed74d104418fe5ee3a71/replay/overview.json) · [Failure and concurrency tests](https://github.com/fussymen/dynamic-benchmark/blob/651aa961e61e243fbfa2ed74d104418fe5ee3a71/replay/test_snapshots.py)
