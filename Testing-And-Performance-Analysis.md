## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool) 
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## ベンチマークテスト

### BenchmarkSyncWork
1,000個のタスクを実行し、それぞれのタスクで100,000回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Ubuntu 24.04.4 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-LYPYNU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|--------------------- |---------:|--------:|--------:|------:|----------:|------------:|
| TestDotnetThreadPool | 134.4 ms | 0.21 ms | 0.16 ms |  1.00 |  32.46 KB |        1.00 |
| TestSmartThreadPool  | 134.4 ms | 0.90 ms | 0.80 ms |  1.00 | 555.48 KB |       17.11 |
| TestPowerThreadPool  | 134.9 ms | 0.62 ms | 0.51 ms |  1.00 | 820.33 KB |       25.27 |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.400
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-VRJNIH : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean        | Error     | StdDev     | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|------------------------------------------ |------------:|----------:|-----------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool                      |    99.31 ms |  1.892 ms |   3.601 ms |  1.00 |    0.05 |  1000.0000 |         - |  30.52 MB |        1.00 |
| TestSmartThreadPool                       | 1,311.06 ms | 47.373 ms | 136.681 ms | 13.22 |    1.46 | 33000.0000 | 5000.0000 | 541.07 MB |       17.73 |
| TestPowerThreadPool                       |   674.30 ms | 13.041 ms |  12.808 ms |  6.80 |    0.28 | 41000.0000 |         - | 653.57 MB |       21.42 |
| TestPowerThreadPoolSetEnablePoolIdleCheck |   684.12 ms | 12.888 ms |  14.326 ms |  6.90 |    0.29 | 41000.0000 |         - | 654.83 MB |       21.46 |

### BenchmarkAsyncWork
50個のタスクを実行し、それぞれのタスクで3回 `await Task.Delay(10);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.400
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-VRJNIH : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                  | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------ |----------:|----------:|----------:|----------:|------:|--------:|----------:|------------:|
| TestTask                |  42.52 ms |  1.687 ms |  4.975 ms |  44.95 ms |  1.01 |    0.17 |  37.43 KB |        1.00 |
| TestPowerThreadPool     |  41.04 ms |  2.105 ms |  6.206 ms |  39.55 ms |  0.98 |    0.19 | 163.47 KB |        4.37 |
| TestPowerThreadPoolSync | 538.08 ms | 10.623 ms | 23.317 ms | 537.99 ms | 12.84 |    1.69 |  73.57 KB |        1.97 |


### BenchmarkAsyncShortWork
10,000個のタスクを実行し、それぞれのタスクで10回 `await Task.Delay(0);` 或いは `await Task.Yield();` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.400
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-VRJNIH : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                     | Mean       | Error     | StdDev    | Median     | Ratio | RatioSD | Gen0      | Gen1      | Allocated | Alloc Ratio |
|--------------------------- |-----------:|----------:|----------:|-----------:|------:|--------:|----------:|----------:|----------:|------------:|
| TestTask                   |  18.835 ms | 0.3748 ms | 0.4316 ms |  18.976 ms |  1.00 |    0.03 |         - |         - |   2.44 MB |        1.00 |
| TestTaskNoYield            |   2.255 ms | 0.0343 ms | 0.0321 ms |   2.261 ms |  0.12 |    0.00 |         - |         - |   1.45 MB |        0.59 |
| TestPowerThreadPool        | 116.064 ms | 2.2732 ms | 4.1567 ms | 115.267 ms |  6.17 |    0.26 | 3000.0000 | 1000.0000 |  49.92 MB |       20.44 |
| TestPowerThreadPoolNoYield |  10.163 ms | 0.6302 ms | 1.6379 ms |   9.443 ms |  0.54 |    0.09 |         - |         - |  12.57 MB |        5.15 |
| TestPowerThreadPoolSync    |   8.614 ms | 0.1933 ms | 0.5290 ms |   8.468 ms |  0.46 |    0.03 |         - |         - |   6.73 MB |        2.76 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、これら600個のタスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.400
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-VRJNIH : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 992.7 ms | 3.36 ms | 3.14 ms |  1.00 |   1.63 MB |        0.77 |
| TestPriorityPropagatedViaPerPriorityLane  | 994.1 ms | 3.52 ms | 3.12 ms |  1.00 |   1.76 MB |        0.83 |
| TestPriorityPropagatedViaSyncContext      | 992.5 ms | 1.46 ms | 1.22 ms |  1.00 |   1.55 MB |        0.72 |
| TestPowerThreadPool                       | 993.2 ms | 2.15 ms | 1.80 ms |  1.00 |   2.13 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、200個の高優先度タスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.400
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-VRJNIH : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 968.3 ms | 19.36 ms |  31.80 ms | 982.1 ms |  2.89 |    0.10 |   1.55 MB |        1.38 |
| TestPriorityPropagatedViaPerPriorityLane  | 681.8 ms | 48.59 ms | 143.27 ms | 646.6 ms |  2.03 |    0.43 |    1.3 MB |        1.16 |
| TestPriorityPropagatedViaSyncContext      | 732.4 ms | 44.48 ms | 131.14 ms | 695.0 ms |  2.18 |    0.39 |    1.6 MB |        1.42 |
| TestPowerThreadPool                       | 335.4 ms |  3.75 ms |   3.33 ms | 334.0 ms |  1.00 |    0.01 |   1.13 MB |        1.00 |