# DistributedExchange 压测交付（64C VM 原生 vs 容器，2027-01-01）

> 摘自 `reports/20270101-160100-vm-native/report.md`（完整数据/产物索引见 reports/）。

## 机型与环境

| 项 | 值 |
|---|---|
| 机型 | 腾讯云 CVM `VM-0-2-ubuntu`（Ubuntu 24.04.5，内核 6.8.0-149） |
| CPU | AMD EPYC 9K65（192 核 SKU，分配 **64 vCPU**，单 NUMA） |
| 内存 | 494 GiB |
| 磁盘 | 200G 云盘：4k 随机写 **94.2k IOPS**，**fsync 4.9μs**（NVMe 级） |
| 拓扑 | wallet×3 + matching×3 六进程直跑宿主机（native）/ 全栈 13 容器（container） |
| 压测口径 | `workers=1000/4000 duration=45s accounts=2000 symbols=BTC-USD,ETH-USD rate=0 cancel=10% query=20% seed=42`，全部轮守恒 ✓ / 失败 0 |

## 结果总表

| 轮 | 并发 | 配置 | order QPS | place p50/p99 (ms) | query p99 (ms) |
|---|---|---|---|---|---|
| N0 | 1000 | 原生·无调优（基线） | 43,884 | 18.0 / 65.8 | 10.0 |
| N1 | 1000 | +GOGC=400 +soft-settings（容器对齐） | 45,150 | 16.6 / 71.1 | 7.9 |
| N2 | 1000 | +扩展队列（提案/读索引/发送 8192、TaskBatch 2048） | 45,039 | 17.7 / 74.3 | 5.8 |
| N3 | 1000 | +GOMAXPROCS=16 | 46,927 | 14.4 / 76.0 | 10.3 |
| N5 | 1000 | 全量 + **1:1 专属长连接** | 46,178 | 16.3 / **51.6** | 7.9 |
| N6 | 4000 | 全量 + 1:1（饱和） | 48,521 | 65.4 / 505 | 68.6 |
| N7 | 4000 | 基线 + 1:1（饱和对照） | 42,242 | 111.3 / 456 | 266 |
| C0 | 1000 | 容器全栈（自带对齐调参） | 41,724 | 16.3 / 77.8 | 26.6 |
| C1 | 4000 | 容器全栈（饱和） | 40,580 | 79.2 / 653 | 112 |

cancel TPS 全轮 ~1.0-1.2k/s；leader 直连率全部 1.0。

## 关键结论

1. **c=1000 是客户端档位瓶颈**（Little 定律：1000 并发 × ~19ms ≈ 48k 上限），调优收益全在延迟：place p99 **65.8→51.6ms（−22%）**、max 1266→754ms（−40%）。
2. **服务端真实容量 ≈ 50k order/s**（c=4000：并发翻 4 倍吞吐仅 +6%）。热点集中在**单个 matching leader**（BTC+ETH 双引擎集群串行 apply，~5.6 核触顶）；下一步容量手段 = 引擎按热点分片 / `IConcurrentStateMachine` 并行 apply（docs/TODO.md P2）。
3. **饱和档调优价值放大**：tuned vs 基线 吞吐 **+15%**（42.2k→48.5k）、p50 **−41%**（111→65ms）、query p99 **−74%**（266→69ms）。
4. **1:1 长连接**（每 worker 一条，连接数=并发数，`client_conn_pool_size` 指标确认）：c=1000 档 place p99 **−32%**（75.9→51.6ms）；代价是客户端 CPU 0.37→5.3 核——压测端适合 1:1，生产 api→node 保持共享池。c=4000 饱和档与弹性池无差异（瓶颈在服务端）。
5. **容器天花板 ≈ 41k order/s**，比 native tuned 低 ~16%，与 native 基线相当——缺口正是容器未做的进程级调优（GOMAXPROCS=16 + 扩展队列 soft-settings），compose 建议补齐后复测。

## 资源消耗（native 全量调优，c=1000）

| 进程 | avg cores | peak RSS | 角色 |
|---|---|---|---|
| matching1（双引擎 leader） | 5.60 | 1,797 MB | 热点 |
| matching2/3（follower） | 1.85 / 1.85 | ~1.3 GB | 复制+apply |
| wallet leader + follower×2 | 0.73 / 0.15 / 0.33 | 92 / 73 / 83 MB | 冷 |
| loadgen（1:1 连接面） | 5.28 | 1,973 MB | 客户端 |
| **合计** | **15.8 / 64 核（25%）** | ~6.6 GB / 494 GB | 余量巨大 |

- GC（GOGC=100→400，matching leader）：循环 189→46（−76%）、暂停 185→55ms（−70%）、堆峰值 2.0→5.4GB。
- 磁盘：压测窗口写 ~94MB/s（延迟 fsync 页缓存回写）；本机 fsync 仅 4.9μs——**延迟 fsync（200ms）在本机非吞吐必需**，可设 `wal_fsync_interval_ms: 0` 回归同步语义换更强持久性（预计损失 <5%）。
- pprof：基线 matching leader 调度器自旋 >50%（GOMAXPROCS=64 十二进程互偷）；GOMAXPROCS=16 后热点恢复为 gRPC 网络 28% + dragonboat apply ~13% 的健康结构。

## VM 进程调优 Runbook

| # | 调优项 | 值 | 收益 |
|---|---|---|---|
| 1 | 内核 sysctl | swappiness=1、somaxconn=65535、netdev_max_backlog=16384、fs.file-max=2097152、nofile 1M | 连接面底座 |
| 2 | dragonboat soft-settings（进程 CWD） | Receive/Send/Proposal/ReadIndex 队列 8192、StreamConn 8、收发缓冲 4MB、TaskBatch 2048 | query p99 10.0→5.8ms |
| 3 | GOGC | 400（可加 GOMEMLIMIT=32GiB） | GC 暂停 −70% |
| 4 | GOMAXPROCS | 16/进程（多进程同机） | p50 −19%，调度自旋消失 |
| 5 | 压测客户端 | 1:1 专属长连接（DedicatedConns） | c1k p99 −32% |
| 6 | 可选·持久性 | fsync 4.9μs 的本机可回 `wal_fsync_interval_ms: 0` | 掉电窗口零丢失 |

复现：

```bash
sudo sysctl -w vm.swappiness=1 net.core.somaxconn=65535 net.core.netdev_max_backlog=16384 fs.file-max=2097152
cp deploy/dragonboat-soft-settings.tuned.json ./dragonboat-soft-settings.json   # 进程 CWD
LOADGEN_OPS_ADDR=127.0.0.1:9099 GOGC=400 GOMAXPROCS=16 \
  bash scripts/native-bench.sh -c 1000 -a 2000 -d 45s -r 0 -s "BTC-USD,ETH-USD" --skip-build
# 容器形态：make image && deploy/bench-report.sh -c 1000 -d 45s -p 25
```

## 目录

```
bin/native/    exchange + loadgen（宿主直跑，CGO=0）
bin/linux/     exchange + loadgen + persistworker（容器镜像用）
docker-compose.yml                  全栈 13 服务拓扑
Dockerfile.prebuilt                 预编译镜像（bin-linux → exchange:local）
dragonboat-soft-settings.tuned.json dragonboat soft 调参（进程 CWD 生效）
reports/20270101-160100-vm-native/report.md   主报告（完整数据）
reports/benchmark-results/<ts>-*/             每轮原始产物（json/log/资源时序）
```
