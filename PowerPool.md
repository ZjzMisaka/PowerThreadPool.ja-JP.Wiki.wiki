## プロパティ

**PowerPoolOption**
```csharp
PowerPoolOption PowerPoolOption;
```
**プールのアイドルチェックを実行するかどうかを示します**
```csharp
bool EnablePoolIdleCheck;
```
[読み取り専用]  
**スレッドプールが実行中かどうか**
```csharp
bool PoolRunning;
```
[読み取り専用]  
**スレッドプールが停止中かどうか (ユーザーが `Stop(...)` を呼び出した場合)**  
**スレッドプールがアイドル状態になると、`PoolStopping` は `false` に変わります。**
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
**待機中のタスク ID リスト**
```csharp
IEnumerable<string> WaitingWorkList;
```
[読み取り専用]  
**失敗したタスク数**  
スレッドプールを再起動すると、この値はゼロにリセットされます。
```csharp
int FailedWorkCount;
```
[読み取り専用]  
**失敗したタスク ID リスト**  
スレッドプールを再起動すると、このリストはクリアされます。
```csharp
IEnumerable<string> FailedWorkList;
```
[読み取り専用]  
**実行中のワーカー数**
```csharp
int RunningWorkerCount;
```
[読み取り専用]  
**存続しているワーカー数**
```csharp
int AliveWorkerCount;
```
[読み取り専用]  
**長時間実行中のワーカー数**
```csharp
int LongRunningWorkerCount;
```
[読み取り専用]  
**キュー内の総待機時間 (ミリ秒)**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
long TotalQueueTime;
```
[読み取り専用]  
**総実行時間 (ミリ秒)**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
long TotalExecuteTime;
```
[読み取り専用]  
**平均キュー待機時間 (ミリ秒)**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
long AverageQueueTime;
```
[読み取り専用]  
**平均実行時間 (ミリ秒)**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
long AverageExecuteTime;
```
[読み取り専用]  
**キューに入ってから完了するまでの平均総時間 (ミリ秒)**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
long AverageElapsedTime;
```
[読み取り専用]  
**キューに入ってから完了するまでの総時間 (ミリ秒)**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
long TotalElapsedTime;
```
[読み取り専用]  
**スレッドプールの稼働時間**  
スレッドプールを再起動すると、この値はリセットされます。
```csharp
TimeSpan RuntimeDuration;
```

## イベント

```csharp
event EventHandler<EventArgs> PoolStarted;
```
```csharp
event EventHandler<PoolIdledEventArgs> PoolIdled;
```
```csharp
event EventHandler<RunningWorkerCountChangedEventArgs> RunningWorkerCountChanged;
```
```csharp
event EventHandler<WorkStartedEventArgs> WorkStarted;
```
```csharp
event EventHandler<WorkEndedEventArgs> WorkEnded;
```
```csharp
event EventHandler<EventArgs>PoolTimedOut;
```
```csharp
event EventHandler<WorkTimedOutEventArgs>WorkTimedOut;
```
```csharp
event EventHandler<WorkStoppedEventArgs> WorkStopped;
```
```csharp
event EventHandler<WorkCanceledEventArgs> WorkCanceled;
```
```csharp
event EventHandler<ErrorOccurredEventArgs> ErrorOccurred;
```

## 関数

**[API Summary](API-Summary) をご覧ください。**

### QueueWorkItem
```csharp
string QueueWorkItem<T1>(Action<T1> action, T1 param1, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1>(Action<T1> action, T1 param1, WorkOption option);
string QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, WorkOption option);
string QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
string QueueWorkItem(Action action, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem(Action action, WorkOption option);
string QueueWorkItem(Action<object[]> action, object[] param, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem(Action<object[]> action, object[] param, WorkOption option);
string QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, WorkOption option);
string QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, WorkOption option);
string QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
string QueueWorkItem<TResult>(Func<TResult> function, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<TResult>(Func<TResult> function, WorkOption option);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, WorkOption option);
string QueueWorkItemAsync(Func<Task> asyncFunc, Action<ExecuteResult<object>> callBack = null);
string QueueWorkItemAsync(Func<Task> asyncFunc, WorkOption option);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, Action<ExecuteResult<TResult>> callBack = null);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, WorkOption<TResult> option);
string QueueWorkItemAsync(Func<Task> asyncFunc, out Task task, Action<ExecuteResult<object>> callBack = null);
string QueueWorkItemAsync(Func<Task> asyncFunc, out Task task, WorkOption option);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, WorkOption<TResult> option);
```

### 制御
```csharp
void PauseIfRequested();
void StopIfRequested(Func<bool> beforeStop = null);
bool CheckIfRequestedStop();
void Wait(bool helpWhileWaiting = false);
bool Wait(string id, bool helpWhileWaiting = false);
List<string> Wait(IEnumerable<string> idList, bool helpWhileWaiting = false);
async Task WaitAsync(bool helpWhileWaiting = false);
async Task<bool> WaitAsync(string id, bool helpWhileWaiting = false);
async Task<IEnumerable<string>> WaitAsync(IEnumerable<string> idList, bool helpWhileWaiting = false);
ExecuteResult<TResult> Fetch<TResult>(string id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<object> Fetch(string id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(IEnumerable<string> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<object>> Fetch(IEnumerable<string> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false);
async Task<ExecuteResult<TResult>> FetchAsync<TResult>(string id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
async Task<ExecuteResult<object>> FetchAsync(string id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
async Task<List<ExecuteResult<TResult>>> FetchAsync<TResult>(IEnumerable<string> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
async Task<List<ExecuteResult<object>>> FetchAsync(IEnumerable<string> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
bool Stop(bool forceStop = false);
bool Stop(string id, bool forceStop = false);
List<string> Stop(IEnumerable<string> idList, bool forceStop = false);
void Pause();
bool Pause(string id);
List<string> Pause(IEnumerable<string> idList);
void Resume(bool resumeWorkPausedByID = false);
bool Resume(string id);
List<string> Resume(IEnumerable<string> idList);
void Cancel();
bool Cancel(string id);
List<string> Cancel(IEnumerable<string> idList);
```

### グループ
```csharp
Group GetGroup(string groupName);
IEnumerable<string> GetGroupMemberList(string groupName);
bool AddWorkToGroup(string groupName, string workID);
bool RemoveWorkFromGroup(string groupName, string workID);
void SetGroupRelation(string parentGroup, string childGroup);
bool RemoveGroupRelation(string parentGroup, string childGroup = null);
void ResetGroupRelation();
```

### 並列実行
```csharp
Group For(int start, int end, Action<int> body, int step = 1, string groupName = null);
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null);
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null);
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null);
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null);
```

### その他
```csharp
void Start();
void ClearResultStorage();
void ClearResultStorage(string workID);
void ClearResultStorage(IEnumerable<string> workIDList);
void ClearFailedWorkRecord();
void Dispose();
```