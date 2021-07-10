Connect to `CPH` with a websocket client, whether its from `JS`, or some other language, and react to events that happen within `CPH` in real time, and/or even from custom events you can emit from within the [Execute C# Code](https://github.com/nate1280/ChannelPointsHandler/wiki/Execute-Code)

![Websocket Server settings](https://user-images.githubusercontent.com/86408418/123519236-e8475600-d6a1-11eb-8b9c-ef7390e48968.png)

***
By going to the `Websockets` tab, and then the `Server` tab, you can change what `IP`, `Port` and the `endpoint` the server will listen on, as well as toggle it to auto start on application launch.

As of [Version 0.52](Version-0.52) the client connecting needs to [subscribe](WebSocket-Server-Events) to the events it wishes to receive.

**Note** This is a work in progress document, and will be updated over time

## Requests
See the [Websocket Server - Requests](https://github.com/nate1280/ChannelPointsHandler/wiki/Websocket-Server---Requests) for more details

* Subscribe
* UnSubscribe
* GetEvents
* [GetActions](https://github.com/nate1280/ChannelPointsHandler/wiki/Websocket-Server---Requests#getactions)
* [DoAction](https://github.com/nate1280/ChannelPointsHandler/wiki/Websocket-Server---Requests#doaction)
* GetCredits
* TestCredits
* ClearCredits
* GetActiveViewers (0.56)


## Events Emitted
See the [Websocket Server - Events](https://github.com/nate1280/ChannelPointsHandler/wiki/Websocket-Server---Events) for more details

* TwitchFollow
* TwitchCheer
* TwitchSub
* TwitchReSub
* TwitchGiftSub
* TwitchGiftBomb
* TwitchRaid
* TwitchHypeTrainStart
* TwitchHypeTrainUpdate
* TwitchHypeTrainLevelUp
* TwitchHypeTrainEnd
* TwitchRewardRedemption
* TwitchRewardCreated
* TwitchRewardUpdated
* TwitchRewardDeleted
* TwitchCommunityGoalContribution
* TwitchCommunityGoalEnded
* TwitchStreamUpdate
* TwitchWhisper
* TwitchFirstWord
* TwitchSubCounterRollover
* TwitchBroadcastUpdate
* TwitchStreamUpdateGameOnConnect
* CommandMessage
* CommandWhisper
* SpeechToTextDictation
* SpeechToTextCommand
* FileWatcherChanged
* FileWatcherCreated
* FileWatcherDeleted
* QuoteAdded
* QuoteShow
* TimedAction
* PyramidSuccess
* Custom
* RawAction
* RawSubAction
