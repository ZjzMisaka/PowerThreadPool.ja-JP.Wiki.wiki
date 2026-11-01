## プロパティ

**カスタムタスクID。nullに設定された場合、スレッドプールはGuidをタスクIDとして使用します。**

```csharp
string CustomWorkID;
```

**タスクのグループ名。**

```csharp
string Group;
```

**タスクが許可されている最大実行時間。この時間を超えるとタスクは終了されます。**

```csharp
TimeoutOption TimeoutOption;
```

**タスクの実行完了時に呼び出されるコールバック関数。**

```csharp
Action<ExecuteResult<TResult>> Callback;
```

**タスクの優先度。優先度の高い（数値が大きいほど優先度が高い）作業から順に実行されます。**

```csharp
int WorkPriority;
```

**`System.Threading.Thread` のスケジューリング優先度を指定します。**

```csharp
ThreadPriority ThreadPriority;
```

**スレッドプール内のスレッドのバックグラウンド実行状態を取得/設定します。**

```csharp
bool IsBackground;
```

**このタスクが依存するタスクのセット。すべての依存タスクが実行完了するまで、このタスクは開始されません。**

```csharp
ConcurrentSet<WorkID> Dependencies;
```

**[長時間実行タスク](Thread-Pool-Sizing#thread-starvation)かどうか。**

```csharp
bool LongRunning;
```

**実行が失敗した場合、このタスクを再試行するかどうか。**

```csharp
RetryOption RetryOption;
```

**タスクの結果を保存するかどうか。**

```csharp
bool ShouldStoreResult;
```

**可能であれば、作業をローカル ワーカーのキューに配置するかどうかを示します。**

```csharp
WorkPlacementPolicy WorkPlacementPolicy;
```

**非同期継続をポストする際に、タスクの停止を自動的にチェックするかどうかを示します。**

```csharp
bool AutoCheckStopOnAsyncTask;
```

**作業の追跡を有効にします.**  
true の場合、WorkID を介して作業を制御できます.  

```csharp
bool EnableWorkTracking;
```

## 列挙型 (Enum)
```csharp
enum WorkPlacementPolicy { PreferLocalWorker, PreferIdleThenLocal, PreferIdleThenLeastLoaded };
```