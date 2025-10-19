## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## ベンチマークテスト

## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), achieving 

- 100% test coverage  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.


## Benchmark

### BenchmarkSyncWork
1,000個のタスクを実行し、それぞれのタスクで100,000回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 2.725 ms | 0.0047 ms | 0.0041 ms |       - |       - |  31.46 KB |
| TestSmartThreadPool  | 2.818 ms | 0.0038 ms | 0.0034 ms | 42.9688 | 39.0625 | 554.72 KB |
| TestPowerThreadPool  | 2.784 ms | 0.0058 ms | 0.0055 ms | 31.2500 |  7.8125 | 428.21 KB |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean       | Error    | StdDev    | Median     | Gen0       | Gen1      | Gen2     | Allocated |
|--------------------- |-----------:|---------:|----------:|-----------:|-----------:|----------:|---------:|----------:|
| TestDotnetThreadPool |   139.8 ms |  2.84 ms |   8.38 ms |   143.6 ms |  3250.0000 | 3000.0000 | 750.0000 |  30.52 MB |
| TestSmartThreadPool  | 1,953.3 ms | 38.84 ms | 101.63 ms | 1,948.8 ms | 44000.0000 |         - |        - | 535.35 MB |
| TestPowerThreadPool  |   257.5 ms |  3.89 ms |   3.45 ms |   257.9 ms | 34500.0000 | 8000.0000 |        - | 416.07 MB |

### BenchmarkAsyncWork
50個のタスクを実行し、それぞれのタスクで3回 `await Task.Delay(10);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method                  | Mean      | Error    | StdDev   | Allocated |
|------------------------ |----------:|---------:|---------:|----------:|
| TestTask                |  45.19 ms | 0.103 ms | 0.092 ms |  37.42 KB |
| TestPowerThreadPool     |  45.08 ms | 0.087 ms | 0.077 ms | 261.38 KB |
| TestPowerThreadPoolSync | 315.74 ms | 0.530 ms | 0.443 ms |  57.37 KB |

### BenchmarkAsyncShortWork
10,000個のタスクを実行し、それぞれのタスクで10回 `await Task.Delay(0);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method                  | Mean     | Error     | StdDev    | Median   | Gen0      | Gen1     | Allocated |
|------------------------ |---------:|----------:|----------:|---------:|----------:|---------:|----------:|
| TestTask                | 1.936 ms | 0.0380 ms | 0.0686 ms | 1.949 ms |  121.0938 |  85.9375 |   1.45 MB |
| TestPowerThreadPool     | 9.034 ms | 0.1675 ms | 0.1567 ms | 9.048 ms | 2515.6250 | 125.0000 |  30.04 MB |
| TestPowerThreadPoolSync | 3.634 ms | 0.1442 ms | 0.4020 ms | 3.449 ms |  367.1875 |  85.9375 |   4.42 MB |