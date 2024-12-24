## プロパティ
**ImmediateRetry（即時リトライ）または Requeue（再キューイング）。**
```csharp
RetryBehavior RetryBehavior;
```
**Unlimited（無制限リトライ）または Limited（制限付きリトライ）。**
```csharp
RetryPolicy RetryPolicy;
```
**最大リトライ回数。**  
**RetryPolicy が Limited の場合に有効となります。**
```csharp
int MaxRetryCount;
```

## 列挙型
```csharp
enum RetryBehavior { ImmediateRetry, Requeue };
```
```csharp
enum RetryPolicy { Limited, Unlimited };
```