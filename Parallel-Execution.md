複数のスレッドを使用して、ループを効率的に並列実行することを可能にします。この機能は、インデックスループ（`For`）、コレクションベースのループ（`ForEach`）、および `ConcurrentObservableCollection` の監視（`Watch`）をサポートしています。

## For
`For` は指定されたインデックス範囲でループを並列実行するために設計されています。さまざまな種類のコレクションを処理でき、柔軟なオーバーロードを備えています。

### オーバーロード
1. `For(int start, int end, Action<int> body, int step = 1, string groupName = null)`  
    `ForAsync(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)`  
   `start` から `end` までのループを実行し、各インデックスに対して指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.For(0, 10, (i) => DoSomething(i)).Wait();
   powerPool.ForAsync(0, 10, async (i) => await DoSomething(i)).Wait();
   // ループ後に何かをする
   ```
2. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null)`  
    `ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null)`  
   コレクションに対して `start` から `end` までのループを実行し、各要素に指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.For(0, 10, list, (item) => DoSomething(item)).Wait();
   powerPool.ForAsync(0, 10, list, async (item) => await DoSomething(item)).Wait();
   // ループ後に何かをする
   ```
3. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null)`  
    `ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null)`  
   コレクションに対して `start` から `end` までのループを実行し、各要素およびそのインデックスに指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.For(0, 10, list, (item, i) => DoSomething(item, i)).Wait();
   powerPool.ForAsync(0, 10, list, async(item, i) => await DoSomething(item, i)).Wait();
   // ループ後に何かをする
   ```

### パラメータ
- `start`: ループの開始インデックス。
- `end`: ループの終了インデックス。
- `source`: ループ内で処理する要素のソースコレクション。
- `body`: 各ループの反復で実行される操作。ソースコレクションの要素および反復インデックスを受け取ります。  
- `step` (オプション): 各ループの反復のステップ値。デフォルトは1です。
- `groupName` (オプション): タスクグループのオプション名。デフォルトはnullです。

### 戻り値
- [タスクグループオブジェクト](Work-Group#group-control)

## ForEach
`ForEach` はコレクションを並列に反復処理し、各要素に指定した操作を適用するために設計されています。この機能は、コレクション要素を同時に処理する必要があるシナリオに適しています。

### オーバーロード
1. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null)`  
    `ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null)`  
   コレクションに対してループを実行し、各要素に指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.ForEach(list, (item) => DoSomething(item)).Wait();
   powerPool.ForEachAsync(list, async (item) => await DoSomething(item)).Wait();
   // ループ後に何かをする
   ```
2. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null)`  
    `ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null)`  
   コレクションに対してループを実行し、各要素およびそのインデックスに指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.ForEach(list, (item, i) => DoSomething(item, i)).Wait();
   powerPool.ForEachAsync(list, async (item, i) => await DoSomething(item, i)).Wait();
   // ループ後に何かをする
   ```

### パラメータ
- `source`: ループ内で処理する要素のソースコレクション。
- `body`: 各ループでソースコレクションの各要素およびそのインデックスに対して実行する操作。
- `groupName` (オプション): タスクグループのオプション名。デフォルトはnullです。

### 戻り値
- [タスクグループオブジェクト](Work-Group#group-control)

## Watch

`Watch` は、監視可能なコレクション（observable collection）の変化を監視し、指定されたアクションを使用してコレクション内の各要素を処理します。このメソッドは、動的なコレクションを扱い、変化に応じてその要素に対して操作を実行する必要がある場合に特に便利です。  
コレクションが変化した場合、コレクション内のすべての要素が抽出され、ユーザー指定のアクションに渡されて処理されます。作業がキャンセル、停止、または例外が発生した場合、要素はコレクションに戻されます。

### オーバーロード
1. `Watch<TSource>(ConcurrentObservableCollection<TSource> source, Action<TSource> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)`  
    `WatchAsync<TSource>(ConcurrentObservableCollection<TSource> source, Func<TSource, Task> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)`  
   監視可能なコレクションの変化を監視し、指定されたアクションを使用してコレクション内の各要素を処理します。
   ```csharp
   // Watch 前の操作
   powerPool.Watch(collection, (i) => Dosomething(i));
   powerPool.WatchAsync(collection, async (i) => await Dosomething(i));
   // Watch 後の操作
   ```

### パラメータ
- `source`：  
  監視および処理対象の監視可能なコレクション（`ConcurrentObservableCollection<TSource>`）。
- `body`**：  
  コレクション内の各要素に対して実行するアクション（`Action<TSource>`）。このアクションは、個々のアイテムに適用するロジックを定義します。
- `addBackWhenWorkCanceled`（オプション）：  
  作業がキャンセルされた場合、要素はコレクションに戻されます。デフォルトは `true`。
- `addBackWhenWorkStopped`（オプション）：  
  作業が停止された場合、要素はコレクションに戻されます。デフォルトは `true`。
- `addBackWhenWorkFailed`（オプション）：  
  例外が発生した場合、要素はコレクションに戻されます。デフォルトは `true`。
- `groupName`（オプション）：  
  グループ名を表す文字列。指定されていない場合、ユニークな識別子が自動生成されます。デフォルトは `null`。

### 戻り値
- [タスクグループオブジェクト](Work-Group#group-control)

---

## StopWatching

`StopWatching` は、監視可能なコレクションの変化を監視する作業を停止します。このメソッドは、コレクションの更新を処理する必要がなくなった場合や、関連するタスクを中止する必要がある場合に便利です。

### オーバーロード
1. `StopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false)`  
   監視可能なコレクションの変化を監視する作業を停止します。
   ```csharp
   // Watch 後の操作
   powerPool.StopWatching(collection);
   ```

2. `ForceStopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false)`  
    監視可能なコレクションの変化を監視する作業を強制停止します。
    ```csharp
    // After watching
    powerPool.StopWatching(collection);
    ```

### パラメータ
- `source`：  
  監視を停止する対象の監視可能なコレクション（`ConcurrentObservableCollection<TSource>`）。
- `keepRunning`（オプション）：  
  既存のタスクを引き続き実行するかどうかを示すブール値。デフォルトは `false`。
- `forceStop`（オプション）：  
  実行中のすべてのタスクを強制的に停止するかどうかを示すブール値。デフォルトは `false`。