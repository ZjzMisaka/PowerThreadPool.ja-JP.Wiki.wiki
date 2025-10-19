## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## ベンチマークテスト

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
| TestDotnetThreadPool | 2.722 ms | 0.0147 ms | 0.0137 ms |       - |       - |  31.46 KB |
| TestSmartThreadPool  | 2.821 ms | 0.0050 ms | 0.0047 ms | 42.9688 | 39.0625 | 554.72 KB |
| TestPowerThreadPool  | 2.792 ms | 0.0047 ms | 0.0042 ms | 31.2500 |  7.8125 | 428.25 KB |

### BenchmarkSyncShortWork
1,000,000個のタスクを実行し、それぞれのタスクで10回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean       | Error    | StdDev   | Gen0       | Gen1      | Gen2     | Allocated |
|--------------------- |-----------:|---------:|---------:|-----------:|----------:|---------:|----------:|
| TestDotnetThreadPool |   144.1 ms |  3.50 ms | 10.31 ms |  3000.0000 | 2500.0000 | 750.0000 |  30.52 MB |
| TestSmartThreadPool  | 1,828.5 ms | 28.56 ms | 25.32 ms | 44000.0000 |         - |        - | 535.55 MB |
| TestPowerThreadPool  |   295.7 ms |  2.52 ms |  2.23 ms | 35000.0000 | 1500.0000 |        - | 417.91 MB |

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
| TestTask                |  46.42 ms | 0.297 ms | 0.278 ms |  37.43 KB |
| TestPowerThreadPool     |  46.30 ms | 0.313 ms | 0.293 ms | 264.32 KB |
| TestPowerThreadPoolSync | 325.21 ms | 1.137 ms | 1.008 ms |  57.37 KB |

### BenchmarkAsyncShortWork
10,000個のタスクを実行し、それぞれのタスクで10回 `await Task.Delay(0);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method                  | Mean      | Error     | StdDev    | Gen0      | Gen1     | Allocated |
|------------------------ |----------:|----------:|----------:|----------:|---------:|----------:|
| TestTask                |  1.387 ms | 0.0273 ms | 0.0255 ms |  121.0938 |  87.8906 |   1.45 MB |
| TestPowerThreadPool     | 13.426 ms | 0.9428 ms | 2.7798 ms | 2515.6250 | 328.1250 |  30.16 MB |
| TestPowerThreadPoolSync |  4.501 ms | 0.0884 ms | 0.1825 ms |  367.1875 |  46.8750 |    4.4 MB |