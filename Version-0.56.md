Jump to [New Features](#new-features)

* Fix for IsSourceVisible not returning a value (woops)
* Twitch emote urls have been updated to new cdn, so animated emotes will show if used
* Fix not being able to delete a file in file watcher
* Handle a potential error in audio playback (from malformed audio, or wrong audio types)
* OBS Set Source Visibility has been changed to a state, and will auto update settings
* SLOBS Set Source Visibility has been changed to a state, and will auto update settings
* Twitch Message sub-actions will now show part of the message to be sent in the sub action list
* Add new capability to get your clips, this functionality is reserved for Execute C# at the moment, and a basic example will be provided
* Fixed a crash when editing some reward sub-actions when there are no rewards
* Fix LogicIf when action is deleted, trying to edit will cause it to crash
* Add new option to LogicIf, DoAction and C# Run Action, you can now run the action immediately (inline), or queue it so it runs in its set queue
* Misc fixes/updates

***
# New Features

## LogicIf, DoAction, C# RunAction Update
Before, when using any of these sub-actions, running an action would just run it inline, as if it was just a sub-action.  With this update, a new option has been added to all of these `Run Immediately` which is selected by default.

What this will do, is it will let you re-queue the action, so it can run in the queue thats it's setup to use.  So say you have a logic if that runs in a non-blocking queue, but it will run an action that is normally in a blocking queue.  The default behaviour is, the action will run as-if its in a non-blocking queue because its parent action is.  If you were to uncheck this setting, it would then re-queue the action into its blocking queue, and run from there.

Some side effects from this usage.  For those that use the default, nothing will change.  If you start letting actions be requeued this can cause an out of order running of actions because once its re-queued its essentially completely detached from the action that ran it.  This also means, if there are any actions that follow, they will happen without waiting, also, any changes that the action does to the arguments, won't persist through.

## Twitch Clips
You can now retrieve a list of your Twitch clips, and do with them as you wish.  Make a !randomclip command, that'll get your clips and output to chat a random clip, or by way of some HTML magic, have it play in OBS.

A note on the these methods, since they get all clips, I would recommend having some sort of caching mechanism built into your C# code so the apis are not constantly hit if multiple looks are made.  The chances of new clips being added are relatively low, so going this route is preferred.  The examples provided don't do caching, but I'll gladly help with that if desired.

There are 2 new methods available for the Execute C# Code sub-action
```csharp
List<ClipData> GetAllClips();
List<ClipData> GetClipsForGame(int gameId);
List<ClipData> GetClipsForUser(int userId);
List<ClipData> GetClipsForUser(string username);
```
Example Execute C# Code:
```csharp
using System;
using System.Linq;

public class CPHInline
{
	public bool Execute()
	{
		// get all clips from twitch, can also get by Game ID
		var allClips = CPH.GetAllClips();

		// if no clips, stop processing anymore actions
		if (allClips.Count == 0) return false;

		// pick a random clip
		var randomClip = allClips.OrderBy(c => Guid.NewGuid()).First();

		// send a message to chat with the random clip
		CPH.SendMessage($"Random Clip! {randomClip.Title}");
		CPH.SendMessage($"{randomClip.Url}");

		// set some data in the arguments, for any subaction to use
		CPH.SetArgument("randomClipTitle", randomClip.Title);
		CPH.SetArgument("randomClipUrl", randomClip.Url);
		CPH.SetArgument("randomClipDuration", randomClip.Duration);
		CPH.SetArgument("randomClipUser", randomClip.CreatorName);
		CPH.SetArgument("randomClipViewCount", randomClip.ViewCount);
		CPH.SetArgument("randomClipThumbnailUrl", randomClip.ThumbnailUrl);

		return true;
	}
}
```
Example code for taking a username from command input
```csharp
using System;
using System.Linq;

public class CPHInline
{
	public bool Execute()
	{
		var userName = args["rawInput"].ToString();

		// get all clips from twitch, can also get by Game ID
		var allClips = CPH.GetClipsForUser(userName);

		// if no clips, stop processing anymore actions
		if (allClips.Count == 0) return false;

		// pick a random clip
		var randomClip = allClips.OrderBy(c => Guid.NewGuid()).First();

		// send a message to chat with the random clip
		CPH.SendMessage($"Random Clip for {userName}! {randomClip.Title}");
		CPH.SendMessage($"{randomClip.Url}");

		// set some data in the arguments, for any subaction to use
		CPH.SetArgument("randomClipTitle", randomClip.Title);
		CPH.SetArgument("randomClipUrl", randomClip.Url);
		CPH.SetArgument("randomClipDuration", randomClip.Duration);
		CPH.SetArgument("randomClipUser", randomClip.CreatorName);
		CPH.SetArgument("randomClipViewCount", randomClip.ViewCount);
		CPH.SetArgument("randomClipThumbnailUrl", randomClip.ThumbnailUrl);

		return true;
	}
}
```
The ClipData class is below
```csharp
    public class ClipData
    {
        public string Id { get; set; }
        public string Url { get; set; }
        public string EmbedUrl { get; set; }
        public int BroadcasterId { get; set; }
        public string BroadcasterName { get; set; }
        public int CreatorId { get; set; }
        public string CreatorName { get; set; }
        public string VideoId { get; set; }
        public string GameId { get; set; }
        public string Language { get; set; }
        public string Title { get; set; }
        public int ViewCount { get; set; }
        public DateTime CreatedAt { get; set; }
        public string ThumbnailUrl { get; set; }
        public float Duration { get; set; }
    }
```