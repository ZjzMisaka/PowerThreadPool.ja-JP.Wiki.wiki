### グループ関係

グループ関係は、グループ間に親子関係を構築することを可能にします。親グループに対して操作を行うと、その操作は子グループにも適用されます。

### グループ関係の設定

グループ関係を設定するには、`SetGroupRelation` 関数を使用します。この関数は、2つのグループ間で親子関係を構築します。

```csharp
// GroupB を GroupA の子グループに設定
powerPool.SetGroupRelation("GroupA", "GroupB");
```

### グループ関係の削除

グループ関係を削除するには、`RemoveGroupRelation` 関数を使用します。この関数を使用すると、特定の子グループを親グループから削除したり、親グループのすべての子グループを削除したりできます。

```csharp
// GroupA のすべての子グループを削除
powerPool.RemoveGroupRelation("GroupA"); 
// GroupA から GroupB を子グループとして削除
powerPool.RemoveGroupRelation("GroupA", "GroupB"); 
```

### グループ関係のリセット

すべてのグループ関係をリセットするには、`ResetGroupRelation` 関数を使用します。この関数は、グループ間の既存のすべての親子関係を削除します。

```csharp
// すべてのグループ関係をクリアし、構造を初期状態にリセット
powerPool.ResetGroupRelation();
```