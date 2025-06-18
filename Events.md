PowerThreadPoolはさまざまなイベントをサポートしており、スレッドプール全体または個々の作業項目を管理するのに便利です。以下は、PowerThreadPoolで利用可能な各イベントの詳細な説明です。

## スレッドプールイベント
### PoolStarted
スレッドプールが開始されたときにこのイベントがトリガーされます。  
```csharp
event EventHandler<EventArgs> PoolStarted;
```

### PoolIdled
スレッドプールがアイドル状態になったとき、このイベントがトリガーされます。これは、アクティブなタスクがなく、スレッドプールが新しいタスクを待機していることを示しています。  
```csharp
event EventHandler<PoolIdledEventArgs> PoolIdled;
```

### RunningWorkerCountChanged
実行中のワーカーの数が変化したときにこのイベントがトリガーされます。  
```csharp
event EventHandler<RunningWorkerCountChangedEventArgs> RunningWorkerCountChanged;
```

### PoolTimedOut
スレッドプールがタイムアウトしたときにこのイベントがトリガーされます。  
```csharp
event EventHandler<EventArgs> PoolTimedOut;
```

## タスクイベント
### WorkStarted
スレッドプール内で新しいタスクの実行が開始されたとき、このイベントがトリガーされます。  
```csharp
event EventHandler<WorkStartedEventArgs> WorkStarted;
```

### WorkEnded
タスクの実行が完了したときにこのイベントがトリガーされます。このイベントは、タスクの実行結果と情報を提供します。  
```csharp
event EventHandler<WorkEndedEventArgs> WorkEnded;
```

### WorkTimedOut
タスクがタイムアウトしたときにこのイベントがトリガーされます。  
```csharp
event EventHandler<WorkTimedOutEventArgs> WorkTimedOut;
```

### WorkStopped
タスクが完了する前に停止されたときにこのイベントがトリガーされます。これは、タスクを中止する必要がある場合に使用できます。  
```csharp
event EventHandler<WorkStoppedEventArgs> WorkStopped;
```

### WorkCanceled
タスクが実行される前にキャンセルされたときにこのイベントがトリガーされます。  
```csharp
event EventHandler<WorkCanceledEventArgs> WorkCanceled;
```

### WorkRejected
タスクが拒否されたときにトリガーされます。  
```csharp
event EventHandler<WorkRejectedEventArgs> WorkRejected;
```

### WorkDiscarded
タスクが破棄されたときにトリガーされます。
```csharp
event EventHandler<WorkDiscardedEventArgs> WorkDiscarded;
```

### ErrorOccurred
スレッドプール内または作業項目の実行中にエラーが発生したときにこのイベントがトリガーされます。このイベントは、エラーに関する詳細情報を提供します。  
```csharp
event EventHandler<ErrorOccurredEventArgs> ErrorOccurred;
```