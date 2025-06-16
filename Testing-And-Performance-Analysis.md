## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## ベンチマークテスト

### Async レポート
50個のタスクを実行し、それぞれのタスクで3回 `await Task.Delay(10);` を実行する  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4061)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.375 ms | 0.0269 ms | 0.0251 ms |  1.9531 |       - |  31.45 KB |
| TestSmartThreadPool  | 2.830 ms | 0.0036 ms | 0.0032 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.842 ms | 0.0061 ms | 0.0057 ms | 39.0625 | 11.7188 | 499.08 KB |

### Sync レポート
1,000個のタスクを実行し、それぞれのタスクで100,000回平方根計算を行う  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4349)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method               | Mean        | Error     | StdDev    | Gen0   | Gen1   | Gen2   | Allocated |
|--------------------- |------------:|----------:|----------:|-------:|-------:|-------:|----------:|
| TestDotnetThreadPool | 46,726.6 μs | 158.44 μs | 148.21 μs |      - |      - |      - |  31.91 KB |
| TestSmartThreadPool  |    154.5 μs |   3.03 μs |   8.93 μs | 4.8828 | 4.6387 | 3.1738 |  58.65 KB |
| TestPowerThreadPool  | 46,682.6 μs | 179.31 μs | 158.96 μs |      - |      - |      - | 276.99 KB |