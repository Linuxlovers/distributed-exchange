# 压测报告 container-c1000 20270101-155942

- 主机：VM-0-2-ubuntu（64 C / 494Gi Mem，全栈单机容器）
- 参数：workers=1000 duration=45s accounts=2000 symbols=BTC-USD,ETH-USD rate=0 cancel=10% query=20% seed=42 target=direct
- 压测退出码：0

## 栈复位

```
 Container exchange-api1-1 Started 
 Container exchange-api2-1 Started 
stack ready（卷已清空，守恒校验封闭集假设成立）
```

## 结果

| 指标 | 值 |
|---|---|
| order TPS | 41724 /s |
| trade TPS | 32628 /s |
| cancel TPS | 1024 /s |
| query TPS | 10462 /s |
| 下单 p50/p95/p99 | 16.332 / 46.219 / 77.758 ms |
| 下单 avg/max | 21.308344279603354 / 694.909 ms |
| 撤单 p99 | 78.185 ms |
| 查询 p99 | 26.619 ms |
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
exchange-wallet3-1      2.60%     261.3MiB / 494.8GiB   95.4MB / 90.7MB
exchange-matching2-1    4.01%     5.476GiB / 494.8GiB   1.35GB / 1.98GB
exchange-matching1-1    3.56%     5.494GiB / 494.8GiB   1.39GB / 2.63GB
exchange-wallet1-1      2.58%     336.9MiB / 494.8GiB   238MB / 257MB
exchange-wallet2-1      3.08%     320.1MiB / 494.8GiB   258MB / 257MB
exchange-matching3-1    3.38%     4.49GiB / 494.8GiB    767MB / 775MB
```

### matching1 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     67.16s 33.67%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     0.36s  0.18%  0.18%     56.06s 28.11%  google.golang.org/grpc.(*Server).serveStreams.func2.1
     0.15s 0.075%  0.26%     55.52s 27.84%  google.golang.org/grpc.(*Server).handleStream
     0.37s  0.19%  0.44%        39s 19.55%  google.golang.org/grpc.(*Server).processRPC
     0.06s  0.03%  0.47%     31.11s 15.60%  google.golang.org/grpc.(*Server).wrapUnaryHandler.func1
     0.04s  0.02%  0.49%     25.85s 12.96%  github.com/lni/dragonboat/v3.(*engine).applyWorkerMain
         0     0%  0.49%     25.85s 12.96%  github.com/lni/dragonboat/v3.newExecEngine.func3
     0.01s 0.005%   0.5%     25.56s 12.82%  github.com/lni/dragonboat/v3.(*engine).processApplies
         0     0%   0.5%     25.50s 12.79%  github.com/lni/dragonboat/v3.(*node).handleTask (inline)
         0     0%   0.5%     25.50s 12.79%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).Handle
     0.04s  0.02%  0.52%     25.41s 12.74%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handle
         0     0%  0.52%     25.29s 12.68%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handleEntry
     0.04s  0.02%  0.54%     23.75s 11.91%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).update
```

### matching2 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     80.10s 80.62%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
    27.79s 27.97% 27.97%     27.79s 27.97%  internal/runtime/syscall/linux.Syscall6
     0.06s  0.06% 28.03%     26.97s 27.15%  syscall.Syscall
         0     0% 28.03%     26.89s 27.07%  internal/poll.ignoringEINTRIO (inline)
     0.10s   0.1% 28.13%     26.05s 26.22%  syscall.RawSyscall6
     0.01s  0.01% 28.14%     23.86s 24.02%  github.com/lni/dragonboat/v3.(*engine).applyWorkerMain
         0     0% 28.14%     23.86s 24.02%  github.com/lni/dragonboat/v3.newExecEngine.func3
         0     0% 28.14%     23.32s 23.47%  github.com/lni/dragonboat/v3.(*engine).processApplies
         0     0% 28.14%     23.24s 23.39%  github.com/lni/dragonboat/v3.(*node).handleTask (inline)
     0.02s  0.02% 28.16%     23.24s 23.39%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).Handle
     0.02s  0.02% 28.18%     22.91s 23.06%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handle
     0.01s  0.01% 28.19%     22.82s 22.97%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handleEntry
     0.04s  0.04% 28.23%     22.68s 22.83%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).update
```

### matching3 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     49.48s 77.68%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     0.01s 0.016% 0.016%     22.93s 36.00%  github.com/lni/dragonboat/v3.(*engine).applyWorkerMain
         0     0% 0.016%     22.93s 36.00%  github.com/lni/dragonboat/v3.newExecEngine.func3
     0.01s 0.016% 0.031%     22.52s 35.35%  github.com/lni/dragonboat/v3.(*engine).processApplies
         0     0% 0.031%     22.41s 35.18%  github.com/lni/dragonboat/v3.(*node).handleTask (inline)
     0.02s 0.031% 0.063%     22.41s 35.18%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).Handle
     0.01s 0.016% 0.078%     22.07s 34.65%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handle
         0     0% 0.078%     22.05s 34.62%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).handleEntry
     0.05s 0.078%  0.16%     21.88s 34.35%  github.com/lni/dragonboat/v3/internal/rsm.(*StateMachine).update
     0.06s 0.094%  0.25%     21.41s 33.61%  github.com/lni/dragonboat/v3/internal/rsm.(*NativeSM).Update
     0.02s 0.031%  0.28%     21.35s 33.52%  github.com/lni/dragonboat/v3/internal/rsm.(*InMemStateMachine).Update
     0.01s 0.016%   0.3%     21.33s 33.49%  distributedexchange/internal/raftsm.(*EngineSM).Update
     0.10s  0.16%  0.46%     21.32s 33.47%  distributedexchange/internal/raftsm.(*EngineSM).updateBatch
```

### wallet1 CPU 热点（cum top13，采样 25s）

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%     10.22s 33.33%  github.com/lni/goutils/syncutil.(*Stopper).runWorker.func1
     8.35s 27.23% 27.23%      8.35s 27.23%  internal/runtime/syscall/linux.Syscall6
     0.03s 0.098% 27.33%      7.53s 24.56%  syscall.Syscall
     0.04s  0.13% 27.46%      7.26s 23.68%  syscall.RawSyscall6
         0     0% 27.46%      6.90s 22.50%  runtime.mcall
         0     0% 27.46%      6.85s 22.34%  internal/poll.ignoringEINTRIO (inline)
     0.12s  0.39% 27.85%      6.67s 21.75%  runtime.schedule
     0.01s 0.033% 27.89%      6.22s 20.29%  runtime.park_m
     0.01s 0.033% 27.92%      6.06s 19.77%  google.golang.org/grpc.(*Server).serveStreams.func2.1
     0.04s  0.13% 28.05%      6.02s 19.63%  google.golang.org/grpc.(*Server).handleStream
     0.13s  0.42% 28.47%         6s 19.57%  runtime.findRunnable
     0.02s 0.065% 28.54%      5.07s 16.54%  net.(*conn).Write
         0     0% 28.54%      5.05s 16.47%  internal/poll.(*FD).Write
```

## 产物

- 结果 JSON：benchmark-results/20270101-155942-c1000/report.json
- 压测日志：benchmark-results/20270101-155942-c1000/loadgen.log
- CPU profile：benchmark-results/20270101-155942-c1000/{matching1..3,wallet1}_cpu.pprof（go tool pprof 分析）
- heap/goroutine：benchmark-results/20270101-155942-c1000/*.pprof、*_goroutine.txt
