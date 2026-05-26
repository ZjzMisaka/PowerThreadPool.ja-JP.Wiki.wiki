PTP はロックの使用を避けるため、細粒度な状態機械の原子的な遷移を利用します。本ドキュメントは、その仕組みを開発者が理解しやすくすることで、開発の難易度を下げることを目的としています。  
大部分は CAS ベースの楽観的並行制御であり、CAS が失敗した場合はそのままスキップ／復旧を行い、一部のみスピンウェイトを使用します。スピンウェイトの対象となる処理は瞬時に完了する操作である必要があります。  
PTP の状態機械は基本的に（実際にはすべて）最終状態のみを気にするため、ABA 問題を考慮する必要はありません。  

## PowerPool 状態機械

|状態機械|説明|値|
|----|----|----|
|PoolState|スレッドプール自身の実行状態|NotRunning (Default), IdleChecked, Running|
|CanCreateNewWorker|スレッド作成時のスロットリング。並行時にスレッドを作り過ぎることを防止する|Allowed (Default), NotAllowed|
|CanDeleteRedundantWorker|スレッド上限超過時にスレッドを破棄する際のスロットリング。並行時に不要なスレッドを破棄しないようにする|Allowed (Default), NotAllowed|

### PoolState

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|PoolIdled イベントおよびその他のクリーンアップが完了したとき|NotRunning|||
|実行中に、実行中・待機中・非同期タスクが一つも存在しないと検出したとき|IdleChecked (CAS)|そのままスキップ||
|タスクをキューに投入しようとした際、現在が NotRunning 状態のとき|Running (CAS)|そのままスキップ||

### CanCreateNewWorker

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|スレッドを作成しようとするとき|NotAllowed (CAS)|そのままスキップ||
|スレッド作成が完了したとき|Allowed|||

### CanDeleteRedundantWorker

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|スレッドを破棄しようとするとき|NotAllowed (CAS)|そのままスキップ||
|スレッド破棄が完了したとき|Allowed|||
|スレッドを破棄する必要がないと二重確認できたとき|Allowed|||

## Worker 状態機械

|状態機械|説明|値|
|----|----|----|
|WorkerState|Worker の実行状態|Idle (Default), Running, ToBeDisposed|
|CanDispose|Dispose の多重呼び出しを防止するために使用|Allowed (Default), NotAllowed|
|CanForceStop|ForceStop の多重呼び出しを防止するために使用|Allowed (Default), NotAllowed|
|CanGetWork|この Worker が新しい Work を受け入れ可能かどうかを示す|Allowed, NotAllowed (Default), ToBeDisabled, Disabled|
|WorkStealability|この Worker がタスクをワークスティールされ得るかどうかを示す|Allowed (Default), NotAllowed|
|WorkHeldState|現在の Work を強制的に保持するかどうかを示す|NotHeld (Default), Held|

### WorkerState

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|新しいタスクがキューに投入されたとき|Running (CAS)|CAS は直前の状態判定に使用される。失敗しても影響なし。CAS 前が Idle なら初期化し、それ以外なら単にエンキューまたは DAC Inbox へ投入する。||
|スレッドを自然に破棄する必要があるとき|ToBeDisposed (CAS)|CanGetWork の状態を復元してスキップ|CanGetWork=Disabled|
|スレッド数上限超過によりスレッドを破棄する必要があるとき|ToBeDisposed||CanDeleteRedundantWorker=NotAllowed<br>&<br>CanGetWork=Disabled|
|実際に Idle 状態へ遷移したとき|Idle||CanGetWork=ToBeDisabled|
|補助実行用の一時 Worker を作成したとき|Running|||
|補助実行用の一時 Worker を終了したとき|Idle|||
|強制停止を開始したとき|ToBeDisposed|||

### CanDispose

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|Dispose 時|NotAllowed (CAS)|そのままスキップ||

### CanForceStop

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|強制停止を準備するとき|NotAllowed (CAS)|そのままスキップ。戻り値が紐づいている場合は、強制停止失敗を表す戻り値を返す||
|強制停止時、WorkerState がすでに非 Running 状態であるとき|Allowed|||

### CanGetWork

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|Worker が不足により新規作成されたとき|Allowed|||
|Idle 状態の Worker を起こそうとしたとき|NotAllowed (CAS)|スキップして Idle 集合に戻す||
|実行中の Worker を取得して新タスクをエンキューしようとしたとき|NotAllowed (CAS)|そのままスキップ||
|現在の Worker より新タスク投入に適した Worker が見つかったとき|Allowed|||
|強制停止時|Disabled|||
|Worker 数が上限を超え、破棄対象として試行されたとき|Disabled (CAS)|そのままスキップ|CanDeleteRedundantWorker=NotAllowed|
|スレッドを破棄する必要がないと二重確認できたとき|Allowed|||
|新タスクのエンキューが完了したとき（窃取を除く）|Allowed|||
|Idle 状態への遷移を試みるとき|ToBeDisabled (CAS)|そのままスキップ||
|Idle 状態への遷移を試みたが、その時間窓内に新タスクを取得したとき|Allowed (CAS)|CAS は開発時検証のためだけに使用||
|Idle 状態への遷移に成功し、かつキープアライブ設定がないとき|Disabled (CAS)|CAS は開発時検証のためだけに使用||
|Idle 状態への遷移に成功し、起床待ちまたはキープアライブのタイムアウト破棄待ちのとき|Allowed (CAS)|CAS は開発時検証のためだけに使用||
|スレッドを自然に破棄する必要があるとき|Disabled (CAS)|スピンを用いる。成功するか、すでに Disabled 状態（失敗していても状態要件を満たしている）になった時点でスピンを必ず抜ける|| 
|スレッドの自然破棄が失敗したとき（競合により、当該 Worker がすでに実行に復帰している）|Allowed (CAS)|CAS は開発時検証のためだけに使用||

### WorkStealability

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|ヘルプ実行ロジック内で、タスク窃取のために取得されたとき|NotAllowed (CAS)|そのままスキップ||
|ヘルプ実行ロジック内でのタスク窃取が完了したとき|Allowed|||
|ワークスティールロジック内で、タスク窃取のために取得されたとき|NotAllowed (CAS)|そのままスキップ||
|ワークスティールロジック内で、現在の Worker より新タスク投入に適した Worker が見つかったとき|Allowed|||
|ワークスティールが行われ、タスク窃取に成功したとき|Allowed|||
|Worker と現在保持している Work の関係を凍結する必要があるとき（強制停止またはキャンセル時）|NotAllowed (CAS)|状態が変化するまでスピンする。強制停止とキャンセルはいずれもノンブロッキング操作であり、凍結は必ず即時に完了するため、スピンは必ず短時間で終わる||
|Worker と現在保持している Work の関係を解凍する必要があるとき|Allowed|||
|Worker 数が上限を超え、破棄対象として試行されたとき|Disabled (CAS)|そのままスキップ|CanDeleteRedundantWorker=NotAllowed&&CanGetWork=Disabled|

### WorkHeldState

|トリガーイベント|状態変化|CAS 失敗時|前提条件|
|----|----|----|----|
|Worker と現在保持している Work の関係を凍結する必要があるとき（強制停止またはキャンセル時）|Held (CAS)|状態が変化するまでスピンする。強制停止とキャンセルはいずれもノンブロッキング操作であり、凍結は必ず即時に完了するため、スピンは必ず短時間で終わる|WorkStealability=NotAllowed|
|Worker と現在保持している Work の関係を解凍する必要があるとき|NotHeld|||