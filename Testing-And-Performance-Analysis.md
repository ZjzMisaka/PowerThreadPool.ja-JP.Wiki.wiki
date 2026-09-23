## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool) 
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## [ベンチマークテスト](https://github.com/ZjzMisaka/PowerThreadPool/actions/runs/35727057498)

> self-hosted runner (i5-14600KF)

### BenchmarkSyncWork
1,000個のタスクを実行し、それぞれのタスクで100,000回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestDotnetThreadPool | 13.11 ms | 0.222 ms | 0.228 ms |  1.00 |    0.02 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 12.82 ms | 0.035 ms | 0.027 ms |  0.98 |    0.02 | 555.02 KB |       17.27 |
| TestPowerThreadPool  | 12.91 ms | 0.067 ms | 0.060 ms |  0.98 |    0.02 | 487.36 KB |       15.17 |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                 | Mean       | Error   | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------------------------- |-----------:|--------:|--------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool                   |   167.8 ms | 3.29 ms | 4.62 ms |  1.00 |    0.04 |  2000.0000 | 1000.0000 |  30.52 MB |        1.00 |
| TestSmartThreadPool                    | 2,193.3 ms | 7.34 ms | 6.51 ms | 13.08 |    0.40 | 44000.0000 |         - | 534.15 MB |       17.50 |
| TestPowerThreadPool                    |   361.3 ms | 2.28 ms | 2.13 ms |  2.15 |    0.07 | 31000.0000 | 1000.0000 | 373.84 MB |       12.25 |
| TestPowerThreadPoolDisableWorkTracking |   298.5 ms | 2.43 ms | 2.28 ms |  1.78 |    0.06 | 27000.0000 | 1000.0000 | 328.07 MB |       10.75 |

### BenchmarkAsyncWork
50個のタスクを実行し、それぞれのタスクで3回 `await Task.Delay(10);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                       | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask                     | 43.90 ms | 0.753 ms | 0.667 ms |  1.00 |    0.02 |  38.32 KB |        1.00 |
| TestPowerThreadPool          | 44.01 ms | 0.851 ms | 0.836 ms |  1.00 |    0.02 | 113.23 KB |        2.95 |
| TestPowerThreadPoolWaitAsync | 43.79 ms | 0.602 ms | 0.563 ms |  1.00 |    0.02 |  114.7 KB |        2.99 |


### BenchmarkAsyncShortWork
100,000個のタスクを実行し、それぞれのタスクで10回 `await Task.Yield();` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                          | Mean     | Error   | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|------------------------------------------------ |---------:|--------:|--------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestTask                                        | 197.9 ms | 2.28 ms | 2.13 ms |  1.00 |    0.01 |  1000.0000 |         - |  24.41 MB |        1.00 |
| TestPowerThreadPool                             | 113.4 ms | 2.22 ms | 3.71 ms |  0.57 |    0.02 | 15000.0000 | 1000.0000 | 183.11 MB |        7.50 |
| TestPowerThreadPoolWaitAsync                    | 123.7 ms | 2.44 ms | 2.81 ms |  0.62 |    0.02 | 15000.0000 | 1000.0000 | 183.11 MB |        7.50 |
| TestPowerThreadPoolWaitAsyncDisableWorkTracking | 114.1 ms | 2.15 ms | 2.01 ms |  0.58 |    0.01 | 15000.0000 | 1000.0000 | 178.54 MB |        7.31 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、これら600個のタスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 206.0 ms | 3.99 ms | 5.47 ms | 204.9 ms |  0.99 |    0.05 |   1.71 MB |        0.97 |
| TestPriorityPropagatedViaPerPriorityLane  | 206.2 ms | 3.69 ms | 6.46 ms | 206.0 ms |  0.99 |    0.05 |   1.61 MB |        0.91 |
| TestPriorityPropagatedViaSyncContext      | 207.1 ms | 3.92 ms | 4.36 ms | 207.8 ms |  0.99 |    0.05 |    1.4 MB |        0.79 |
| TestPowerThreadPool                       | 209.1 ms | 4.15 ms | 9.02 ms | 205.0 ms |  1.00 |    0.06 |   1.77 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
まず低優先度タスクを50個キューに入れ、その後、ループを使って低・中・高優先度タスクを200個キューに入れ、200個の高優先度タスクの総完了時間を計算する。  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev   | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 209.8 ms |  3.99 ms |  5.05 ms | 209.6 ms |  2.03 |    0.08 |   1.54 MB |        1.22 |
| TestPriorityPropagatedViaPerPriorityLane  | 142.7 ms | 15.24 ms | 44.94 ms | 130.4 ms |  1.38 |    0.43 |   1.55 MB |        1.24 |
| TestPriorityPropagatedViaSyncContext      | 158.5 ms | 15.88 ms | 46.81 ms | 179.1 ms |  1.53 |    0.45 |   1.51 MB |        1.20 |
| TestPowerThreadPool                       | 103.6 ms |  2.03 ms |  3.16 ms | 103.7 ms |  1.00 |    0.04 |   1.26 MB |        1.00 |