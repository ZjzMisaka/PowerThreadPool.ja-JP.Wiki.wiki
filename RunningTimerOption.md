## プロパティ  
**イベントがトリガーされる間隔 (ミリ秒)。**  
```csharp
double Interval;
```
**間隔が到達したときにトリガーされますが、スレッドプールが動作中の場合に限ります。**  
```csharp
Action<RunningTimerElapsedEventArgs> Elapsed;
```