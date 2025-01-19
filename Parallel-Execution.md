複数のスレッドを使用して、ループを効率的に並列実行することを可能にします。この機能は、インデックスループ（`For`）、コレクションベースのループ（`ForEach`）、および `ConcurrentObservableCollection` の監視（`Watch`）をサポートしています。

## For
`For` は指定されたインデックス範囲でループを並列実行するために設計されています。さまざまな種類のコレクションを処理でき、柔軟なオーバーロードを備えています。

### オーバーロード
1. `For(int start, int end, Action<int> body, int step = 1, string groupName = null)`  
   `start` から `end` までのループを実行し、各インデックスに対して指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.For(0, 10, (i) => DoSomething(i)).Wait();
   // ループ後に何かをする
   ```
2. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null)`  
   コレクションに対して `start` から `end` までのループを実行し、各要素に指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.For(0, 10, list, (item) => DoSomething(item)).Wait();
   // ループ後に何かをする
   ```
3. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null)`  
   コレクションに対して `start` から `end` までのループを実行し、各要素およびそのインデックスに指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.For(0, 10, list, (item, i) => DoSomething(item, i)).Wait();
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
   コレクションに対してループを実行し、各要素に指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.ForEach(list, (item) => DoSomething(item)).Wait();
   // ループ後に何かをする
   ```
2. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null)`  
   コレクションに対してループを実行し、各要素およびそのインデックスに指定した操作を実行します。  
   ```csharp
   // ループ前に何かをする
   powerPool.ForEach(list, (item, i) => DoSomething(item, i)).Wait();
   // ループ後に何かをする
   ```

### パラメータ
- `source`: ループ内で処理する要素のソースコレクション。
- `body`: 各ループでソースコレクションの各要素およびそのインデックスに対して実行する操作。
- `groupName` (オプション): タスクグループのオプション名。デフォルトはnullです。

### 戻り値
- [タスクグループオブジェクト](Work-Group#group-control)