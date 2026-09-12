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
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-LRLGRX : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestDotnetThreadPool | 73.03 ms | 1.257 ms | 1.114 ms |  1.00 |    0.02 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 72.04 ms | 0.234 ms | 0.207 ms |  0.99 |    0.01 | 553.31 KB |       17.22 |
| TestPowerThreadPool  | 72.04 ms | 0.246 ms | 0.230 ms |  0.99 |    0.01 | 742.09 KB |       23.09 |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-LRLGRX : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean       | Error    | StdDev    | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|--------------------- |-----------:|---------:|----------:|------:|--------:|----------:|----------:|------------:|
| TestDotnetThreadPool |   218.4 ms |  4.31 ms |   5.13 ms |  1.00 |    0.03 |         - |  30.52 MB |        1.00 |
| TestSmartThreadPool  | 1,775.9 ms | 36.39 ms | 107.29 ms |  8.14 |    0.52 | 6000.0000 | 540.51 MB |       17.71 |
| TestPowerThreadPool  |   752.8 ms | 14.21 ms |  15.20 ms |  3.45 |    0.10 | 7000.0000 | 622.67 MB |       20.40 |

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
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-LRLGRX : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Allocated | Alloc Ratio |
|-------------------- |----------:|----------:|----------:|----------:|------:|--------:|----------:|------------:|
| TestTask            |  4.433 ms | 0.0428 ms | 0.0400 ms |  4.442 ms |  1.00 |    0.01 |   2.44 MB |        1.00 |
| TestPowerThreadPool | 11.111 ms | 0.8267 ms | 2.3853 ms | 10.265 ms |  2.51 |    0.54 |  15.63 MB |        6.40 |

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