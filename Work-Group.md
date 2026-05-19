[`WorkOption.Group`](WorkOption) を使用して、タスクにグループを設定することができます。  
```csharp
powerPool.QueueWorkItem(() =>
{
    // 何かを実行
}, new WorkOption()
{
    Group = "GroupName"
});
```
このように、設定されたグループを使ってタスクの実行を一括で制御することができます。  
```csharp
powerPool.GetGroup("GroupName").Wait();
powerPool.Wait(powerPool.GetGroupMemberSet("GroupName"));
```

### グループオブジェクト
`PowerPool.GetGroup(string groupName)` はグループオブジェクトを返します。このオブジェクトは、そのグループに属するタスクを制御する機能を持っています。

### プロパティ
[読み取り専用]  
**グループ名**  
```csharp
string Name;
```
[読み取り専用]  
**このインスタンスによって識別されるグループの現在のメンバーであるWorkIDの集合を取得します。**
```csharp
ConcurrentSet<WorkID> MemberSet;
```
[読み取り専用]  
**メンバーの総数を取得します。**
```csharp
int MemberCount;
```

### グループ制御
グループオブジェクトには、[スレッドプールとタスク制御](Work-Control) に似た以下のグループ制御機能があります。

|名前|説明|戻り値|
|---|---|---|
|Add(WorkID workID)|タスクをグループに追加します。|タスクが存在しない場合は `false` を返します。 <br />`WorkOption.Group` を変更します。|
|Remove(WorkID workID)|グループからタスクを削除します。|タスクが存在しないか、またはタスクがそのグループに属していない場合は `false` を返します。|
|Wait(bool helpWhileWaiting = false)|そのグループ内のすべてのタスクが完了するまで待機します。||
|Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false)|そのグループ内のすべてのタスクが完了するまで待機します。||
|WaitAsync(bool helpWhileWaiting = false)|そのグループ内のすべてのタスクが完了するまで非同期で待機します。||
|WaitAsync(CancellationToken cancellationToken, bool helpWhileWaiting = false)|そのグループ内のすべてのタスクが完了するまで非同期で待機します。||
|Fetch<TResult>(bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を取得します。|タスクの結果リストを返します。|
|Fetch<TResult>(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を取得します。|タスクの結果リストを返します。|
|Fetch(bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を取得します。|タスクの結果リストを返します。|
|Fetch(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を取得します。|タスクの結果リストを返します。|
|Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を取得します。|タスクの結果リストを返します。|
|FetchAsync<TResult>(bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を非同期で取得します。|タスクの結果リストを返します。|
|FetchAsync<TResult>(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を非同期で取得します。|タスクの結果リストを返します。|
|FetchAsync(bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を非同期で取得します。|タスクの結果リストを返します。|
|FetchAsync(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|タスクの結果を非同期で取得します。|タスクの結果リストを返します。|
|Stop(bool forceStop = false)|そのグループ内のすべてのタスクを停止します。|実行中のスレッドがない場合は `false` を返します。|
|ForceStop(bool forceStop = false)|そのグループ内のすべてのタスクを強制停止します。|実行中のスレッドがない場合は `false` を返します。|
|Pause()|そのグループ内のすべてのタスクを一時停止します。|存在しないタスクのIDリストを返します。|
|Resume()|そのグループ内のすべてのタスクを再開します。|存在しないタスクのIDリストを返します。|
|Cancel()|そのグループ内のすべてのタスクをキャンセルします。|存在しないタスクのIDリストを返します。|