[WorkOption.RetryOption](RetryOption) を設定すると、タスクが例外をスローして実行に失敗した場合、設定に基づいてリトライが行われます。  
リトライ動作（即時リトライまたはタスクキューへの再追加）、リトライ回数、または無制限のリトライを設定できます（リトライを停止するためのプロパティはコールバック関数および `WorkEnded` イベント引数内で提供されます）。

```csharp
powerPool.QueueWorkItem(() =>
{
    throw new Exception();
}, new WorkOption<object>()
{
    RetryOption = new RetryOption()
    {
        RetryBehavior = RetryBehavior.Requeue,
        RetryPolicy = RetryPolicy.Limited,
        MaxRetryCount = 5,
    },
    Callback = (res) =>
    {
        if (res.Status == Status.Failed)
        {
            if (res.RetryInfo.CurrentRetryCount == 2)
            {
                res.RetryInfo.StopRetry = true;
            }
        }
    }
});
```