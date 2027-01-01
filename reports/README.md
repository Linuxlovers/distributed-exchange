# 压测报告归档

每轮压测由 `make bench`（deploy/bench-report.sh）产出到
`benchmark-results/<时间戳>-c<并发>/`（gitignore，含二进制 profile），本目录
仅归档**文本产物**：report.md（人读报告）、report.json（机器可读，已裁
test_accounts）、loadgen.log（已裁报告 JSON 块）、*_goroutine.txt、
docker-stats.txt。二进制 profile（*.pprof）不入库，分析后即弃。

## 目录

| 运行 | 工况 | 结果 | 说明 |
|---|---|---|---|
| 20270101-160100-vm-native | 64C CVM：native 8 轮（c=1k/4k）+ 容器 2 轮，同参对照 | native 基线 43.9k→调优 46.2k（c1k p99 65.8→51.6ms）；饱和档 ~50k order/s；容器 41.7k/40.6k | **VM 进程调优报告（含 Runbook）**：GOGC400/GOMAXPROCS16/soft-settings 扩展队列/loadgen 1:1 专属长连接；热点=单 matching leader（~50k 墙，引擎分片是下一步） |
| 20261231-224019-c1000 | c=1000，45s，双对，不限速，seed42 | order 4096/s trade 3199/s，p99 424ms，守恒 ✓ | coalescer 轮；**query p99 10.2s 尖刺待查**（TODO）；matching1 Publisher JSON 占 17% → 催生事件面 pb 化 |
| 20261231-225842-c1000 | 同上 | 见目录内 report.md | 事件面 pb 化验证轮（Publisher JSON 应消失） |

## 关联

- 路线图与待办：docs/TODO.md
- 压测口径纪律（饱和排队 vs 限流服务时间）：docs/TODO.md「延迟问题定位」
