New with v0.50, CPH can now control your instances of Streamlabs OBS!

Configuration page for one or more connection(s) to SLOBS instance(s)

Adding at least one connection will allow you to control your OBS either through the various [sub-actions](https://github.com/nate1280/ChannelPointsHandler/wiki/Sub-Actions#main) that have been included, or via the [Execute C# Code](https://github.com/nate1280/ChannelPointsHandler/wiki/Execute-Code) sub-action

***

`Right-Click` -> `Add` to define a new connection
Give it a name and set the IP address and Port number of your SLOBS installation

The Default values of `127.0.0.1` and `59650` will look for the out-of-box configuration for SLOBS installed on the same computer as CPH is running

`Token` is required and can be obtained through the settings page for SLOBS

![SLOBS settings](https://user-images.githubusercontent.com/83528540/122339880-810b0280-cf39-11eb-9453-f6e4e6473f1e.png)
> Token

In SLOBS settings go to **Remote Control**

Click to reveal the QR code and then click **Show Details**

You can now copy the `API Token` into the Streamer.Bot connection window

***

Connections can be configured to `Auto Connect on Startup`, and to `Reconnect on Disconnect` with a retry interval you specify in seconds

***

Once configured, connected SLOBS sessions will report their status on this screen

![SLOBS connection](https://user-images.githubusercontent.com/83528540/122341198-1fe42e80-cf3b-11eb-9c5e-42217878766d.png)

> Current Scene

Shows the name of the currently broadcasting scene on that connection

> Stream Status

Shows the status of current streaming and recording activity

> Sources

Lists all sources present on the currently selected scene
