# VM 原生部署压测与进程调优报告 2027-01-01

- 机型：腾讯云 CVM `VM-0-2-ubuntu`（Ubuntu 24.04.5，内核 6.8.0-149-generic）
- CPU：AMD EPYC 9K65（192 核 SKU，分配 **64 vCPU**，单 NUMA 节点）
- 内存：**494 GiB**（压测窗口 Swap 使用 0）
- 磁盘：`/dev/vda` 200G 云盘（fio 实测：4k 随机写 **94.2k IOPS / 368MiB/s**；16k 顺序写 + fdatasync **fsync 平均 4.9μs**——远优于 provision-64c.sh 的 5ms 告警线）
- 软件栈：Go 1.27.5 编译（CGO=0）、Docker 29.10.2 / Compose v5.8.1（仅 Jaeger 观测降级用）
- 内核调优（deploy/provision-64c.sh 同款，已应用）：`vm.swappiness=1`、`net.core.somaxconn=65535`、`net.core.netdev_max_backlog=16384`、`fs.file-max=2097152`、nofile 1M
- 拓扑：wallet×3 + matching×3 共 6 进程直跑宿主机（127.0.0.1 回环，`scripts/native-bench.sh`），loadgen 直连节点内部 RPC（target=direct），事件面禁用（native 配置 `kafka_brokers: []`），交易面专注
- 压测参数（全部轮次同参）：`workers=1000/4000 duration=45s accounts=2000 symbols=BTC-USD,ETH-USD rate=0(不限速) cancel=10% query=20% seed=42 prefund=true`
- 全部轮次资金守恒校验 ✓ USD/BTC/ETH 三资产一致，失败数 0

## 1. 轮次矩阵（单变量递进）

| 轮 | 并发 | 服务端进程调参 | 客户端连接模型 | order TPS | trade TPS | place p50/p95/p99 (ms) | max (ms) | query p99 (ms) |
|---|---|---|---|---|---|---|---|---|
| N0 | 1000 | 无（基线：GOGC=100、无 soft-settings） | 弹性池(4 起步) | 43,884 | 34,303 | 17.95 / 44.67 / 65.85 | 1,266 | 10.0 |
| N1 | 1000 | +GOGC=400、+容器对齐 soft-settings | 弹性池 | 45,150 | 35,300 | 16.58 / 35.28 / 71.09 | 691 | 7.9 |
| N2 | 1000 | +扩展队列（提案/读索引/发送队列 8192、TaskBatch 2048） | 弹性池 | 45,039 | 35,207 | 17.72 / 38.35 / 74.30 | 1,182 | 5.8 |
| N3 | 1000 | +GOMAXPROCS=16 | 弹性池 | 46,927 | 36,657 | 14.40 / 35.19 / 75.95 | 1,221 | 10.3 |
| N5 | 1000 | 全量（=N3） | **1:1 专属长连接** | 46,178 | 36,099 | 16.28 / 32.75 / **51.63** | 754 | 7.9 |
| N4 | 4000 | 全量（N3 同参） | 弹性池 | 49,682 | 38,841 | 59.38 / 154.80 / 471.85 | 1,451 | 71.9 |
| N6 | 4000 | 全量 | **1:1** | 48,521 | 37,945 | 65.42 / 156.09 / 505.38 | 1,387 | 68.6 |
| N7 | 4000 | 无（基线） | 1:1 | 42,242 | 33,010 | 111.30 / 196.19 / 456.26 | 1,193 | 266.3 |

- cancel TPS 全轮 ~1.1k/s，cancel p99：c=1000 档 56-79ms，c=4000 档 225-473ms
- leader 直连率全部轮次 1.0（直连写 leader，无转发）
- 失败数（下单/资金不足/其他）全部轮次 0/0/0

## 2. 关键结论

### 2.1 c=1000 档：调优收益集中在延迟
- 平台吞吐 ~44-47k order/s 由 **并发×延迟**（Little 定律）决定：1000 worker × ~19ms 平均延迟 ≈ 48k OPS 上限。**c=1000 不限速时瓶颈在客户端并发档位，不在服务端**（loadgen p50 由 17.95ms 降到 16.28ms，吞吐即从 43.9k 升到 46.2k）。
- 进程调优把 **place p99 65.8→51.6ms（−22%）**、place max 1266→754ms（−40%）、cancel p99 61→56ms、query p99 10.0→5.8~7.9ms。

### 2.2 c=4000 档：服务端真实容量 ≈ 48-50k order/s
- c=1000→4000 并发翻 4 倍，吞吐仅 +6%（46.9k→48.5k）：**服务端饱和，容量 ≈ 50k order/s（~61k total OPS）**，平均延迟随之从 ~19ms 涨到 ~76ms。
- 饱和档调优价值放大：tuned vs 基线 **吞吐 +15%（42.2k→48.5k）、p50 −41%（111→65ms）、query p99 −74%（266→69ms）**。
- 瓶颈定位：热点集中在**单个 matching leader 进程**（hosting BTC+ETH 两个引擎集群，串行 SM apply），avg ~5.6-9 核即触顶；与 docs/TODO.md 的 P2 项一致（引擎按热点分片 / `IConcurrentStateMachine` 并行 apply 是下一步容量手段）。

### 2.3 客户端连接模型：1:1 换尾延迟，饱和档无差异
- 1:1 专属长连接（每 worker 一条，连接数=并发数，`client_conn_pool_size` 指标确认 1000/4000 条恒定）在 c=1000 档把 **place p99 75.9→51.6ms（−32%）**、cancel p99 72→56ms——弹性池"4 条起步被动扩容"的起步队头/流控争抢被消除。
- 代价：客户端 CPU 从 0.37 核涨到 ~5.3 核（1000 条连接的 gRPC goroutine/HTTP2 管理面）、RSS ~2GB。**压测客户端适合 1:1；生产 api→node 应继续用共享池**（api 是进程级复用，非 worker 级）。
- c=4000 饱和档 1:1 与弹性池结果几乎一致（48.5k vs 49.7k order/s）：瓶颈在服务端，客户端连接模型不再起作用。

## 3. 资源消耗（压测窗口均值 / 峰值 RSS）

### 3.1 每进程（c=1000 全量调优轮 N5；1:1 客户端）

| 进程 | avg cores | peak RSS | 角色 |
|---|---|---|---|
| matching1（双引擎 leader） | 5.60 | 1,797 MB | 热点 |
| matching2 / matching3（follower） | 1.85 / 1.85 | 1,325 / 1,326 MB | 复制+apply |
| wallet leader | 0.73 | 92 MB | 冷（prefund 后仅下单冻结） |
| wallet follower ×2 | 0.15 / 0.33 | 73 / 83 MB | 复制 |
| loadgen | 5.28 | 1,973 MB | 1:1 连接面 |
| **合计** | **15.8 / 64 核（25%）** | ~6.6 GB / 494 GB | 余量巨大 |

- 基线 N0（c=1000）：matching leader 8.92 核（GOMAXPROCS=64 调度自旋吃掉 ~40%），tuned 后 5.60 核——**调优同时降了 CPU 消耗与延迟**。
- c=4000（N6）：matching leader 5.82 核 / 2,017MB，loadgen 5.44 核 / 2,161MB，合计 16.3 核。

### 3.2 GC 行为（GOGC 100 vs 400，matching leader）

| 轮 | GC 循环数 | GC 暂停总量 | heap 峰值 |
|---|---|---|---|
| N0 GOGC=100 | 189 | 185 ms | 2.0 GB |
| N1 GOGC=400 | 46 | 55 ms | 5.3 GB |
| N2 GOGC=400+队列 | 43 | 52 ms | 5.4 GB |

- GOGC=400：GC 循环 −76%、暂停总量 −70%（55ms 摊在 70s 窗口内，非瓶颈），代价是堆峰值 2→5.4GB——494GB 内存下可再激进（GOMEMLIMIT 建议设 ~32GB/进程防失控即可）。

### 3.3 磁盘
- 磁盘能力：4k randwrite 94.2k IOPS；**fsync 4.9μs**（本地 NVMe 级云盘）。
- 压测窗口写吞吐 ~94MB/s（page cache 回写，`wal_fsync_interval_ms=200` 延迟 fsync 模式）。
- **重要发现：本机 fsync 仅 ~5μs，延迟 fsync（200ms）在本机并非吞吐必需**——按 fork 语义 `wal_fsync_interval_ms: 0`（上游同步 fsync）可换更强持久性，预计吞吐损失 <5%。跨主机/慢盘部署仍建议保留 200ms。

## 4. 热点归因（CPU pprof，cum 视角）

### 4.1 基线 N0（GOMAXPROCS=64）matching leader：调度器自旋
```
runtime.mcall 27.4% / runtime.schedule 22.0% / runtime.findRunnable 20.7%
runtime.lock2 14.2% —— 调度器+锁自旋合计 >50% 样本
```
64 个 P 在 12 进程共享的 64 核机上互相偷任务空转。

### 4.2 全量调优 N3（GOMAXPROCS=16）：调度器自旋从 top 消失
```
syscall.Syscall6 19.4%（epoll/socket I/O） | gRPC handleStream 19.2%
loopyWriter 16.6%（gRPC 网络写） | dragonboat rsm StateMachine.Handle ~10%（真实 apply）
```
热点恢复为"gRPC 网络 + 状态机 apply"的健康结构。

## 5. VM 进程调优 Runbook（原生部署清单，可直接照做）

| # | 调优项 | 值 | 落点 | 实测收益 |
|---|---|---|---|---|
| 1 | 内核 sysctl | swappiness=1、somaxconn=65535、netdev_max_backlog=16384、fs.file-max=2097152 | `sysctl -w` + `/etc/security/limits.d/exchange.conf` nofile=1M | 连接面底座 |
| 2 | dragonboat soft-settings（进程 CWD） | `deploy/dragonboat-soft-settings.tuned.json`：ReceiveQueue 8192、SendQueue 8192、StreamConn 8、收发缓冲 4MB、**IncomingProposalQueue 8192、IncomingReadIndexQueue 8192、TaskBatchSize 2048** | 复制为进程 CWD 的 `dragonboat-soft-settings.json`（容器镜像在 /srv 已有；**native 此前缺失——已补**） | query p99 10.0→5.8ms |
| 3 | GOGC | `GOGC=400`（可加 `GOMEMLIMIT=32GiB` 防失控） | 进程 env | GC 暂停 −70%，max 尾延迟 1266→754ms |
| 4 | GOMAXPROCS | `GOMAXPROCS=16`/进程（64C 多进程同机） | 进程 env | p50 17.7→14.4ms，调度自旋 ~50%→消失 |
| 5 | 压测客户端连接 | 1:1 专属长连接（`DedicatedConns`，连接数=并发数） | `cmd/loadgen`（已实现，`client_conn_pool_size` 可观测） | c=1000 place p99 −32% |
| 6 | （可选，更强持久性） | fsync 仅 4.9μs 的本机可设 `raft.wal_fsync_interval_ms: 0` 回归上游同步语义 | configs/exchange.native.yml | 换掉电窗口零丢失，预计吞吐损失 <5% |
| 7 | （下一步容量，超出本轮进程调优范围） | 引擎集群按热点分片 / `IConcurrentStateMachine` 并行 apply | 代码（docs/TODO.md P2） | 突破 ~50k order/s 单 matching leader 墙 |

最小启动清单（tuned native 轮完整命令）：
```bash
# 内核（一次性）
sudo sysctl -w vm.swappiness=1 net.core.somaxconn=65535 \
  net.core.netdev_max_backlog=16384 fs.file-max=2097152
cp deploy/dragonboat-soft-settings.tuned.json ./dragonboat-soft-settings.json  # 进程 CWD
# 每轮压测（进程 env 调优）
LOADGEN_OPS_ADDR=127.0.0.1:9099 GOGC=400 GOMAXPROCS=16 \
  bash scripts/native-bench.sh -c 1000 -a 2000 -d 45s -r 0 -s "BTC-USD,ETH-USD" --skip-build
```
注：`scripts/native-bench.sh` 本轮新增 `-s/--cancel/--query` 同参透传与 `LOADGEN_OPS_ADDR`（loadgen 独立 ops 端口，暴露 `client_conn_pool_size`）；压测轮次间状态由 wrapper 自动 `rm -rf .native-run/` 复位（守恒封闭集要求，金库预注资会被上一轮耗尽）。

## 6. 容器形态对照（同机同参，全栈 13 容器）

容器形态：wallet×3 + matching×3 + api×2 + Kafka + PostgreSQL + tailer（事件外挂→Kafka→PG 投影）+ Prometheus/Grafana/Jaeger，镜像 `exchange:local`（内含容器对齐调参：soft-settings 于 /srv 进程 CWD、`GOGC=400`、nofile 1M、`exchange.docker.yml`——raft 参数与 native 相同）；loadgen-direct 容器内直连节点内部 RPC（同 1:1 连接客户端）；观测面（Prometheus 抓取 + OTel 链路 20% 采样）随栈启用。压测经 `deploy/bench-report.sh`（每轮自动 bench-reset 清态）。

| 轮 | 并发 | order TPS | trade TPS | place p50/p95/p99 (ms) | max (ms) | query p99 (ms) |
|---|---|---|---|---|---|---|
| C0 | 1000 | 41,724 | 32,628 | 16.33 / 46.22 / 77.76 | 694.9 | 26.6 |
| C1 | 4000 | 40,580 | 31,731 | 79.23 / 202.64 / 652.76 | 1,457 | 112.2 |

- cancel p99：C0 78.2ms / C1 559.3ms；两轮守恒 ✓、失败 0、leader 直连率 1.0
- 容器资源（压测结束瞬间）：matching×3 RSS 4.8-5.5GiB、wallet×3 ~0.3GiB；matching1 NET I/O 1.4GB/3.4GB（raft 复制+事件面）
- 容器内 pprof（C0 matching1）：gRPC serveStreams 28% + dragonboat apply 13%，无调度器自旋（镜像无 GOMAXPROCS 上限但未出现 64P 自旋形态）

### VM 原生 vs 容器（关键对照）

| 指标 | native 基线 | native 全量调优 | 容器（自带对齐调参） |
|---|---|---|---|
| c=1000 order QPS | 43,884 | **46,178** | 41,724 |
| c=1000 place p99 | 65.8ms | **51.6ms** | 77.8ms |
| c=4000 order QPS | 42,242 | **48,521** | 40,580 |
| c=4000 place p50 | 111.3ms | **65.4ms** | 79.2ms |
| c=4000 query p99 | 266.3ms | **68.6ms** | 112.2ms |

- **容器天花板 ≈ 41k order/s**：c=4000 时吞吐反而低于 c=1000（过早饱和+争抢），native tuned 为 48.5k——容器形态损失 ~16%。
- 归因：容器 ≈ native 基线水平（c=4000：40.6k vs 42.2k）。差异来源 = 虚拟化/overlayfs 网络与存储层 + 同机 7 个辅助容器（Kafka/PG/tailer/api×2/观测面）分摊 CPU + 容器内 GOMAXPROCS=64 未做进程级收紧。**native 进程调优（GOMAXPROCS=16 + soft-settings 扩展队列）是容器形态尚未拿到的收益**——容器 compose 建议补 `GOMAXPROCS=16` 与 tunned soft-settings 后复测。
- 事件面差异：容器形态含真实事件链路（tailer→Kafka→PG），native 禁用事件面——容器数字是"更接近生产形态"的下界。

## 7. 与既有报告的关系
- 20261231-224019-c1000（4C/7.4Gi 容器）：order 4,096/s、p99 424ms → 本机 64C native 同参 **43,884/s（10.7×）、p99 65.8ms（−84%）**；该轮遗留的 query p99 10.2s 尖刺在 64C 上未复现（lease read 后 query p99 全轮 ≤10.3ms）。
- 容器形态对照已并入本报告 §6（C0/C1 两轮）。

## 8. 产物
- native 每轮 `deploy/benchmark-results/<ts>-native-*/`：report.json（机器可读）、loadgen.log、`*_cpu.pprof`/`_heap.pprof`/`_goroutine.txt`、proc-samples.txt（每进程 CPU/RSS 时序）、metrics-snap.txt（GC/goroutine/heap/连接池时序）、diskstats-samples.txt
- 容器两轮 `deploy/benchmark-results/20270101-155942-c1000/`、`20270101-160540-c4000/`：report.md（bench-report.sh 标准产物）、docker-stats.txt、matching×3+wallet1 的 CPU/heap/goroutine 剖析
- 调优工件：`deploy/dragonboat-soft-settings.tuned.json`（新增）、`scripts/native-bench.sh`（参数透传+ops 端口）、`cmd/loadgen` + `internal/raftapp/client.go`（1:1 专属连接）、`internal/raftapp/raftapp.go`（批 RPC slot 透传）
- 测试：`go test ./internal/raftapp ./cmd/exchange` 全过（含 29 项全链路冒烟）
