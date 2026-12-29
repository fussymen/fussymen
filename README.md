# fussymen

I work on reproducible evaluation and the data pipelines behind it.  
我关注评测结果如何复现，以及数据更新后，分数变化该怎样解释。

## [DynamicBenchmark · 动态安全评测](https://github.com/fussymen/dynamic-benchmark)

[原版门户](https://fussymen.github.io/dynamic-benchmark/) · [完整门户与交互总览预览](https://fussymen.github.io/dynamic-benchmark-atlas/portal/) · [July 2024 · English overview](https://fussymen.github.io/dynamic-benchmark-atlas/portal/?overview=202407-en#/space)

从 2024 年 6 月到 7 月，公开库的候选增加了 2,361 条，意图簇净增 119 个。在门户里打开「交互总览图」，选中月份，再进入语义空间和 36 类雷达查看变化。

The [proposed integration](https://github.com/fussymen/dynamic-benchmark/pull/1) connects the original timeline, charts and drill-downs. A fixed assessment compares five question forms. External event counts remain separate from published results. [See the checks](https://github.com/fussymen/dynamic-benchmark/blob/32d4d8b8881cb57c0c7937376a4560d36b46a4eb/tests/overview.test.mjs).

### [Offline release engineering · 离线工程演示](https://github.com/fussymen/dynamic-benchmark/tree/32d4d8b8881cb57c0c7937376a4560d36b46a4eb)

**What would make a score fall from 75% to 50% while every original case still gets the same result?** Two new cases fail. The [side-by-side view](https://github.com/fussymen/dynamic-benchmark/blob/32d4d8b8881cb57c0c7937376a4560d36b46a4eb/replay/desktop.png) keeps the original panel visible as the full set grows.

[My pull request](https://github.com/fussymen/dynamic-benchmark/pull/1) adds an offline Python and SQLite workflow. It validates each batch, records a version and its activation in one transaction, and preserves history on rollback. The example uses synthetic outcomes and needs no model or API key.

[中文复现步骤](https://github.com/fussymen/dynamic-benchmark/blob/32d4d8b8881cb57c0c7937376a4560d36b46a4eb/README.zh-CN.md) · [Quick start](https://github.com/fussymen/dynamic-benchmark/blob/32d4d8b8881cb57c0c7937376a4560d36b46a4eb/README.md) · [Versioned results](https://github.com/fussymen/dynamic-benchmark/blob/32d4d8b8881cb57c0c7937376a4560d36b46a4eb/replay/overview.json) · [Failure and concurrency tests](https://github.com/fussymen/dynamic-benchmark/blob/32d4d8b8881cb57c0c7937376a4560d36b46a4eb/replay/test_snapshots.py)
