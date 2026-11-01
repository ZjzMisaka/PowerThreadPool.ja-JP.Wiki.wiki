`WorkOption.Dependencies` が設定されている場合、すべての依存タスクが完了するまで、そのタスクは開始されません。

```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption { ShouldStoreResult = true });

WorkID id0 = powerPool.QueueWorkItem(() =>
{
    // 何らかの処理
});
WorkID id1 = powerPool.QueueWorkItem(() =>
{
    // 何らかの処理
});

powerPool.QueueWorkItem(() =>
{
    // 何らかの処理
},
new WorkOption()
{
    Dependencies = new ConcurrentSet<WorkID>() { id0, id1 }
});
```

`WorkOption.Dependencies` を使用するには、`PowerPoolOption.ShouldStoreResult` を `true` に設定する必要があります。設定しない場合、タスクのキュー投入時に `InvalidOperationException` がスローされます。保存された結果がないと、前提タスクがすでに終了している依存関係を解決できないためです。  
前提タスクがすでに失敗状態で終了している場合、依存するタスクは直ちに失敗し、その結果は `WorkStatus.Failed` として保存されます。  

タスクの提出時に循環依存が検出された場合、`CycleDetectedException` 例外がスローされます。  