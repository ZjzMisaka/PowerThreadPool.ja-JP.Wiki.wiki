# [PowerThreadPool](https://github.com/ZjzMisaka/PowerThreadPool)
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=for-the-badge)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=for-the-badge)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=for-the-badge)
[![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=for-the-badge)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)
[![CodeFactor](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool/badge?style=for-the-badge)](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool)

PTPは、機能が豊富で高性能なロックフリースレッドプールです。細かいタスク制御、柔軟な並列処理、強力なエラーハンドリング能力を備え、さまざまなタスクを処理できる使いやすいAPIを提供します。  

## インストール
プロジェクトでPowerThreadPoolを使用したい場合は、[Nugetから直接インストール](https://www.nuget.org/packages/PowerThreadPool/)できます。  
サポート: Net40+ | Net5.0+ | netstandard2.0+  

## 使い方
### 簡単な例: タスクの実行
```csharp
PowerPool powerPool = new PowerPool();
powerPool.QueueWorkItem(() => 
{
    // 何かを実行する
});
```

### コールバックの使用
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* オプション設定 */ });
powerPool.QueueWorkItem(() => 
{
    // 何かを実行する
    return result;
}, (res) => 
{
    // タスクのコールバック
});
```

### 設定オプションの使用
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* オプション設定 */ });
powerPool.QueueWorkItem(() => 
{
    // 何かを実行する
    return result;
}, new WorkOption()
{
    // オプション設定
});
```

### リファレンス
``` csharp
string QueueWorkItem<T1, ...>(Action<T1, ...> action, T1 param1, ..., *);
string QueueWorkItem(Action action, *);
string QueueWorkItem(Action<object[]> action, object[] param, *);
string QueueWorkItem<T1, ..., TResult>(Func<T1, ..., TResult> function, T1 param1, ..., *);
string QueueWorkItem<TResult>(Func<TResult> function, *);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, *);
```
- アスタリスク (*) はオプションのパラメータを示します。これはWorkOptionまたはデリゲート（`Action<ExecuteResult<object>>` または `Action<ExecuteResult<TResult>>`）のいずれかであり、最初のパラメータがActionかFuncかによって異なります。 
- 省略記号 (…) の箇所では、最大5つのジェネリック型パラメータを指定できます。 

## 詳細
[テストとパフォーマンス分析](Testing-And-Performance-Analysis) | [機能比較](Feature-Comparison)