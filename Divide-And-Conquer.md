## D&C の最小構成

ほとんどの D&C ワークロードでは、以下を使用します:
- Deque キューイング（再帰フロンティアに近い作業が先に実行される）
- 単一アイテムのスティール（キャッシュスラッシングを減らし、タスクのピンポンを抑制）

例:
```csharp
PowerPoolOption options = new PowerPoolOption
{
    QueueType = QueueType.Deque,
    StealOneWorkOnly = true,
};
```

- QueueType = Deque は深さ優先の実行を優先し、D&C の再帰木において一般的に有利です。
- StealOneWorkOnly = true は再帰的分割に合致する、狭く予測可能なスティーリングを促します。

## 作業ごとのスケジューリング: WorkPlacementPolicy

各作業項目がどこに入るかを制御します。これは各 WorkOption に設定します（分岐ごとに異なるポリシーを使えます）。

利用可能なポリシー:
- PreferLocalWorker
  - 現在のスレッドがプールワーカーであれば、そのワーカーのローカルキューに作業を配置します。
  - ワーカー内から再帰的にエンキューし、局所性を保ちたい場合に使用します。
- PreferIdleThenLocal
  - アイドルなワーカーへの割り当てを試みます。いなければローカル（可能なら）にフォールバックします。
  - アイドルスレッドが存在する場合の作業分散の妥協案として有効です。
- PreferIdleThenLeastLoaded（デフォルト）
  - まずアイドルを試し、それがなければ（長時間実行中のワーカーを避けつつ）最もキューが少ないワーカーを選びます。
  - ローカル親和性を超えたグローバルな負荷分散を望む場合に使用します。

例:
```csharp
var opt = new WorkOption<long>
{
    ShouldStoreResult = true,
    WorkPlacementPolicy = WorkPlacementPolicy.PreferLocalWorker
};

WorkID id = pool.QueueWorkItem<long>(() => /* compute */, opt);
```

- プールワーカー内部で動く再帰メソッドでは、PreferLocalWorker が一般に最良の性能と局所性をもたらします。

## スティールの粒度: StealOneWorkOnly

- true の場合、盗む側（thief）は一度に 1 つの作業項目のみをスティールします。
- D&C の木構造では、ワーカー間での過度なタスク移動を減らすため推奨されます。

プールへの設定:
```csharp
var options = new PowerPoolOption
{
    StealOneWorkOnly = true
};
```

## 待機中の支援: helpWhileWaiting

呼び出し元が待機でブロックされているとき、利用可能な作業を実行してプールの進行を「支援」できます。これによりアイドル時間を減らし、オーバーヘッドを最小化します。

利用箇所:
- PowerPool.Wait(helpWhileWaiting: true)
- Work.Wait(helpWhileWaiting: true)
- Fetch<TResult>(id, removeAfterFetch: ..., helpWhileWaiting: true)
- Fetch<TResult>(IEnumerable<WorkID>, ...)
- Group.Wait(helpWhileWaiting: true)
- Group.Fetch(..., helpWhileWaiting: true)

例:
```csharp
// 待機中に支援しつつプール全体の完了を待つ:
pool.Wait(helpWhileWaiting: true);

// 待機中に支援しつつ結果を取得:
var res = pool.Fetch<long>(someId, removeAfterFetch: false, helpWhileWaiting: true);
long value = res.Result;
```

- 現在のスレッドは、待機している間に（ワークスティーリング経由で）作業の実行を試みます。
- 特にトップダウンの D&C で、呼び出し元が部分問題を投入してから待機するケースで有用です。

## 相性の良い再帰パターン

以下は、問題を分割して結果を合成する一般的なパターンです。テンプレートであり、完全なプログラムではありません。

### 片方を非同期でエンキュー、もう片方をインライン計算、そして help 付き Fetch
```csharp
long Solve(int l, int r)
{
    if (r - l + 1 <= cutoff) return ComputeDirect(l, r);

    int m = (l + r) >> 1;

    var opt = new WorkOption<long>
    {
        ShouldStoreResult = true,
        WorkPlacementPolicy = WorkPlacementPolicy.PreferLocalWorker
    };

    // 片側をエンキュー
    WorkID rightId = pool.QueueWorkItem(() => Solve(m + 1, r), opt);

    // もう片側をインラインで計算
    long left = Solve(l, m);

    // 結果を取得（待機中は支援）
    long right = pool.Fetch<long>(rightId, removeAfterFetch: false, helpWhileWaiting: true).Result;

    return left + right;
}
```

### すべてプール内で実行: トップレベルの作業が再帰をエンキューし、メインスレッドは help 付きで待機
```csharp
WorkID rootId = pool.QueueWorkItem<long>(() => Solve(0, n - 1), new WorkOption<long>
{
    ShouldStoreResult = true,
    WorkPlacementPolicy = WorkPlacementPolicy.PreferIdleThenLocal
});

// すべての作業完了を支援しながら待機
pool.Wait(helpWhileWaiting: true);

// 最終結果を取得（ここでも helpWhileWaiting: true を渡せる）
long total = pool.Fetch<long>(rootId, removeAfterFetch: false, helpWhileWaiting: true).Result;
```

### ワーカー内での待機
- ワーカー内部でブロックする場合、stall を減らしたいなら helpWhileWaiting: true を付けて Fetch できます。
- WorkPlacementPolicy.PreferLocalWorker と組み合わせて、生成した部分問題を近傍に保ちます。

## グループと結果の保存

D&C では次のことを頻繁に行います:
- 部分結果の保存: 後で ID で Fetch できるよう、WorkOption で ShouldStoreResult = true を設定します。
- 必要に応じて Group を使って部分木を管理します。

例:
```csharp
string groupName = "AAA";
var opt = new WorkOption<long>
{
    Group = groupName,
    ShouldStoreResult = true,
    WorkPlacementPolicy = WorkPlacementPolicy.PreferLocalWorker
};

WorkID id = pool.QueueWorkItem<long>(() => /* subproblem */, opt);

// 後で
var grp = pool.GetGroup(groupName);
grp.Wait(helpWhileWaiting: true);
var results = grp.Fetch<long>(removeAfterFetch: false, helpWhileWaiting: true);
```

- 後で部分結果を取得する必要がないなら、エンキューせずインラインで計算できます。
- 結果の合成については、最終的な結合ステップを作業としてエンキュー（ShouldStoreResult = true）するか、フローに応じてインラインで計算します。

## 実践レシピ

- 再帰が多いタスクには QueueType.Deque + PreferLocalWorker を使用。
- 分割でエンキューするのは片側のみ、もう片側はインライン計算にして、エンキュー量を抑える。
- D&C フローでブロックする待機や取得では常に helpWhileWaiting: true を設定。
- StealOneWorkOnly = true を使い、ワーカー間で過剰にタスクが移動するのを回避。
- 過度な微小タスク化を避けるため、妥当なカットオフを設定。
- 呼び出し元がプール外なら、トップレベルタスク投入後に pool.Wait(helpWhileWaiting: true) を推奨。
- ワーカー内で待つ場合、Fetch(..., helpWhileWaiting: true) と PreferLocalWorker を使って局所性を維持。

## Do と Don't

Do:
- 後で ID で取得する部分問題には ShouldStoreResult = true を設定する。
- D&C パイプラインでブロックするときは helpWhileWaiting: true を使う。
- 呼び出し元の位置（ワーカー内か外か）に応じて WorkPlacementPolicy を意図的に選ぶ。

Don't:
- 毎レベルで両方の分岐を無差別にエンキューしない。片側インライン + 片側キューを優先。
- 深い再帰の D&C に QueueType = FIFO を特別な理由なく設定しない。通常は Deque が良い。
- helpWhileWaiting: true を渡し忘れない。渡し忘れると協調的進行の利点を逃します。