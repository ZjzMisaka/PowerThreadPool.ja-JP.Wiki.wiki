PowerThreadPool は、同期タスクと非同期タスクの両方をネイティブにサポートしており、同期・非同期タスクをシームレスに混在させることができます。同期・非同期タスクのライフサイクルや結果取得方法も一貫した制御方式を提供します。

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Sync-Async-PlantUML" title="Sync Async PlantUML">
<img alt="image" src="https://github.com/user-attachments/assets/37266939-7d9b-4378-8331-c34763ea18a6" />
</a>

### 同期タスク
PowerThreadPool では、[QueueWorkItem 関数](PowerPool#queueworkitem-同期タスク) を使って、パラメータなし/ありの Action や Func、ジェネリックパラメータや戻り値にも対応した様々な方法で同期タスクを登録できます。  
```csharp
powerPool.QueueWorkItem(() =>
{
    Thread.Sleep(1000);
});
```

### 非同期タスク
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

PowerThreadPool は、非同期タスクも同期タスクと同様にスケジューリング、待機、グループ化、結果収集、キャンセル、一時停止、再開、例外処理など、スレッドプールの統一管理体系に組み込むことができます。これにより、.NET のマルチスレッドや非同期シナリオの複雑性を大幅に簡素化し、開発者は非同期の細部を気にせずビジネスロジックに集中できます。  

非同期タスクのすべての機能は同期タスクと完全に同一です。PowerThreadPool の非同期タスク一元管理は、非同期本来の特性を損なわず、スケジューリングやライフサイクルをスレッドプールで統一的に管理し、「統一されたエントリ・制御」を実現します。ただし、この一元管理下でも非同期タスクの「スレッド非依存性」は保たれており、同期的にブロック実行されたり、スレッドプールのスレッドに強制的に割り当てられることはありません。  

`ConfigureAwait(false)` を使用していないサードパーティ製ライブラリについては: たとえそのコードロジックを変更できなくても、PTP は既定で継続（continuation）間に中断チェックを挿入するため、実行が `await` に到達した時点で依然として `Stop(...)` に応答します。  
`ConfigureAwait(false)` を使用しているサードパーティ製ライブラリについては:
- 制御が必要な場合: `CancellationToken` を受け取るオーバーロードを使用し、そのトークンをサードパーティ製ライブラリに渡すことができます。プール全体に対する `Stop` を呼び出す場合や、現在の Work の ID を引数として `Stop` 関数を呼び出す場合、その通知は正しくこの `CancellationToken` に伝達されます。  
- 制御が不要な場合: そのまま放置してかまいません。PTP はその継続を直接管理しておらず、サードパーティ製ライブラリ側も PTP の高度な機能に依存していないため、管理する必要はありません。

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Async-Swimlane-Diagram" title="Async Swimlane Diagram">
<img src="https://github.com/user-attachments/assets/f1ee50e1-555c-49f1-bb82-f57deaaeba13" />
</a>

### 混合実行
PowerThreadPool では、同期タスクと非同期タスクを混在させて一元管理できます。例：  
```csharp
powerPool.QueueWorkItem(() => {/* 同期タスク */});
powerPool.QueueWorkItem(async () => {/* 非同期タスク */});
```
すべてのタスクは、一貫したインターフェイスで一時停止、再開、キャンセル、グループ化、結果収集などの操作が可能です。
