Cheatsheat of all variables available to [Actions](Actions) and [Sub-Actions](Sub-Actions) and a description of their function. This list is not exhaustive and some variables may work with sub-actions / events even though they do not specifically state compatibility

To use a variable bookend the variable name with a % symbol on either end

***

Variable | Description
---------|------------
`targetUserProfileImageUrl` | link to the 300x300 px PNG version of a user's twitch profile image
`user` | User's Display Name
`userName` | User's Twitch Login Name
`userId` | User's Twitch ID
`rawInput` | User's message tied to the command or event
`rawInputEscaped` | same as `rawInput` but with escaped characters for URL encoding
*`randomLine#` | [Used in conjunction with `Read Random Line from File` Sub-Action] Reads a line from a given source file, the first will have no number, then 1, 2, 3 and so on for each concurrent use within the same action. i.e. `%randomLine%`, `%randomLine1%`, `%randomLine2%`

***
# Sub-Actions

## Add Target Info

Variable | Description
---------|------------
`targetUser` | Display name of the target user
`targetUserName` | User name of the target user
`targetUserId` | User Id of the target user
`targetDescription` | The user's channel description
`targetDescriptionEscaped` | The user's channel description but URL encoded
`targetUserProfileImageUrl` | The url to the user's profile image
`targetUserProfileImageUrlEscaped` | The url to the user's profile image URL encoded
`targetUserType` | The type of user, affiliate, partner or empty for regular user
`targetIsAffiliate` | A boolean value indicating if the user is an affiliate
`targetIsPartner` | A boolean value indicating if the user is a partner
`game` | The user's current game category
`gameId` | The numeric id of the game category

## Add Follow Age

Variable | Description
---------|------------
`followDate`| The date the user followed
`followAgeLong` | How long the user has been following in a long format, 1 year, 10 months, 5 days, etc
`followAgeShort` | How long the user has been following in a short format, 1y, 10m, 5d, 22h, 3m, 25s
`followAgeDays` | The total number of days the user has been following
`followAgeMinutes` | The total number of minutes the user has been following
`followAgeSeconds` | The total number of seconds the user has been following
`followUser` | The users display name
`followUserName` | The user's login name
`followUserId` | The user's twitch id

## Random Number

If you pick a random number between 2 values, you will get the following variables

Variable | Description
---------|------------
`randomNumber` | Random number

If you pick next float, you will get the following

Variable | Description
---------|------------
`randomFloat` | A floating point number between 0 and 1
`randomPercent` | The floating point number represented as a percentage

***

## Chat Message & Cheers

Variable | Description
---------|------------
`msgId` | Twitch's message ID
`role` | What role the user has eg. `Broadcaster` `Mod` `VIP` - Viewer = 1, VIP = 2, Moderator = 3, Broadcaster = 4
`isSubscribed` | Is user subscribed
`color` | User's color (if they have chosen one or a random one if not)
`colorR` | Red value of the `color` variable
`colorG` | Red value of the `color` variable
`colorB` | Red value of the `color` variable
`message` | Message that was sent to chat
`emoteCount` | How many Twitch! emotes were found
`emotes` | Comma Separated list of Twitch! emotes found
`messageNoEmotes` | The chat message with emotes stripped
`isHighlight` | If the message is a highlight
`bits` | Number of bits the message has
`isAction` | If the message was a `/me` action
* `cheerEmotes` | [Cheer Only] List of cheermotes found in the message

***

## Channel Reward Redemption

Variable | Description
---------|------------
`redemptionId` | Twitch's internal ID for the redemption (used to refund reward)
`rewardId` | Twitch's internal ID of the reward
`rewardName` | Name of the reward
`counter` | How many times the reward has been redeemed
`userCounter` | How many times the user has redeemed the reward
`rawInput` | The text a user entered if input was required
`rawInputEscaped` | The text a user entered but escaped

***

## Subscriptions

Variable | Description
---------|------------
`tier` | Subscription tier
`monthStreak` | Current subscription streak in months
`cumulative` | Total number of months a user has been subscribed for

### Gift Subscriptions

Variable | Description
---------|------------
`recipientUser` | Recipient user's display name
`recipientUserName` | Recipient user's Twitch! login name
`recipientId` | Recipient user's Twitch! ID
`totalSubsGifted` | Total number of subscriptions this user has gifted
`monthsGifted` | Number of prepaid months gifted, usually 1 but could be 3, 6 or 12

### Gift Bombs

Variable | Description
---------|------------
`gifts` | Number of subscriptions in this gift bomb
`totalGifts` | Total number of subscriptions this user has gifted

## Raids

Variable | Description
---------|------------
`viewers` | Number of viewers in the raid
`raiders` | Display names of all users in the raid (need to double check this one)

### Sending a Raid

Variable | Description
---------|------------
`raidUser` | Target user's display name
`raidUserName` | Target user's Twitch! login name
`raidUserId` | Target user's Twitch! ID
`raidUserProfileImageURL` | Target user's Twitch! profile image (300x300 png)
`raidUserProfileImageEscaped` | Target user's Twitch! profile image (300x300 png) with escaped characters

## Hype Trains

Variable | Description
---------|------------
`level` | Current level
`percent` | percent complete of the level
*`contributors` | [Not available on Hype Train Start] Number of contributors in the hype train

### Level Up

Variable | Description
---------|------------
`prevLevel` | Previous level of the hype train

## Community Goal

Variable | Description
---------|------------
`title` | Name of community goal
`goalAmount` 
`goalAmountFormatted`
`contributed`
`contributedFormatted`
`percentComplete` |
`userContributed` | How many users have contributed
`userContibFormatted` |
`userTotalContributed` |
`userTotalContibFormatted` |

## Stream Update

Variable | Description
---------|------------
`status` | Stream's current status
`gameId` | Stream's current game category ID
`gameName` | Stream's current game name
`oldStatus` | Previous stream status
`oldGameId` | Previous game category ID
`oldGameName` | Previous game name

## Stream Elements

Variable | Description
---------|------------
`tipUsername` | Username of the user as provided by StreamElements
`tipAvatar` | Avatar of the user
`tipAmount` | The amount of the tip
`tipCurrency` | 3 letter currency code
`tipMessage` | Any tip message the user included

## StreamLabs

### Donations

Variable | Description
---------|------------
`donationFrom` | Who the donation was from, as the user filled out
`donationAmount` | the amount of the donation
`donationCurrency` | 3 letter currency code
`donationFormattedAmount` | The donation amount with the currency symbol
`donationMessage` | Any donation message the user may have included

### Merchandise

Variable | Description
---------|------------
`merchandiseFrom` | Who purchased a product
`merchandiseMessage` | Any message the user attached to the purchase
`merchandiseProduct` | The product that was purchased
`merchandiseImageUrl` | URL to the image of the product
`merchandiseImageEscaped` | URL to the image of the product with escaped characters

## Polls

[Polls](twitch-polls)

## Predictions

[Predictions](twitch-predictions)

*More to be added soon