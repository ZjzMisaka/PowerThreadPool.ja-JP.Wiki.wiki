**PowerPoolOption.Timeout**：スレッドプール内のすべてのタスクが合計で実行できる最大時間を表します。この時間を超えると、タスクは終了されます。これには、ミリ秒 (ms) 単位での継続時間と、[タスクを強制停止する](Work-Control#force-stop)ためのブールフラグが含まれます。

**PowerPoolOption.DefaultWorkTimeout**：スレッドプール内の個々のタスクが実行できるデフォルトの最大時間を表します。この時間を超えると、タスクは終了されます。これには、ミリ秒 (ms) 単位での継続時間と、[タスクを強制停止する](Work-Control#force-stop)ためのブールフラグが含まれます。

```csharp
PowerPool powerPool = new PowerPool();
powerPool.PowerPoolOption = new PowerPoolOption()
{
    Timeout = new TimeoutOption() { Duration = 10000, ForceStop = false },
    DefaultWorkTimeout = new TimeoutOption() { Duration = 3000, ForceStop = false },
};
```

**WorkOption.Timeout**：特定のタスクが実行できる最大時間を表します。この時間を超えると、タスクは終了されます。これには、ミリ秒 (ms) 単位での継続時間と、[タスクを強制停止する](Work-Control#force-stop)ためのブールフラグが含まれます。

```csharp
powerPool.QueueWorkItem(() => 
{
    // 何らかの処理を実行
}, new WorkOption()
{
    Timeout = new TimeoutOption() { Duration = 2000, ForceStop = true }
});
```