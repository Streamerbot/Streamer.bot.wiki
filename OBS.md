Setup and configure one or more connection(s) to OBS Studio instance(s)

Adding at least one connection will allow you to control your OBS either through the various [sub-actions](https://github.com/nate1280/ChannelPointsHandler/wiki/Sub-Actions#main) that have been include, or via the [Execute C# Code](https://github.com/nate1280/ChannelPointsHandler/wiki/Execute-Code) sub-action

Connections can be configured to `Auto Connect on Startup`, and to `Reconnect on Disconnect` with a retry interval you specify in seconds

***
### Future Plans
* Emit OBS events, either raw for use with [Execute C# Code](https://github.com/nate1280/ChannelPointsHandler/wiki/Execute-Code), or broken down into the event type to assign different actions based on event