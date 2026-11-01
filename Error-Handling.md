タスクが例外をスローして実行に失敗した場合、スローされた例外は記録されます。これらの情報は、コールバック関数または `WorkEnded` と `ErrorOccurred` イベントでアクセスできます。

### コールバック関数

```csharp
powerPool.QueueWorkItem(() =>
{
    throw new Exception("Message");
}, (res) =>
{
    if (res.Status == WorkStatus.Failed)
    {
        Console.WriteLine(res.Exception.Message);
    }
});
```

### `WorkEnded` イベント
このイベントはタスクの実行が完了したときにトリガーされます。イベントの引数には、タスクロジックの実行中にスローされた例外情報が含まれます。

```csharp
powerPool.WorkEnded += (s, e) =>
{
    if (!e.IsSucceeded)
    {
        Console.WriteLine(e.Exception.Message);
    }
};
```

### `ErrorOccurred` イベント
このイベントは、タスクロジック、コールバック関数、または他のイベント（ただし `ErrorOccurred` 自体を除く）内で例外がスローされた場合にトリガーされます。イベントの引数にはスローされた例外の情報が含まれます。  
「ゴミ箱のないゴミ箱」のように、ユーザーは `ErrorOccurred` 内でスローされた例外を自らキャッチする必要があります。そうしないと、スレッドプールが**クラッシュ**する可能性があります。

```csharp
powerPool.ErrorOccurred += (s, e) =>
{
    if (e.ErrorSource == ErrorSource.Callback)
    {
        Console.WriteLine(e.Exception.Message);
    }
};
```

### `ErrorSource` 列挙型
```csharp
enum ErrorSource
{
    Callback,
    DefaultCallback,
    PoolStarted,
    PoolIdled,
    RunningWorkerCountChanged,
    WorkStarted,
    WorkEnded,
    PoolTimedOut,
    WorkTimedOut,
    WorkStopped,
    WorkCanceled,
    WorkRejected,
    WorkDiscarded,
    WorkLogic,
}
```