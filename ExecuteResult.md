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
WorkStatus Status;
```
[読み取り専用] **結果が見つかったかどうか.**
```csharp
bool IsFound;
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
[読み取り専用]  
**ワーカー上で作業コードが実行される実時間 (ウォールクロック時間) の合計を測定します,**  
**外部I/Oの待機時間やスレッド外で中断されている時間は除外されます.**  
```csharp
public long Duration;
```
[読み取り専用] **リトライ情報.**
```csharp
public RetryInfo RetryInfo;
```
## 列挙
```csharp
enum WorkStatus { Succeeded, Failed, Canceled, Stopped, ForceStopped };
```