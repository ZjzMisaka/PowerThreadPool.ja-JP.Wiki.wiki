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

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-SGTJAU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|--------------------- |---------:|--------:|--------:|------:|----------:|------------:|
| TestDotnetThreadPool | 133.3 ms | 0.31 ms | 0.26 ms |  1.00 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 133.6 ms | 0.82 ms | 0.76 ms |  1.00 | 554.12 KB |       17.24 |
| TestPowerThreadPool  | 134.5 ms | 1.08 ms | 1.01 ms |  1.01 | 742.23 KB |       23.10 |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-SGTJAU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean        | Error     | StdDev     | Median     | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------- |------------:|----------:|-----------:|-----------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool |    99.88 ms |  1.993 ms |   4.776 ms |   101.5 ms |  1.00 |    0.07 |  1000.0000 |         - |  30.52 MB |        1.00 |
| TestSmartThreadPool  | 1,321.00 ms | 58.604 ms | 170.950 ms | 1,284.2 ms | 13.26 |    1.85 | 33000.0000 | 6000.0000 | 541.06 MB |       17.73 |
| TestPowerThreadPool  |   547.26 ms | 10.663 ms |  11.851 ms |   542.2 ms |  5.49 |    0.32 | 39000.0000 |         - | 621.21 MB |       20.36 |

### BenchmarkAsyncWork
50個のタスクを実行し、それぞれのタスクで3回 `await Task.Delay(10);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-SGTJAU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean     | Error    | StdDev   | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|-------------------- |---------:|---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask            | 42.46 ms | 1.807 ms | 5.125 ms | 44.60 ms |  1.02 |    0.18 |  38.04 KB |        1.00 |
| TestPowerThreadPool | 41.42 ms | 2.055 ms | 6.060 ms | 43.98 ms |  0.99 |    0.19 | 158.49 KB |        4.17 |


### BenchmarkAsyncShortWork
10,000個のタスクを実行し、それぞれのタスクで1回 `await Task.Yield();` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-SGTJAU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean      | Error     | StdDev    | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|-------------------- |----------:|----------:|----------:|---------:|------:|--------:|----------:|------------:|
| TestTask            |  3.280 ms | 0.0178 ms | 0.0166 ms | 3.277 ms |  1.00 |    0.01 |   2.44 MB |        1.00 |
| TestPowerThreadPool | 11.275 ms | 1.7478 ms | 5.1533 ms | 8.121 ms |  3.44 |    1.56 |  15.37 MB |        6.29 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、これら600個のタスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-SGTJAU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 992.6 ms | 3.10 ms | 2.75 ms |  1.00 |   1.61 MB |        0.79 |
| TestPriorityPropagatedViaPerPriorityLane  | 993.4 ms | 3.18 ms | 2.97 ms |  1.00 |   1.67 MB |        0.82 |
| TestPriorityPropagatedViaSyncContext      | 991.6 ms | 1.44 ms | 1.13 ms |  1.00 |   1.45 MB |        0.71 |
| TestPowerThreadPool                       | 990.5 ms | 0.30 ms | 0.23 ms |  1.00 |   2.04 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、200個の高優先度タスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-SGTJAU : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 981.6 ms | 14.61 ms |  13.66 ms | 988.5 ms |  2.97 |    0.12 |   1.65 MB |        0.65 |
| TestPriorityPropagatedViaPerPriorityLane  | 675.5 ms | 42.96 ms | 126.68 ms | 634.3 ms |  2.04 |    0.39 |   1.79 MB |        0.71 |
| TestPriorityPropagatedViaSyncContext      | 661.3 ms | 30.54 ms |  83.60 ms | 667.0 ms |  2.00 |    0.26 |   1.36 MB |        0.54 |
| TestPowerThreadPool                       | 331.2 ms |  6.52 ms |  13.46 ms | 324.1 ms |  1.00 |    0.06 |   2.53 MB |        1.00 |