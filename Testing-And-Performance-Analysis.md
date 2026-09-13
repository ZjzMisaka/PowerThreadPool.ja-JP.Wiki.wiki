## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool) 
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## [ベンチマークテスト](https://github.com/ZjzMisaka/PowerThreadPool/actions/runs/34751039818)

### BenchmarkSyncWork
1,000個のタスクを実行し、それぞれのタスクで100,000回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error    | StdDev   | Ratio | Allocated | Alloc Ratio |
|--------------------- |---------:|---------:|---------:|------:|----------:|------------:|
| TestDotnetThreadPool | 72.05 ms | 0.157 ms | 0.139 ms |  1.00 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 72.09 ms | 0.203 ms | 0.180 ms |  1.00 | 553.11 KB |       17.21 |
| TestPowerThreadPool  | 72.15 ms | 0.439 ms | 0.367 ms |  1.00 | 520.38 KB |       16.19 |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean       | Error    | StdDev    | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|--------------------- |-----------:|---------:|----------:|------:|--------:|----------:|----------:|------------:|
| TestDotnetThreadPool |   217.5 ms |  3.87 ms |   3.62 ms |  1.00 |    0.02 |         - |  30.52 MB |        1.00 |
| TestSmartThreadPool  | 1,799.5 ms | 44.18 ms | 130.26 ms |  8.28 |    0.61 | 6000.0000 | 540.14 MB |       17.70 |
| TestPowerThreadPool  |   645.4 ms | 12.87 ms |  14.30 ms |  2.97 |    0.08 | 5000.0000 | 406.22 MB |       13.31 |

### BenchmarkAsyncWork
50個のタスクを実行し、それぞれのタスクで3回 `await Task.Delay(10);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                       | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask                     | 40.94 ms | 2.077 ms | 6.123 ms |  1.02 |    0.21 |  38.04 KB |        1.00 |
| TestPowerThreadPool          | 40.60 ms | 1.946 ms | 5.738 ms |  1.01 |    0.21 | 152.44 KB |        4.01 |
| TestPowerThreadPoolWaitAsync | 40.23 ms | 1.942 ms | 5.725 ms |  1.00 |    0.20 | 153.31 KB |        4.03 |


### BenchmarkAsyncShortWork
10,000個のタスクを実行し、それぞれのタスクで1回 `await Task.Yield();` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                       | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------------------------- |----------:|----------:|----------:|----------:|------:|--------:|----------:|------------:|
| TestTask                     |  4.448 ms | 0.0474 ms | 0.0444 ms |  4.445 ms |  1.00 |    0.01 |   2.44 MB |        1.00 |
| TestPowerThreadPool          | 11.751 ms | 0.8940 ms | 2.6220 ms | 10.606 ms |  2.64 |    0.59 |   14.3 MB |        5.86 |
| TestPowerThreadPoolWaitAsync | 12.290 ms | 0.8866 ms | 2.6141 ms | 12.304 ms |  2.76 |    0.59 |  13.78 MB |        5.64 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、これら600個のタスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 985.9 ms | 0.26 ms | 0.20 ms |  1.00 |   1.56 MB |        0.80 |
| TestPriorityPropagatedViaPerPriorityLane  | 989.4 ms | 0.51 ms | 0.40 ms |  1.00 |   1.69 MB |        0.87 |
| TestPriorityPropagatedViaSyncContext      | 985.5 ms | 1.23 ms | 1.02 ms |  1.00 |    1.6 MB |        0.82 |
| TestPowerThreadPool                       | 986.0 ms | 0.31 ms | 0.26 ms |  1.00 |   1.95 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、200個の高優先度タスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 972.3 ms | 19.14 ms |  35.48 ms |  2.82 |    0.12 |   1.53 MB |        1.00 |
| TestPriorityPropagatedViaPerPriorityLane  | 673.8 ms | 51.57 ms | 152.06 ms |  1.96 |    0.44 |   1.54 MB |        1.01 |
| TestPriorityPropagatedViaSyncContext      | 682.8 ms | 38.38 ms | 110.75 ms |  1.98 |    0.32 |   1.57 MB |        1.02 |
| TestPowerThreadPool                       | 344.5 ms |  6.66 ms |   8.18 ms |  1.00 |    0.03 |   1.53 MB |        1.00 |