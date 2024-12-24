## プロパティ
[取得のみ] **現在の再試行回数.**
```csharp
int CurrentRetryCount;
```
[取得のみ] **最大再試行回数. RetryOption.MaxRetryCountと同じ.**
```csharp
int MaxRetryCount;
```
[取得のみ] **制限が存在するかどうか. RetryOption.RetryPolicyと同じ.**
```csharp
RetryPolicy RetryPolicy;
```
**trueに設定されている場合、たとえ再試行回数が上限に達していない場合や無限再試行の場合でも、以降の再試行は中止されます.**
```csharp
bool StopRetry;
```