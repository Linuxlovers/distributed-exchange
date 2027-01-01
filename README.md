# 压测交付（2027-01-01，64C 腾讯云 CVM / AMD EPYC 9K65 / 494GiB）

```
bin/
  native/   exchange, loadgen        —— Linux 原生进程直跑（CGO=0，Go 1.27.5）
  linux/    exchange, loadgen, persistworker —— 容器镜像用（bin-linux 交叉编译）
docker-compose.yml                   —— 全栈 13 服务拓扑（wallet×3+matching×3+api×2+Kafka+PG+tailer+观测面）
Dockerfile.prebuilt                  —— 预编译镜像打包（bin-linux/ → exchange:local，含 /srv soft-settings）
dragonboat-soft-settings.tuned.json  —— dragonboat soft 调参（进程 CWD 生效；native 调优关键件）
reports/
  20270101-160100-vm-native/report.md —— 主报告：VM 8 轮 + 容器 2 轮同参对照 + 资源/pprof 归因 + VM 进程调优 Runbook
  benchmark-results/<ts>-*/           —— 每轮原始文本产物（report.json/loadgen.log/资源时序/docker-stats）
  README.md                           —— 报告索引
```

复现（VM 原生形态，仓库内执行）：
```bash
sudo sysctl -w vm.swappiness=1 net.core.somaxconn=65535 net.core.netdev_max_backlog=16384 fs.file-max=2097152
cp deploy/dragonboat-soft-settings.tuned.json ./dragonboat-soft-settings.json
LOADGEN_OPS_ADDR=127.0.0.1:9099 GOGC=400 GOMAXPROCS=16 \
  bash scripts/native-bench.sh -c 1000 -a 2000 -d 45s -r 0 -s "BTC-USD,ETH-USD" --skip-build
# 容器形态：make image && deploy/bench-report.sh -c 1000 -d 45s -p 25
```

头部数据：native 基线 43.9k order/s → 全量调优 46.2k（c1k place p99 65.8→51.6ms）；
服务端饱和 ≈ 50k order/s（c=4000，tuned 比基线 +15% 吞吐 / p50 −41%）；容器天花板 ≈ 41k。
