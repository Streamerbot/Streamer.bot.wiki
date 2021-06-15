# Version 0.50

# So, this is the version where ChannelPointsHandler is now known as ***********!

Jump to [New Features](#new-features)

* Resizable window
* Fixes to credits
* Add auto reconnect option for twitch
* Removed peak meter from speech to text tab
* Only show errors when using Execute C# code, ignores warnings now
* Execute C# code wasn't returning result
* Fix some potential crashes originating from speech to text if its not present
* Fix/update import/export to properly handle Execute C# Code/Method actions
* Fix editing reward, certain values were not cleared
* Add new HTTP Listener
* Overhaul of certain thread related specifics, tldr; speedier, improvements all around
* Rewrote Twitch API handling
* Fix OBS Set Browser Source, invalid URLs would crash, taking down the queue they were running from
* Make queues a bit more resilient to crashes
* General performance improvements
* Misc fixes

* Many more I probably forgot

***
# New Features
## Execute C# Code
There is a new method that can be used:
```csharp
bool ExecuteMethod(string executeCode, string methodName);
```
Can be used to execute a method from another C# code action

## Credits
Added a new test credits method, can be called from the Websocket server, or from the HTTP listener

## HTTP Listener
Added a new network service, HTTP listener.  This will allow you to make HTTP calls to get certain data, and also to run actions.

See [HTTP Listener](HTTP-Listener) for full details and usage of this new capability

## SLOBS Support!
A new addition to CPH, you can now control SLOBS the same way you can control OBS!  Feature set should be parity, along with a whole new slew of Execute C# code methods to use for it as well.

## Twitch Polls and Predictions!
Create and resolve twitch polls right from within the app; assign actions to the creation/updating/ending of a poll.  These events can also be broadcasted across the websocket server so you can create dynamic webpages to use within OBS/SLOBS
