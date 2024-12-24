スレッドプール内のスレッド数は、スレッドプールのワークロードに応じて動的に調整されます。

### 最大スレッド数
最大スレッド数は、`PowerPoolOption.MaxThreads`で設定できます（デフォルト値はプロセッサコア数 * 2）。この場合、スレッドプール内のスレッド数はこの数値で安定し、[DestroyThreadOption](DestroyThreadOption) プロパティが設定されない限り変更されません。

```csharp
// MaxThreads == プロセッサコア数 * 2
PowerPool powerPool = new PowerPool();
```
```csharp
// MaxThreads == 8
PowerPool powerPool = new PowerPool(new PowerPoolOption()
{
    MaxThreads = 8
});
```

### アイドルスレッドの自動破棄
`DestroyThreadOption`を設定すると、スレッドプール内の初期スレッド数は`DestroyThreadOption.MinThreads`に設定されます。すべてのスレッドが忙しく、新しいタスクが追加された場合は、新しいスレッドが作成され、スレッド数が`PowerPoolOption.MaxThreads`に達するまで増加します。

スレッドがアイドル状態になると、新しい作業を待機しながらアイドル状態を維持しますが、待機時間が`DestroyThreadOption.KeepAliveTime`を超えると、現在のスレッド数が`DestroyThreadOption.MinThreads`に等しくない限り、そのスレッドは破棄され、解放されます。

```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption()
{
    MaxThreads = 8,
    DestroyThreadOption = new DestroyThreadOption() { MinThreads = 4, KeepAliveTime = 3000 }
});
```

### スレッド飢餓
長時間実行されるタスク（`WorkOption.LongRunning`がtrueである場合）がある場合、スレッドプール内の最大スレッド数は、`MaxThreads`に長時間実行されるタスク数を加えたものになります。この設計は、長時間実行されるタスクを他のスレッドで実行できるようにすることで、スレッド飢餓問題を特に解決します。これにより、短期タスクがスレッドプールにアクセスできるようになり、タスクの実行が過度に遅延することを防ぎます。

```csharp
// スレッド数 == 8
PowerPool powerPool = new PowerPool(new PowerPoolOption()
{
    MaxThreads = 8
});

// スレッド数 == 9
powerPool.QueueWorkItem(() => 
{
    // 何かを実行
}, new WorkOption()
{
    LongRunning = true
});
```