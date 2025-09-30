## プロパティ
[読み取り専用] **タスクID.**
```csharp
WorkID ID;
```
[読み取り専用] **タスクの戻り値.**
```csharp
TResult Result;
```
[読み取り専用] **タスクの状態.**
```csharp
Status Status;
```
[読み取り専用] **結果が見つからなかったかどうか.**
```csharp
bool IsNotFound;
```
[読み取り専用] **実行が失敗した場合、ここに例外が格納されます.**
```csharp
Exception Exception;
```
[読み取り専用] **キューに入った時間.**
```csharp
DateTime QueueDateTime;
```
[読み取り専用] **実行開始時間.**
```csharp
public DateTime StartDateTime;
```
[読み取り専用] **実行終了時間.**
```csharp
public DateTime EndDateTime;
```
[読み取り専用] **リトライ情報.**
```csharp
public RetryInfo RetryInfo;
```
## 列挙
```csharp
enum Status { Succeed, Failed, Canceled, Stopped, ForceStopped };
```