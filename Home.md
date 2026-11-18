# [PowerThreadPool](https://github.com/ZjzMisaka/PowerThreadPool)
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

[![.NET Foundation Seed Project](https://img.shields.io/badge/.NET_Foundation-Seed_Project-512bd4?style=flat-square)](https://github.com/dotnet-foundation/projects/blob/main/readme.md#project-levels)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=flat-square)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=flat-square)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=flat-square)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=flat-square)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=flat-square)
[![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=flat-square)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)
[![CodeFactor](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool/badge?style=flat-square)](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool)

同期および非同期のワークロードを容易に管理できる、包括的で効率的、かつ低競合のスレッドプールです。細かな作業制御、柔軟な並行性、そして堅牢なエラー処理を提供します。  

## ステータス
このプロジェクトは現在、.NET Foundation 内のシードプロジェクトです。つまり、コミュニティとエコシステムを成長させるために、ファンデーション所属「将来的な」プロジェクトです。

## アーキテクチャ
<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Architecture" title="Architecture PlantUML Code">
    <img alt="image" src="https://github.com/user-attachments/assets/d7395bad-9c16-4a9b-b713-f5b7da25039d" />
</a>

## なぜPTP
1. 豊富で、きめ細かく使いやすい制御プリミティブを提供します。  
2. Pool/Worker/Workは明確な状態を持ち、ライフサイクル全体にわたって管理されるため、孤児タスク（オーファンタスク）が発生しません。  
3. 単に`Task.Run`をラップするのではなくネイティブな非同期サポートを提供し、[PTPの高度な機能を継続処理（continuations）に適用できるようにします](Sync-Async#なぜこのような設計なのか)。  
4. 同期/非同期機能の外部インターフェースを統一しています。  
5. CAS、ワークスティーリング、ヒューリスティック・デバウンスアルゴリズムなどの最適化手法を採用し、機能とパフォーマンスを両立させています。  

PTPは、バッチ処理/データ処理パイプラインツール、ゲームエンジンの拡張ツール、ユーザーインタラクションに依存するデスクトップアプリケーションなど、複雑な同期/非同期タスクの制御と管理が求められるシナリオに適しています。  
ただし、製品が非常に低スペックなデバイスで動作する場合や、主に瞬時的な「撃ち放し（fire-and-forget）」タスクで構成されている場合、またはナノ秒単位の最適化が必要な場合、あるいはチームがすでに快適なワークフローやフレームワークを確立している場合は、導入する必要はありません。  

## インストール
プロジェクトでPowerThreadPoolを使用したい場合は、[Nugetから直接インストール](https://www.nuget.org/packages/PowerThreadPool/)できます。  
サポート: .NET Framework 4.0+ | .NET 5.0+ | .NET Standard 2.0+  

```bash
dotnet add package PowerThreadPool
```

## 使い方
### すぐ使える: 簡単なタスクを実行  
PTP は、すぐに使えるように設計されています。単純なタスクであれば、複雑な設定なしにすぐに始められます。  
```csharp
PowerPool powerPool = new PowerPool();
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
});
// Async
powerPool.QueueWorkItem(async () =>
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
powerPool.QueueWorkItem(async () =>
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
powerPool.QueueWorkItem(async () =>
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
// Sync
WorkID QueueWorkItem<T1, ...>(Action<T1, ..., ?> action, T1 param1, ..., *);
WorkID QueueWorkItem(Action<?> action, *);
WorkID QueueWorkItem(Action<object[], ?> action, object[] param, *);
WorkID QueueWorkItem<T1, ..., TResult>(Func<T1, ..., ?, TResult> function, T1 param1, ..., *);
WorkID QueueWorkItem<TResult>(Func<?, TResult> function, *);
WorkID QueueWorkItem<TResult>(Func<object[], ?, TResult> function, object[] param, *);
// Async
WorkID QueueWorkItem<T1, ...>(Func<T1, ..., ?, Task> asyncFunc, T1 param1, ..., _, *);
WorkID QueueWorkItem(Func<?, Task> asyncFunc, _, *);
WorkID QueueWorkItem(Func<object[], ?, Task> asyncFunc, object[] param, _, *);
WorkID QueueWorkItem<T1, ..., TResult>(Func<T1, ..., ?, Task<TResult>> asyncFunc, T1 param1, ..., _, *);
WorkID QueueWorkItem<TResult>(Func<?, Task<TResult>> asyncFunc, _, *);
WorkID QueueWorkItem<TResult>(Func<object[], ?, Task<TResult>> asyncFunc, object[] param, _, *);
```

|ワイルドカード | 説明 |
|----|----|
|*|`WorkOption` \| `WorkOption<T>`: タスクの動作をカスタマイズするためのオプション。<br>`Action<ExecuteResult<T>>`: タスクが完了したときに呼び出されるコールバック。|
|...|最大5つのジェネリック型パラメータを指定できます。|
|_|`asyncFunc`の非同期実行を表す`Task`を返す`out`パラメーター（`Task` \| `Task<ExecuteResult<TResult>>`）。|
|?|`CancellationToken`。`Stop(...)` 関数が呼び出されると、その通知は正しくこの `CancellationToken` に伝達されます。|

## パッケージ作成
```ps1
powershell -File build.ps1 -Version {Version}
```

## その他
[テストとパフォーマンス分析](Testing-And-Performance-Analysis) | [機能比較](Feature-Comparison) | [ナレッジベース](https://github.com/ZjzMisaka/PowerThreadPool/issues?q=is%3Aissue%20label%3A%22knowledge%20base%22)  
**貢献**: [成長中のコミュニティに参加](https://github.com/ZjzMisaka/PowerThreadPool/discussions/258)  