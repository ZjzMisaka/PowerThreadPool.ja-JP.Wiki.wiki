## プロパティ
**最大時間 (ミリ秒)**  
```csharp
int Duration;
```
**ShouldStop が true の場合、タイムアウトに達すると処理は停止されます。**  
デフォルトは true です。  
csharp
```csharp
bool ShouldStop;
```
**ForceStop が true の場合、タイムアウトに達したときに Thread.Interrupt() が呼び出されます。**  
デフォルトは false です。  
csharp
```csharp
bool ForceStop;
```