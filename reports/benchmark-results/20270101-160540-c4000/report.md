# 压测报告 container-c4000 20270101-160540

- 主机：VM-0-2-ubuntu（64 C / 494Gi Mem，全栈单机容器）
- 参数：workers=4000 duration=45s accounts=2000 symbols=BTC-USD,ETH-USD rate=0 cancel=10% query=20% seed=42 target=direct
- 压测退出码：0

## 栈复位

```
 Container exchange-tailer-1 Started 
 Container exchange-api1-1 Started 
stack ready（卷已清空，守恒校验封闭集假设成立）
```

## 结果

| 指标 | 值 |
|---|---|
| order TPS | 40580 /s |
| trade TPS | 31731 /s |
| cancel TPS | 962 /s |
| query TPS | 10148 /s |
| 下单 p50/p95/p99 | 79.226 / 202.637 / 652.763 ms |
| 下单 avg/max | 90.98742823810788 / 1457.087 ms |
| 撤单 p99 | 559.272 ms |
| 查询 p99 | 112.217 ms |
| leader 直连率 | 1 |
| 失败(下单/资金不足/其他) | 0 / 0 / 0 |
| 守恒校验 | ✓ USD/BTC/ETH |

## 守恒校验

```
  ✓ USD 守恒: 3106511852580896768（2000 账户 × 20000000000000000）
  ✓ BTC 守恒: 2000000000000000（2000 账户 × 1000000000000）
  ✓ ETH 守恒: 2000000000000000（2000 账户 × 1000000000000）
```

## 容器资源（压测结束瞬间）

```
NAME                    CPU %     MEM USAGE / LIMIT     NET I/O
exchange-matching1-1    5.20%     5.111GiB / 494.8GiB   1.43GB / 3.4GB
exchange-wallet2-1      2.93%     264.2MiB / 494.8GiB   94MB / 89.8MB
exchange-wallet1-1      3.08%     337.4MiB / 494.8GiB   235MB / 253MB
exchange-wallet3-1      3.24%     316.2MiB / 494.8GiB   254MB / 254MB
exchange-matching2-1    4.26%     4.812GiB / 494.8GiB   887MB / 836MB
exchange-matching3-1    4.45%     5.346GiB / 494.8GiB   838MB / 813MB
```

### matching1 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     90.71s 40.20%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     0.53s  0.23%  0.23%     57.24s 25.36%  google.golang.org/grpc.(*Server).serveStreams.func2.1
     0.25s  0.11%  0.35%     56.48s 25.03%  google.golang.org/grpc.(*Server).handleStream
     0.52s  0.23%  0.58%     39.19s 17.37%  google.golang.org/grpc.(*Server).processRPC
    36.74s 16.28% 16.86%     36.74s 16.28%  internal/runtime/syscall/linux.Syscall6
     0.15s 0.066% 16.92%     35.97s 15.94%  syscall.Syscall
         0     0% 16.92%     35.66s 15.80%  internal/poll.ignoringEINTRIO (inline)
     0.15s 0.066% 16.99%     34.45s 15.27%  syscall.RawSyscall6
     0.03s 0.013% 17.00%     31.50s 13.96%  google.golang.org/grpc.(*Server).wrapUnaryHandler.func1
         0     0% 17.00%     28.05s 12.43%  github.com/lni/dragonboat/v3/internal/transport.(*Transport).connectAndProcess
         0     0% 17.00%     28.05s 12.43%  github.com/lni/dragonboat/v3/internal/transport.(*Transport).connectAndProcess.func1
     0.26s  0.12% 17.12%     28.05s 12.43%  github.com/lni/dragonboat/v3/internal/transport.(*Transport).processMessages
         0     0% 17.12%     28.05s 12.43%  github.com/lni/dragonboat/v3/internal/transport.(*Transport).send.func2
```

### matching2 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     53.31s 79.15%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     0.02s  0.03%  0.03%     22.14s 32.87%  github.com/lni/dragonboat/v3.(*engine).applyWorkerMain
         0     0%  0.03%     22.14s 32.87%  github.com/lni/dragonboat/v3.newExecEngine.func3
         0     0%  0.03%     21.68s 32.19%  github.com/lni/dragonboat/v3.(*engine).processApplies
         0     0%  0.03%     21.62s 32.10%  github.com/lni/dragonboat/v3.(*node).handleTask (inline)
     0.02s  0.03% 0.059%     21.62s 32.10%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).Handle
     0.05s 0.074%  0.13%     21.29s 31.61%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handle
         0     0%  0.13%     21.20s 31.48%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handleEntry
     0.05s 0.074%  0.21%     21.02s 31.21%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).update
     0.08s  0.12%  0.33%     20.61s 30.60%  github.com/lni/dragonboat/v3/internal/rsm.(*NativeSM).Update
     0.05s 0.074%   0.4%     20.52s 30.47%  github.com/lni/dragonboat/v3/internal/rsm.(*InMemStateMachine).Update
         0     0%   0.4%     20.47s 30.39%  distributedexchange/internal/raftsm.(*EngineSM).Update
     0.01s 0.015%  0.42%     20.47s 30.39%  distributedexchange/internal/raftsm.(*EngineSM).updateBatch
```

### matching3 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     51.75s 79.09%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     0.03s 0.046% 0.046%     22.13s 33.82%  github.com/lni/dragonboat/v3.(*engine).applyWorkerMain
         0     0% 0.046%     22.13s 33.82%  github.com/lni/dragonboat/v3.newExecEngine.func3
         0     0% 0.046%     21.77s 33.27%  github.com/lni/dragonboat/v3.(*engine).processApplies
     0.02s 0.031% 0.076%     21.74s 33.23%  github.com/lni/dragonboat/v3.(*node).handleTask (inline)
     0.04s 0.061%  0.14%     21.72s 33.20%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).Handle
     0.01s 0.015%  0.15%     21.40s 32.71%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handle
     0.02s 0.031%  0.18%     21.33s 32.60%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handleEntry
     0.02s 0.031%  0.21%     21.13s 32.29%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).update
     0.07s  0.11%  0.32%     20.71s 31.65%  github.com/lni/dragonboat/v3/internal/rsm.(*NativeSM).Update
     0.03s 0.046%  0.37%     20.64s 31.55%  github.com/lni/dragonboat/v3/internal/rsm.(*InMemStateMachine).Update
     0.02s 0.031%   0.4%     20.61s 31.50%  distributedexchange/internal/raftsm.(*EngineSM).Update
     0.08s  0.12%  0.52%     20.59s 31.47%  distributedexchange/internal/raftsm.(*EngineSM).updateBatch
```

### wallet1 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%      9.88s 33.10%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     7.94s 26.60% 26.60%      7.94s 26.60%  internal/runtime/syscall/linux.Syscall6
     0.06s   0.2% 26.80%      7.34s 24.59%  syscall.Syscall
     0.08s  0.27% 27.07%      6.99s 23.42%  syscall.RawSyscall6
         0     0% 27.07%      6.68s 22.38%  internal/poll.ignoringEINTRIO (inline)
     0.02s 0.067% 27.14%      6.41s 21.47%  google.golang.org/grpc.(*Server).serveStreams.func2.1
     0.06s   0.2% 27.34%      6.36s 21.31%  google.golang.org/grpc.(*Server).handleStream
     0.01s 0.034% 27.37%      6.26s 20.97%  runtime.mcall
     0.10s  0.34% 27.71%      5.88s 19.70%  runtime.schedule
         0     0% 27.71%      5.57s 18.66%  runtime.park_m
     0.18s   0.6% 28.31%      5.28s 17.69%  runtime.findRunnable
         0     0% 28.31%      4.92s 16.48%  net.(*conn).Write
     0.04s  0.13% 28.44%      4.92s 16.48%  net.(*netFD).Write
```

## 产物

- 结果 JSON：benchmark-results/20270101-160540-c4000/report.json
- 压测日志：benchmark-results/20270101-160540-c4000/loadgen.log
- CPU profile：benchmark-results/20270101-160540-c4000/{matching1..3,wallet1}_cpu.pprof（go tool pprof 分析）
- heap/goroutine：benchmark-results/20270101-160540-c4000/*.pprof、*_goroutine.txt
