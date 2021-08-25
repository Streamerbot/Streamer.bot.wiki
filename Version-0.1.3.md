# Streamer.bot v0.1.3

## Some fixes/changes

* Fix logic if sub-action for does exist, code path was unreachable
* Fix importing actions which contained obs actions, was not correctly defaulting to first configured obs instance
* Fix importing actions which contained ClearActionQueue and SetActionQueuePauseState
* Fix ClearActionQueue and SetActionQueuePauseState to handle if an invalid queue has been selected
* Fix Pyramids, a change to the way emotes were handled broke this feature