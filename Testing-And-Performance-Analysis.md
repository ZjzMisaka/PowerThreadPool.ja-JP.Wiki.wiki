## 単体テスト

PowerThreadPoolは[綿密なテスト](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)を経ており、以下の成果を達成しました：

- 100% のテストカバレッジ  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Assertアサーションの広範な使用  

これにより、さまざまな状況下での堅牢性と信頼性を保証します。

## ベンチマークテスト

### レポート
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.3476)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.366 ms | 0.0088 ms | 0.0082 ms |  1.9531 |       - |  31.45 KB |
| TestSmartThreadPool  | 3.002 ms | 0.0557 ms | 0.0521 ms | 42.9688 | 39.0625 | 554.73 KB |
| TestPowerThreadPool  | 3.020 ms | 0.0445 ms | 0.0394 ms | 66.4063 | 42.9688 | 820.16 KB |
