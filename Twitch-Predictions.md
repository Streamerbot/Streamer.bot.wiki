## Prediction Variables

Variable | Description
---------|------------
`%prediction.Id%` | Twitch's ID of the prediction
`%prediction.CreatedAt%` | When it was created
`%prediction.Title%` | It's title
`%prediction.PredictionWindow%` | the duration of the prediction, in seconds

### Outcomes available

Variable | Description
---------|------------
`%prediction.outcome#.id%` | Twitch's ID for the prediction
`%prediction.outcome#.title%` | Title for the prediction
`%prediction.outcome#.users%` | How many users picked this outcome
`%prediction.outcome#.points%` | Total number of rewards used
`%prediction.outcome#.color%` | The rgb hex color

Replace the # in outcome# with 0 or 1, to get the outcome entry

The above are available for all prediction events

The two additional variable are availabe for `Completed`, `Pending` and `Locked` events

Variable | Description
---------|------------
`%prediction.LockedAt%` | When it was locked
`%prediction.EndedAt%` | When it ended

Because how some of this is handled, it is recommended that Execute C# code is used for these as some logic maybe required

**Note** if there are variables missing that you think maybe of benefit, let me know and I can likely add them in