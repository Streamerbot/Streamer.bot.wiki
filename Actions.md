Actions can be considered as containers for what to do, Sub-actions are the details of what that action does in order.

Here you will setup all your primary actions (such as shout outs, subscriptions, cheers, animations, etc, etc...)

This window is split into 3 parts, the list on the left are all of your `Actions` and which `Queue` they belong to, and on the right are all of the `sub-actions` for the `action` that is selected. Below this is the `Information` panel that summarises the selected `sub-action`

![Actions](https://user-images.githubusercontent.com/83528540/130124597-313ee89a-26d1-4c9f-b9da-0311ff9a9ba1.png)

To begin, Right-Click in the Actions pane and click `Add`. This will open the Add Action Dialogue

![Add-Action](https://user-images.githubusercontent.com/83528540/130126703-eb7b1026-7795-4325-b934-91c8e5933866.png)

> Name

The friendly name the action will be referred to in other areas of the bot

> Group

You can optionally type or select a group name, this is used to organise similar actions into collapsible families to keep the interface clean if you have a large number of actions


> ### Queues
You will want to setup queues that your actions run through to keep them either separated, or to block each other (for instance, when some actions might interact with common elements in OBS).

***

Actions can also be `Exported` and `Imported` to facilitate easy transport between different Streamerbot installations

This is covered in more detail [here](Actions---Importing-and-Exporting) 

***
# Sub Action List
This list will show you the current sub-actions and groups that are configured for the selected action.

Here you can:
* `Add`, `Edit`, `Duplicate`, `Delete` a sub-action
* Add a `Delay` in milliseconds (1000ms = 1 second)
* `Move` or `Remove` from a group
* `Add`, `Delete`, `Rename` a group
* Set a group to `Random` - This will only execute a single, random sub-action from within the group.
* Change the order of sub-actions
* Delete all sub-actions

> ### Information
Shows you a small description of the sub-action you have selected