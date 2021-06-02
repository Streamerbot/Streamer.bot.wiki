
Below are all the methods that can be accessed via the `CPH` object that is is available in your inline scripts

```csharp
int Between(int min, int max);
double NextDouble(); // get a random value between 0f and 1f
void Wait(int milliseconds);
string UrlEncode(string text);
string EscapeString(string text);
```

```csharp
void SetArgument(string variableName, object value); // set an argument to be used in subsequent sub-actions
EventSource GetSource();
EventType GetEventType();
```

```csharp
void SendMessage(string message, bool bot = true);
void SendAction(string action, bool bot = true);
void SendWhisper(string userName, string message);
void TimeoutUser(string userName, int duration);
```

```csharp
bool RunAction(string actionName);
```

```csharp
void LogInfo(string logLine);
void LogWarn(string logLine);
void LogDebug(string logLine);
```

```csharp
void DisableTimer(string timerName);
void EnableTimer(string timerName);
```

```csharp
void DisableReward(string rewardId);
void EnableReward(string rewardId);
void PauseReward(string rewardId);
void UnPauseReward(string rewardId);
void UpdateRewardCost(string rewardId, int cost, bool additive = false);
void UpdateRewardCooldown(string rewardId, int cooldown, bool additive = false);
```

```csharp
string TwitchRedemptionFulfill(string rewardId, string redemptionId);
string TwitchRedemptionCancel(string rewardId, string redemptionId);
```

```csharp
void PlaySound(string fileName, bool immediately = false);
void PlaySoundFromFolder(string path, bool recursive = false, bool immediately = false);
```

```csharp
int BroadcastUdp(int port, object data);
```

```csharp
bool ObsIsConnected(int connection = 0);
bool ObsConnect(int connection = 0);
void ObsDisconnect(int connection = 0);
bool ObsIsStreaming(int connection = 0);
void ObsStopStreaming(int connection = 0);
bool ObsIsRecording(int connection = 0);
void ObsStartRecording(int connection = 0);
void ObsStopRecording(int connection = 0);
void ObsPauseRecording(int connection = 0);
void ObsResumeRecording(int connection = 0);
void ObsSetScene(string sceneName, int connection = 0);
string ObsGetCurrentScene(int connection = 0);
bool ObsIsSourceVisible(string scene, string source, int connection = 0);
void ObsSetSourceVisibility(string scene, string source, bool visible, int connection = 0);
void ObsShowSource(string scene, string source, int connection = 0);
void ObsHideSource(string scene, string source, int connection = 0);
void ObsHideGroupsSources(string scene, string groupName, int connection = 0);
string ObsSetRandomGroupSourceVisible(string scene, string groupName, int connection = 0);
List<string> ObsGetGroupSources(string scene, string groupName, int connection = 0);
void ObsSetBrowserSource(string scene, string source, string url, int connection = 0);
void ObsSetGdiText(string scene, string source, string text, int connection = 0);
bool ObsIsFilterEnabled(string scene, string filterName, int connection = 0);
bool ObsIsFilterEnabled(string scene, string source, string filterName, int connection = 0);
void ObsSetFilterState(string scene, string filterName, int state, int connection = 0);
void ObsSetFilterState(string scene, string source, string filterName, int state, int connection = 0);
void ObsShowFilter(string scene, string filterName, int connection = 0);
void ObsShowFilter(string scene, string source, string filterName, int connection = 0);
void ObsHideFilter(string scene, string filterName, int connection = 0);
void ObsHideFilter(string scene, string source, string filterName, int connection = 0);
void ObsToggleFilter(string scene, string filterName, int connection = 0);
void ObsToggleFilter(string scene, string source, string filterName, int connection = 0);
void ObsSetRandomFilterState(string scene, int state, int connection = 0);
void ObsSetRandomFilterState(string scene, string source, int state, int connection = 0);
void ObsSetSourceMuteState(string scene, string source, int state, int connection = 0);
void ObsSourceMute(string scene, string source, string filterName, int connection = 0);
void ObsSourceUnMute(string scene, string source, string filterName, int connection = 0);
void ObsSourceMuteToggle(string scene, string source, string filterName, int connection = 0);
bool ObsSendRaw(string requestType, JObject data, int connection = 0);
```

```csharp
T GetGlobalVar<T>(string varName, bool persisted = true);
void SetGlobalVar(string varName, object value, bool persisted = true);
void UnsetGlobalVar(string varName, bool persisted = true);
T GetUserVar<T>(string userName, string varName, bool persisted = true);
void SetUserVar(string userName, string varName, object value, bool persisted = true);
void UnsetUserVar(string userName, string varName, bool persisted = true);
void UnsetUser(string userName, bool persisted = true);
```

```csharp
void WebsocketConnect(int connection = 0);
void WebsocketDisconnect(int connection = 0);
bool WebsocketIsConnected(int connection = 0);
void WebsocketSend(string data, int connection = 0);
void WebsocketSend(byte[] data, int connection = 0);
void WebsocketBroadcastString(string data); // send a custom event over the websocket server
void WebsocketBroadcastJson(string data); // send a custom event over the websocket server
```

```csharp
void AddToCredits(string section, string value, bool json = true)
```