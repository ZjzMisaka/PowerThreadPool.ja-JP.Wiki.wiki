`[WorkOption.RunningTimerOption](RunningTimerOption)` を設定した後、`Action<RunningTimerElapsedEventArgs> Elapsed` は時間間隔が経過したときにトリガーされますが、スレッドプールが実行状態にある場合にのみ発生します。

## RunningTimerElapsedEventArgs

### プロパティ

**[読み取り専用]**  
**`System.Timers.Timer.Elapsed` イベントがトリガーされた日時。**  
```csharp
DateTime SignalTime;
```

**[読み取り専用]**  
**スレッドプールの実行時間。**  
```csharp
TimeSpan RuntimeDuration;
```

## サンプル

```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption
{
    RunningTimerOption = new RunningTimerOption
    {
        Elapsed = (e) =>
        {
            // 500ミリ秒ごとに操作を実行

            // トリガーされた日時: e.SignalTime
            // 実行時間: e.RuntimeDuration
        },
        Interval = 500,
    }
});
```