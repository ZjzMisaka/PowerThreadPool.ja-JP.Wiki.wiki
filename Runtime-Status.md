PowerPool クラス内の多くのフィールドは、スレッドプールの現在の状態を表しています。例えば、アクティブなスレッド数などです。

[読み取り専用]  
**スレッドプールが実行中かどうか**  
```csharp
bool PoolRunning;
```

[読み取り専用]  
**スレッドプールが停止中かどうか (ユーザーが Stop(...) を呼び出した場合)**  
スレッドプールがアイドル状態になると、`PoolStopping` は `false` になります。  
```csharp
bool PoolStopping;
```

[読み取り専用]  
**アイドル状態のワーカー数**  
```csharp
int IdleWorkerCount;
```

[読み取り専用]  
**待機中のタスク数**  
```csharp
int WaitingWorkCount;
```

[読み取り専用]  
**待機中のタスク ID のリスト**  
```csharp
IEnumerable<WorkID> WaitingWorkList;
```

[読み取り専用]  
**失敗したタスクの数**  
スレッドプールが再起動されると、この値はゼロにリセットされます。  
```csharp
int FailedWorkCount;
```

[読み取り専用]  
**失敗したタスク ID のリスト**  
スレッドプールが再起動されると、このリストはクリアされます。  
```csharp
IEnumerable<WorkID> FailedWorkList;
```

[読み取り専用]  
**実行中のワーカー数**  
```csharp
int RunningWorkerCount;
```

[読み取り専用]  
**アクティブなワーカー数**  
```csharp
int AliveWorkerCount;
```

[読み取り専用]  
**長時間実行中のワーカー数**  
```csharp
int LongRunningWorkerCount;
```

[読み取り専用]  
**キュー内の待機時間の合計 (ミリ秒)**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
long TotalQueueTime;
```

[読み取り専用]  
**実行時間の合計 (ミリ秒)**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
long TotalExecuteTime;
```

[読み取り専用]  
**キュー内の平均待機時間 (ミリ秒)**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
long AverageQueueTime;
```

[読み取り専用]  
**実行の平均時間 (ミリ秒)**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
long AverageExecuteTime;
```

[読み取り専用]  
**キューに追加されてから完了するまでの平均時間 (ミリ秒)**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
long AverageElapsedTime;
```

[読み取り専用]  
**キューに追加されてから完了するまでの合計時間 (ミリ秒)**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
long TotalElapsedTime;
```

[読み取り専用]  
**スレッドプールの稼働時間**  
スレッドプールが再起動されると、この値はリセットされます。  
```csharp
TimeSpan RuntimeDuration;
```