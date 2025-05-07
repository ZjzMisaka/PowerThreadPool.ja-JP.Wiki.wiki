`WorkOption.Dependents` が設定されている場合、すべての依存タスクが完了するまで、そのタスクは開始されません。

```csharp
string id0 = powerPool.QueueWorkItem(() =>
{
    // 何らかの処理
});
string id1 = powerPool.QueueWorkItem(() =>
{
    // 何らかの処理
});

powerPool.QueueWorkItem(() =>
{
    // 何らかの処理
},
new WorkOption()
{
    Dependents = new ConcurrentSet<string>() { id0, id1 }
});
```

スレッドプールは失敗したタスクの情報のみを保持します。そして、スレッドプールがアイドル状態に入り再起動するとき、失敗タスクの記録は削除されます。ただし、`PowerPoolOption.ClearFailedWorkRecordWhenPoolStart` を `false` に設定した場合を除きます。  
通常、タスクが実行準備ができていても、それが依存するタスクが完了していない場合、そのタスクを実行することは許可されるべきではありません。  
もし `PowerPoolOption.ClearFailedWorkRecordWhenPoolStart` が `true` に設定されている場合、失敗情報の消失によってスレッドプールが誤ってタスクの開始を許可してしまうのを防ぐために、[PowerPool.EnablePoolIdleCheck](PowerPool#properties) を使用してスレッドプールのアイドルチェックを一時的に停止し、そのタスクがスレッドプールに追加されるまで待つことができます。

タスクの提出時に循環依存が検出された場合、`CycleDetectedException` 例外がスローされます。  