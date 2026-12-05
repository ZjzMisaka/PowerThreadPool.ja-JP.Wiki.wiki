PowerThreadPool は、同期タスクと非同期タスクの両方をネイティブにサポートしており、同期・非同期タスクをシームレスに混在させることができます。同期・非同期タスクのライフサイクルや結果取得方法も、一貫した制御方式と取得手段を提供します。  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Sync-Async-PlantUML" title="Sync Async PlantUML">
<img alt="image" src="https://github.com/user-attachments/assets/37266939-7d9b-4378-8331-c34763ea18a6" />
</a>

## 同期タスク
PowerThreadPool では、[QueueWorkItem 関数](PowerPool#queueworkitem-同期タスク) を使って、パラメータなし/ありの Action や Func、ジェネリックパラメータや戻り値にも対応した様々な方法で同期タスクを登録できます。  
```csharp
powerPool.QueueWorkItem(() =>
{
    Thread.Sleep(1000);
});
```

## 非同期タスク
PowerThreadPool は `Task` や `Task<TResult>` 型の非同期タスクもネイティブにサポートしており、[QueueWorkItem 関数](PowerPool#queueworkitem-非同期タスク) で非同期タスクを登録できます。  
```csharp
powerPool.QueueWorkItem(async () =>
{
    await Task.Delay(1000);
});
```

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/PTP-Managed-Zone" title="PTP Managed Zone">
<img alt="image" src="https://github.com/user-attachments/assets/f4d9cf19-7a38-41bc-85ad-f92438943b41" />
</a>

PowerThreadPool は、非同期タスクも同期タスクと同様に、スケジューリング、待機、グループ化、結果収集、キャンセル、一時停止、再開、例外処理など、スレッドプールの統一管理体系に組み込むことができます。これにより、.NET のマルチスレッドや非同期シナリオの複雑性を大幅に簡素化し、開発者は非同期の細部を気にせずビジネスロジックに集中できます。  

非同期タスクの機能は同期タスクと一貫性を保っています。PowerThreadPool による非同期タスクの一元管理は、非同期本来の特性を犠牲にすることなく、タスクのスケジューリングやライフサイクルをスレッドプールで統一的に管理し、「統一されたエントリ・統一された制御」を実現します。  
この統合管理の下では、非同期操作はスレッド非依存性を維持します。つまり、未完了の操作を待機している間も`Worker`を解放し、長時間実行されるブロッキング`Worker`実行に変換されません。  

### なぜこのような設計なのか

PTP が行っていることの本質は、「非同期の継続 (continuation) も 1 つの `Work` として管理し、それを PTP のスケジューリング・制御・統計の仕組みに引き込み続ける」ということです。  
これにより、タスクは一時停止や停止といった機能の恩恵を受けられ、`WorkOption` の設定（例：WorkPriority、ThreadPriority、IsBackground、LongRunningなど）も、PTP によって管理される非同期タスクの各継続に対して有効であり続けます。  

**例 1. `WorkOption` における設定（WorkPriority を例とする場合）**  
PTP を使うことで、タスク全体が優先度管理を受け、正しくオーケストレーションされます。  
一方、単純に `Task` でラップしてしまうと、多くの場合次のような理想的でない 2 パターンのどちらかを選ばざるを得ません:  

- 「開始時だけ優先度を守る」パターン: 最も一般的なラップ方法で、優先度は非同期タスクの開始順序だけを決め、継続実行の順序には影響しません。  
- 「高優先度のタスクがすべて終わるまで、低優先度のタスクは一切実行しない」パターン: 高優先度タスクが非同期 I/O 中であっても、かつスレッドに空きがあるにもかかわらず、低優先度タスクを挿み込めません。これにより、リソースの大きな無駄と、`async` による本来の並行性の価値が損なわれます。  

ベンチマークを見てみましょう:優先度スケジューリングをサポートする一般的でシンプルなスレッドプールのインスタンスをいくつか構築し、PTPと比較しました。異なる優先度のタスクを投入し、総実行時間と高優先度タスクの総実行時間を観察しました。  
その結果、総実行時間は同等であるものの、PTPの高優先度タスクの総実行時間は他の実装のおよそ2分の1から3分の1程度に留まることが分かります。  

**BenchmarkTotalExecutionTimeOfAllPriorityWork**  
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of these 600 tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 985.9 ms | 0.26 ms | 0.20 ms |  1.00 |   1.56 MB |        0.80 |
| TestPriorityPropagatedViaPerPriorityLane  | 989.4 ms | 0.51 ms | 0.40 ms |  1.00 |   1.69 MB |        0.87 |
| TestPriorityPropagatedViaSyncContext      | 985.5 ms | 1.23 ms | 1.02 ms |  1.00 |    1.6 MB |        0.82 |
| TestPowerThreadPool                       | 986.0 ms | 0.31 ms | 0.26 ms |  1.00 |   1.95 MB |        1.00 |

**BenchmarkTotalExecutionTimeOfHighPriorityWork**  
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of the 200 high priority tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 972.3 ms | 19.14 ms |  35.48 ms |  2.82 |    0.12 |   1.53 MB |        1.00 |
| TestPriorityPropagatedViaPerPriorityLane  | 673.8 ms | 51.57 ms | 152.06 ms |  1.96 |    0.44 |   1.54 MB |        1.01 |
| TestPriorityPropagatedViaSyncContext      | 682.8 ms | 38.38 ms | 110.75 ms |  1.98 |    0.32 |   1.57 MB |        1.02 |
| TestPowerThreadPool                       | 344.5 ms |  6.66 ms |   8.18 ms |  1.00 |    0.03 |   1.53 MB |        1.00 |

**例 2. 制御プリミティブ:**  
`PauseIfRequestedAsync` や `StopIfRequested` のような、現在の `Worker` コンテキストを必要とする制御 API は、通常 PTP の Worker 上から呼び出されることが前提になっています。  
たとえば `PauseIfRequestedAsync` は、現在の `Worker` を取得できない場合、`InvalidOperationException` をスローします。  
```csharp
// Directly get current thread worker since it is guaranteed to exist
// If not, just let Work execute failed
if (!GetCurrentThreadWorker(out worker))
{
    throw new InvalidOperationException("PauseIfRequested must be called on a PowerPool worker thread.");
}
```
継続を PTP 側で管理することにより、ユーザーは自分の非同期タスクの「どこで」これらのプリミティブを呼び出してもよくなり、  
「たしかに `QueueWorkItem` に渡した関数の中で `PauseIfRequestedAsync` を呼んだはずなのに、なぜ `InvalidOperationException` が投げられるのか」  
といった混乱に悩まされる必要がなくなります。  

例 3. 実行時間の統計:  
非同期タスクが、`Worker` 上で実行される複数の小さな断片に分割されることで、PTP はそれらの断片が実際に `Worker` を占有していた時間だけを累積できます。  
つまり、`await` 外側で発生する I/O 待ちの時間を実行時間に含めずに済みます。  
その結果、非同期タスクと同期タスクの双方について、統一された `ExecuteResult` / `WorkEndedEventArgs` で実行統計を確認できるようになり、同時に async が I/O 待ちの間はスレッドを占有しないという特性も維持されます。  

### サードパーティコードとの連携

サードパーティ製コード自体は PTP の高度な機能に依存していませんが、.NET エコシステムにおける標準的な制御手段は、依然として `CancellationToken` を用いる形です。  
つまり、サードパーティコードを呼び出す際に `CancellationToken` を渡すという要件は、依然として「存在し、かつ重要である」と言えます。  

`ConfigureAwait(false)` を使用していないサードパーティ製ライブラリについて:  
そのコードロジック自体を変更できないとしても、PTP は既定で継続 (continuation) の間に割り込みチェックを挿入するため、実行が `await` に到達したタイミングでも `Stop(...)` による停止要求に応答できます。  
もちろん、`CancellationToken` を受け取るオーバーロードを使い、その `CancellationToken` をサードパーティライブラリに渡すことで、制御範囲をより深いところまで届けることも可能です。  

`ConfigureAwait(false)` を使用しているサードパーティ製ライブラリについて:  
- 制御が必要な場合: `CancellationToken` を受け取るオーバーロードを利用し、そのトークンをサードパーティライブラリに渡してください。プール全体に対して `Stop` を呼び出す場合や、現在の Work の ID を引数として `Stop` 関数を呼び出す場合、その通知は正しくこの `CancellationToken` に伝達されます。  
- 制御が不要な場合: そのままにして構いません。PTP はその継続 (continuation) を直接管理しておらず、サードパーティライブラリ側も PTP の高度な機能に依存していないため、あえて管理対象に含める必要はありません。  

サードパーティライブラリ内部で `ConfigureAwait(false)` を使っているかどうかは、そのライブラリ内部の継続が PTP のコンテキストを経由するかどうかにだけ影響します。  
ライブラリ内部で `ConfigureAwait(false)` が使われているか否かにかかわらず、ユーザーコード側の「入口」の `await` 以降の継続は、再び PTP の Worker に戻ってきます。そのため、ユーザーはこれらの継続の中で、引き続き PTP の各種機能を正しく利用できます。  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Async-Swimlane-Diagram" title="Async Swimlane Diagram">
<img src="https://github.com/user-attachments/assets/f1ee50e1-555c-49f1-bb82-f57deaaeba13" />
</a>

例外として、ユーザーコード自身が `ConfigureAwait(false)` を呼び出した場合は、その後の継続が PTP の管理から「逃げる」ことは避けられません。  
`ConfigureAwait(false)` を明示的に呼び出す前に、その結果として何が起こるかを理解しておく必要があります。本ドキュメントの他の部分でも同様の前提に立っています。  

## 混合実行
PowerThreadPool では、同期タスクと非同期タスクを同時に混在させつつ、一元的に管理できます。例:  
```csharp
powerPool.QueueWorkItem(() => {/* 同期タスク */});
powerPool.QueueWorkItem(async () => {/* 非同期タスク */});
```
すべてのタスクは、一貫したインターフェイスを通して一時停止、再開、キャンセル、グループ化、結果収集などの操作を行うことができます。