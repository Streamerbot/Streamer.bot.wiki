Streamer Bot has a built in quote system.

![Quote settings](https://user-images.githubusercontent.com/86408418/123520216-88ec4480-d6a7-11eb-820f-4a5e4d007327.png)

## Twitch commands 
The following twitch commands can be used to add, remove and to retrieve the quotes
```
!quote add <string>
!quote del #
!quote
```
Please note, the add and remove commands need the permission level as defined in the setting Perm to Add.

## Example messages to be used in actions for quote addition / removal
Quote addition message
```
%user%, quote has been added as #%quoteId%
```
Quote output message
```
#%quoteId%: %quote% [%quoteUser%, %quoteGame% at %quoteTime%]
```

## Additional use of the quote system
![Quote Action](https://user-images.githubusercontent.com/86408418/123520512-082e4800-d6a9-11eb-95f9-e5c016b42f21.png)

You can automate the retrieval of a specific or random quote using the Get Quote Action. Once retrieved, you can reference the quote using the variables shown above in the Quote output message.