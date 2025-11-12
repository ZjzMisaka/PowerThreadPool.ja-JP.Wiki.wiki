## プロパティ

**スレッドプールがサポートする最大スレッド数.**  
```csharp
int MaxThreads;
```

**スレッドプール内でスレッドを破棄するオプション.**  
```csharp
DestroyThreadOption DestroyThreadOption;
```

**スレッドプール内の全タスクが許可される最大実行時間。この時間を超えるとタスクは終了されます.**  
```csharp
TimeoutOption TimeoutOption;
```

**スレッドプール内の単一タスクが許可されるデフォルトの最大実行時間。この時間を超えるとタスクは終了されます.**  
```csharp
TimeoutOption DefaultWorkTimeoutOption;
```

**設定された場合、スレッドプールが稼働中に定期的にトリガーされます.**  
```csharp
RunningTimerOption RunningTimerOption;
```

**タスクの実行が完了した後に呼び出されるデフォルトのコールバック関数.**  
```csharp
Action<ExecuteResult<object>> DefaultCallback;
```

**スレッドプールを一時停止した状態で起動する必要があるかどうかを示します.**  
```csharp
bool StartSuspended;
```

**先入先出 (FIFO) または 後入先出 (LIFO) または デック (Deque).**  
```csharp
QueueType QueueType;
```

**スレッドプールの起動時に結果ストレージをクリアするかどうかを決定します.**  
```csharp
bool ClearResultStorageWhenPoolStart;
```

**スレッドプールの起動時に失敗したタスクの記録をクリアするかどうかを決定します.**  
```csharp
bool ClearFailedWorkRecordWhenPoolStart;
```

**型が `IStealablePriorityCollection<T>` の `WorkItemBase` ジェネリックインスタンスを作成するためのファクトリ関数.**  
```csharp
Func<IStealablePriorityCollection<WorkItemBase>> CustomQueueFactory;
```

**Work ID の種類.**
```csharp
WorkIDType WorkIDType;
```

**拒否ポリシー.**
```csharp
RejectOption RejectOption;
```

**true の場合、スレッド プールは一度に 1 つの作業のみを奪います.**
```csharp
bool StealOneWorkOnly;
```

**使用状況メトリクスの収集（回数や継続時間を含む）が有効かどうかを示します。**
```csharp
bool EnableStatisticsCollection;
```

**PTPがデックの所有権規約（所有者のみがボトムで操作し、他はトップから盗む）を強制するかどうかを示します。**
```csharp
bool EnforceDequeOwnership;
```

## 列挙型 (Enum)

```csharp
enum QueueType { FIFO, LIFO, Deque };
enum WorkIDType { LongIncrement, Guid };
```