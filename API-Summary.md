| 名前 | 概要 | 結果 |
|---|---|---|
| QueueWorkItem<...>(...) | タスクをキューに追加して実行を待機します。 | タスクID |
| QueueWorkItemAsync<...>(...) | 非同期タスクをキューに追加して実行を待機します。 | タスクID |
| PauseIfRequested() | タスクロジック内でこの関数を呼び出すと、ユーザーが Pause(...) を呼び出した場合に一時停止できます。 | - |
| StopIfRequested(Func<bool> beforeStop = null) | タスクロジック内でこの関数を呼び出すと、ユーザーが Stop(...) を呼び出した場合に停止できます。<br>ロジックを終了するため、この関数は PowerThreadPool.Exceptions.WorkStopException をスローします。この例外をキャッチしないでください。<br>この方法でロジックを終了したくない場合 (例えば、非管理リソースを終了前に解放する必要がある場合)、CheckIfRequestedStop を使用することをお勧めします。 | - |
| CheckIfRequestedStop() | タスクロジック内でこの関数を呼び出し、停止要求 (ユーザーが Stop(...) を呼び出した場合) を確認します。<br>true を返した場合、非管理リソースの解放などの事前操作を実行してから安全にロジックを終了できます。 | 停止要求の有無 |
| Wait(bool helpWhileWaiting = false) | 呼び出し元スレッドをすべてのタスクが終了するまでブロックします。 | - |
| Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false) | 呼び出し元スレッドをすべてのタスクが終了するまでブロックします。 | - |
| Wait(WorkID id, bool helpWhileWaiting = false) | 指定されたタスクが終了するまで呼び出し元スレッドをブロックします。 | タスクが実行されていない場合は false を返します |
| Wait(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false) | 指定されたタスクが終了するまで呼び出し元スレッドをブロックします。 | タスクが実行されていない場合は false を返します |
| Wait(IEnumerable<WorkID> idList, bool helpWhileWaiting = false) | 指定されたタスクが終了するまで呼び出し元スレッドをブロックします。 | 実行されていないタスクのIDリストを返します |
| Wait(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false) | 指定されたタスクが終了するまで呼び出し元スレッドをブロックします。 | 実行されていないタスクのIDリストを返します |
| WaitAsync(bool helpWhileWaiting = false) | すべてのタスクが終了するまでスレッドを非同期にブロックします。 | Task |
| WaitAsync(CancellationToken cancellationToken, bool helpWhileWaiting = false) | すべてのタスクが終了するまでスレッドを非同期にブロックします。 | Task |
| WaitAsync(WorkID id, bool helpWhileWaiting = false) | 指定されたタスクが終了するまでスレッドを非同期にブロックします。 | (Task) タスクが実行されていない場合は false を返します |
| WaitAsync(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false) | 指定されたタスクが終了するまでスレッドを非同期にブロックします。 | (Task) タスクが実行されていない場合は false を返します |
| WaitAsync(IEnumerable<WorkID> idList, bool helpWhileWaiting = false) | 指定されたタスクが終了するまでスレッドを非同期にブロックします。 | (Task) 実行されていないタスクのIDリストを返します |
| WaitAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false) | 指定されたタスクが終了するまでスレッドを非同期にブロックします。 | (Task) 実行されていないタスクのIDリストを返します |
| Fetch<TResult>(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false) | タスクの結果を取得します。 | タスク結果 |
| Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false) | 条件に基づいてタスクの結果を取得します。 | タスク結果のリストを返します |
| FetchAsync<TResult>(WorkID id, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync(WorkID id, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync(IEnumerable<WorkID> idList, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| FetchAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false) | タスクの結果を非同期で取得します。 | (Task) タスク結果 |
| Stop() | すべてのタスクを停止します。| スレッドが実行されていない場合は false を返します |
| ForceStop() | すべてのタスクを強制停止します。Thread.Interrupt() を呼び出します。 | スレッドが実行されていない場合は false を返します |
| Stop(WorkID id) | ID に基づいてタスクを停止します。 | タスクが存在しない、または完了している場合は false を返します |
| ForceStop(WorkID id) | ID に基づいてタスクを強制停止します。Thread.Interrupt() を呼び出します。 | タスクが存在しない、または完了している場合は false を返します |
| Stop(IEnumerable<WorkID> idList) | ID リストに基づいてタスクを停止します。| 存在しない、または未完了のタスクの ID リストを返します |
| ForceStop(IEnumerable<WorkID> idList) | ID リストに基づいてタスクを強制停止します。Thread.Interrupt() を呼び出します。 | 存在しない、または未完了のタスクの ID リストを返します |
| Pause() | すべてのスレッドを一時停止します。 | - |
| Pause(WorkID id) | ID に基づいてスレッドを一時停止します。 | タスク ID が存在する場合 |
| Pause(IEnumerable<WorkID> idList) | ID リストに基づいてスレッドを一時停止します。 | 存在しないタスクの ID リストを返します |
| Resume(bool resumeThreadPausedById = false) | すべてのスレッドを再開します。 | - |
| Resume(WorkID id) | ID に基づいてスレッドを再開します。 | タスク ID が存在する場合 |
| Resume(IEnumerable<WorkID> idList) | ID リストに基づいてスレッドを再開します。 | 存在しないタスクの ID リストを返します |
| Cancel() | 実行されていないすべてのタスクをキャンセルします。 | - |
| Cancel(WorkID id) | 指定された ID のタスクをキャンセルします (タスクがまだ実行されていない場合)。 | 成功したかどうか |
| GetGroup() | グループオブジェクトを取得します。 | グループオブジェクト |
| GetGroupMemberList() | グループのすべてのメンバーを取得します。 | タスク ID リスト |
| AddWorkToGroup(string groupName, WorkID workID) | タスクをグループに追加します。 | タスクが存在しない場合は false を返します。<br />WorkOption.Group を変更します。 |
| RemoveWorkFromGroup(string groupName, WorkID workID) | グループからタスクを削除します。 | タスクまたはグループが存在しない、またはタスクがそのグループに属していない場合は false を返します。 |
| SetGroupRelation(string parentGroup, string childGroup) | グループ関係を設定します。 | - |
| RemoveGroupRelation(string parentGroup, string childGroup = null) | グループ関係を削除します。 | 成功したかどうか |
| ResetGroupRelation() | グループ関係をリセットします。 | - |
| For(int start, int end, Action<int> body, int step = 1, string groupName = null) | start から end までの反復処理を並列的に実行します。 | グループオブジェクト |
| ForAsync(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)
start | start から end までの反復処理を並列的に実行します。 | グループオブジェクト |
| For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null) | start から end までの反復処理を並列的に実行します。 | グループオブジェクト |
| ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null) | start から end までの反復処理を並列的に実行します。 | グループオブジェクト |
| For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null) | start から end までの反復処理を並列的に実行します。 | グループオブジェクト |
| ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null) | start から end までの反復処理を並列的に実行します。 | グループオブジェクト |
| ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null) | ソースコレクション内の各要素に対して並列的なループを作成し、指定された操作を実行します。 | グループオブジェクト |
| ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null) | ソースコレクション内の各要素に対して並列的なループを作成し、指定された操作を実行します。 | グループオブジェクト |
| ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null) | ソースコレクション内の各要素に対して並列的なループを作成し、指定された操作を実行します。 | グループオブジェクト |
| ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null) | ソースコレクション内の各要素に対して並列的なループを作成し、指定された操作を実行します。 | グループオブジェクト |
| Watch<TSource>(ConcurrentObservableCollection<TSource> source, Action<TSource> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null) | 監視可能なコレクションの変化を監視し、指定されたアクションを使用してコレクション内の各要素を処理します。 | グループオブジェクト |
| WatchAsync<TSource>(ConcurrentObservableCollection<TSource> source, Func<TSource, Task> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null) | 監視可能なコレクションの変化を監視し、指定されたアクションを使用してコレクション内の各要素を処理します。 | グループオブジェクト |
| StopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false) | 監視可能なコレクションの変化を監視する作業を停止します。 | - |
| ForceStopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false) | 監視可能なコレクションの変化を監視する作業を強制停止します。 | - |
| Start() | スレッド プールの実行を開始します (PowerPoolOption.StartSuspended が true の場合のみ)。 | - |
| ClearResultStorage() | 結果ストレージをクリアします。 | - |
| ClearResultStorage(WorkID workID) | 指定されたタスク ID の結果ストレージをクリアします。 | - |
| ClearResultStorage(IEnumerable<WorkID> workIDList) | 指定されたタスク ID リストの結果ストレージをクリアします。 | - |
| ClearFailedWorkRecord() | 失敗したタスクの記録をクリアします。 | - |
| Dispose() | すべてのタスクスレッドを停止、強制停止、および終了しようとします。 | - |