# [PowerThreadPool](https://github.com/ZjzMisaka/PowerThreadPool)
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=for-the-badge)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=for-the-badge)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=for-the-badge)
[![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=for-the-badge)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)
[![CodeFactor](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool/badge?style=for-the-badge)](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool)

PTPは、機能が豊富で高性能なロックフリースレッドプールです。細かいタスク制御、柔軟な並列処理、強力なエラーハンドリング能力を備え、同期および非同期ワークロードの簡単な管理を実現します。  

## パッケージ作成
```ps1
powershell -File build.ps1 -Version {Version}
```

## インストール
プロジェクトでPowerThreadPoolを使用したい場合は、[Nugetから直接インストール](https://www.nuget.org/packages/PowerThreadPool/)できます。  
サポート: Net40+ | Net5.0+ | netstandard2.0+  

## 使い方
### すぐ使える: 簡単なタスクを実行  
PowerThreadPool は、すぐに使えるように設計されています。単純なタスクであれば、複雑な設定なしにすぐに始められます。  
```csharp
PowerPool powerPool = new PowerPool();
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
});
// Async
powerPool.QueueWorkItemAsync(async () =>
{
    // Do something
    // await ...;
});
```

### コールバックの使用
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, (res) => 
{
    // Callback of the work
});
// Async
powerPool.QueueWorkItemAsync(async () =>
{
    // Do something
    // await ...;
}, (res) =>
{
    // Callback of the work
});
```

### 設定オプションの使用
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, new WorkOption()
{
    // Some options
});
// Async
powerPool.QueueWorkItemAsync(async () =>
{
    // Do something
    // await ...;
}, new WorkOption()
{
    // Some options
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
string QueueWorkItemAsync(Func<Task> asyncFunc, *);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, *);
string QueueWorkItemAsync(Func<Task> asyncFunc, out Task task, *);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, *);
```
- アスタリスク (*) はオプションのパラメータを示します。これはWorkOptionまたはデリゲート（`Action<ExecuteResult<object>>` または `Action<ExecuteResult<TResult>>`）のいずれかであり、最初のパラメータがActionかFuncかによって異なります。 
- 省略記号 (…) の箇所では、最大5つのジェネリック型パラメータを指定できます。 

## 分析
[テストとパフォーマンス分析](Testing-And-Performance-Analysis) | [機能比較](Feature-Comparison)  
**貢献**: [成長中のコミュニティに参加](https://github.com/ZjzMisaka/PowerThreadPool/discussions/258)  