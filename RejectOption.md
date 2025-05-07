## Properties
**スレッドキューの制限。**  
**キューがいっぱいの場合は、拒否ポリシーが使用されます。**
```csharp
int ThreadQueueLimit;
```
**拒否タイプ。**
```csharp
RejectType RejectType;
```
## Enums
```csharp
enum RejectType { AbortPolicy, CallerRunsPolicy, DiscardPolicy, DiscardOldestPolicy };
```