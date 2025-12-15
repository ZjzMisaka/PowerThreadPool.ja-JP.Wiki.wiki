## 先入先出 | 後入先出 | 両端キュー

`QueueType` を設定することで、スレッドプールが先入先出 (FIFO) もしくは後入先出 (LIFO) もしくは 両端キュー (Deque) のいずれの方式で動作するかを決定できます。これにより、さまざまなビジネス要件に対応できます。  
デフォルト値は FIFO です。  

```csharp
powerPool.PowerPoolOption = new PowerPoolOption()
{
    QueueType = QueueType.LIFO,
};
```

## カスタマイズ

`PowerPoolOption.CustomQueueFactory` を設定した場合、`QueueType` が設定されているかどうかに関わらず、`PowerThreadPool` はカスタムキュータイプのインスタンスを使用して作業項目を管理します。  
カスタムキュータイプは、`IStealablePriorityCollection<WorkItemBase>` インターフェースを継承する必要があります。このインターフェースには、以下の3つの関数が含まれています。

### 関数

**指定された優先度を持つ項目をコレクションに設定します。**  
```csharp
void Set(T item, int priority);
```

**コレクションから優先度の最も高い項目を取得して削除します。**  
**この関数は通常、所有スレッドによって呼び出され、次の作業を取得します。**  
```csharp
T Get();
```

**コレクションから優先度の最も高い項目を盗み、削除します。**  
**この関数は通常、他のスレッドによって呼び出され、所有スレッドから作業を盗むために使用されます。**  
```csharp
T Steal();
```

**コレクションから最も優先度の低いアイテムを破棄する。**
```csharp
T Discard();
```

## EnforceDequeOwnership
`QueueType.Deque` または、各端に所有者スレッドがいるという規約に従う同様のカスタムキューを使用する場合は、`PowerPoolOption.EnforceDequeOwnership` を `true` に設定してください。  
このプロパティは、PTPがデックの所有権規約（所有者のみがボトムで操作し、他はトップから盗む）を強制するかどうかを示します。  
カスタムキューの挙動は予測不能であるため、PTP は「`EnforceDequeOwnership` が正しく設定されているか」を自動判定しません。ユーザーがこのオプションを有効にするかどうかを自身で判断する必要があります **（`QueueType.Deque` を選択した場合でも、PTP が自動判定したり代わりに設定したりすることはありません）。**  