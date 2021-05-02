Requests can be made to the server, in JSON format, the basic format for a request is as follows:
```json
{
  "request": "<request>",
  "id": "<id>"
}
```
## Get Actions (0.41)
This request will get you a list of all the actions you currently have.

Response:
```json
{
  "id": "<message id>",
  "count": 00,
  "actions": [
    {
      "id": "<action guid>",
      "name": "<action name>"
    },
  ],
  "status": "ok"
}
```
## DoAction (0.41)
This request will trigger an action that you provide
```json
{
  "request": "<request>",
  "action": {
    "id": "<guid>",
    "name": "<name>"
  },
  "args": {
    "key": "value",
  },
  "id": "<id>"
}
```
If the action is not found, an error will be returned, if the action was dispatched it will return success.
```json
{
  "id": "<id>",
  "status": "ok"
}
```