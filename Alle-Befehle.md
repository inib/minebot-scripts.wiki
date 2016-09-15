# minebot commands
m1nebot @commandpath Parser. Executed on: 15/09/2016 @ 06:02:07 

* [./commands](#./commands)
  * [customCommands.js](#customCommands.js)
  * [highlightCommand.js](#highlightCommand.js)
  * [quickmodCommands.js](#quickmodCommands.js)
  * [streamCommand.js](#streamCommand.js)
  * [subhypeCommand.js](#subhypeCommand.js)
  * [topCommand.js](#topCommand.js)
* [./core](#./core)
  * [chatModerator.js](#chatModerator.js)
  * [commandCoolDown.js](#commandCoolDown.js)
  * [commandPause.js](#commandPause.js)
  * [commandRegister.js](#commandRegister.js)
  * [fileSystem.js](#fileSystem.js)
  * [gameMessages.js](#gameMessages.js)
  * [jsTimers.js](#jsTimers.js)
  * [keywordCoolDown.js](#keywordCoolDown.js)
  * [logging.js](#logging.js)
  * [misc.js](#misc.js)
  * [patternDetector.js](#patternDetector.js)
  * [permissions.js](#permissions.js)
  * [streamInfo.js](#streamInfo.js)
  * [timeSystem.js](#timeSystem.js)
  * [updates.js](#updates.js)
  * [whisper.js](#whisper.js)
* [./games](#./games)
  * [brawl.js](#brawl.js)
  * [opferschoki.js](#opferschoki.js)
* [./handlers](#./handlers)
  * [emotesHandler.js](#emotesHandler.js)
  * [gameWispHandler.js](#gameWispHandler.js)
  * [keywordHandler.js](#keywordHandler.js)
  * [panelHandler.js](#panelHandler.js)
  * [subscribeHandler.js](#subscribeHandler.js)
  * [youtubeHandler.js](#youtubeHandler.js)
* [./systems](#./systems)
  * [betSystem.js](#betSystem.js)
  * [cleanupSystem.js](#cleanupSystem.js)
  * [noticeSystem.js](#noticeSystem.js)
  * [pointSystem.js](#pointSystem.js)
  * [ranksSystem.js](#ranksSystem.js)

---
## ./commands
### customCommands.js
*./commands/customCommands.js*

`!addcom [command] [command text]`  
Add a custom command (see !listtags)  
*Needed rights:* **Moderator**  

`!editcom [command] [command text]`  
Replaces the given custom command  
*Needed rights:* **Moderator**  

`!delcom [command]`  
Delete a custom command  
*Needed rights:* **Moderator**  

`!aliascom [alias] [existing command] [parameters]`  
Create an alias to any command, optionally with parameters  
*Needed rights:* **Moderator**  

`!delalias [alias]`  
Delete an alias  
*Needed rights:* **Moderator**  

`!permcom [command] [groupId]`  
Set the permissions for a command  
*Needed rights:* **Administrator**  

`!permcom [command] [subcommand] [groupId]`  
Set the permissions for a subcommand  
*Needed rights:* **Administrator**  

`!pricecom [command] [amount]`  
Set the amount of points a command should cost  
*Needed rights:* **Administrator**  

`!paycom [command] [amount]`  
Set the amount of points a command should pay a viewer  
*Needed rights:* **Moderator**  

`!listtags`  
Displays a list of tags that may be used in custom commands  
*Needed rights:* **Moderator**  

`!commands`  
Provides a list of all available custom commands.  
*Needed rights:* **Viewer**  

`!botcommands`  
Will show you all of the bots commands  
*Needed rights:* **Moderator**  

`!disablecom [command]`  
Disable a command from being used in chat  
*Needed rights:* **Moderator**  

`!enablecom [command]`  
Enable a command thats been disabled from being used in chat  
*Needed rights:* **Moderator**  

### highlightCommand.js
*./commands/highlightCommand.js*

`!highlight [description]`  
Marks a highlight using the given description and with the current date stamp  
*Needed rights:* **Moderator**  

`!showhighlights`  
Get a list of current highlights  
*Needed rights:* **Moderator**  

### quickmodCommands.js
*./commands/quickmodCommands.js*

`!cl [user]`  
Purges a users message  
*Needed rights:* **Moderator**  

`!to [user] [time]`  
Times a users out  
*Needed rights:* **Moderator**  

`!unban [user] [time]`  
Unbans a user  
*Needed rights:* **Moderator**  

### streamCommand.js
*./commands/streamCommand.js*

`!online`  
Tell if the stream is online or not  
*Needed rights:* **Viewer**  

`!viewers`  
Announce the current amount of viewers in the chat  
*Needed rights:* **Moderator**  

`!game`  
Announce Twitch game title and play time if online.  
*Needed rights:* **Viewer**  

`!game set [game title]`  
Set Twitch game title  
*Needed rights:* **Administrator**  

`!title`  
Announce Twitch stream title  
*Needed rights:* **Viewer**  

`!title set [stream title]`  
Set Twitch stream title  
*Needed rights:* **Administrator**  

`!playtime`  
Tell's you how long the streamer has been playing that game for, in the current stream  
*Needed rights:* **Viewer**  

`!vod`  
Displays stream uptime and current VOD or, if offline, the last VOD available.  
*Needed rights:* **Viewer**  

### subhypeCommand.js
*./commands/subhypeCommand.js*

`!subhype`  
Puts a subhype message in the chat  
*Needed rights:* **Viewer**  

### topCommand.js
*./commands/topCommand.js*

`!top`  
By default it will disaplay the top5 people with the most points. This can be changed.  

`!toptime`  
By default it will disaplay the top5 people with the most time. This can be changed.  

`!topamount`  
Set how many people who up in the !top points list.  
*Needed rights:* **Administrator**  

`!toptimeamount`  
Set how many people who up in the !toptime list.  
*Needed rights:* **Administrator**  


---
## ./core
### chatModerator.js
*./core/chatModerator.js*

`!moderation spamtracker [on / off]`  
Enable/Disable the spam tracker. This limits how many messages a user can sent in 30 seconds by default  
*Needed rights:* **Administrator**  

`!moderation spamtrackerlimit [amount of messages]`  
Sets how many messages a user can sent in 30 seconds by default  
*Needed rights:* **Administrator**  

`!moderation spamtrackertime [amount in seconds]`  
Sets how many messages a user can sent in 30 seconds by default  
*Needed rights:* **Administrator**  

`!moderation spamtrackermessage [message]`  
Sets the spam tracker warning message  
*Needed rights:* **Administrator**  

`!blacklist`  
Show usage of command to manipulate the blacklist of words in chat  
*Needed rights:* **Administrator**  

`!blacklist add [word]`  
Adds a word to the blacklist  
*Needed rights:* **Administrator**  

`!blacklist remove [id]`  
Removes a word from the blacklist based on ID.  
*Needed rights:* **Moderator**  

`!blacklist show [id]`  
Shows the blacklist word related to the ID.  
*Needed rights:* **Moderator**  

`!whitelist`  
Shows usage of command to manipulate the whitelist links  
*Needed rights:* **Moderator**  

`!whitelist add [link]`  
Adds a link to the whitelist  
*Needed rights:* **Moderator**  

`!whitelist remove [id]`  
Removes a link from the whitelist based on ID.  
*Needed rights:* **Moderator**  

`!whitelist show [id]`  
Shows a link in the whitelist based on ID.  
*Needed rights:* **Moderator**  

`!permit [user]`  
Permit someone to post a link for a configured period of time  
*Needed rights:* **Moderator**  

`!moderation`  
Shows usage for the various chat moderation options  
*Needed rights:* **Administrator**  

`!moderation links [on / off]`  
Enable/Disable the link filter  
*Needed rights:* **Administrator**  

`!moderation caps [on / off]`  
Enable/Disable the caps filter  
*Needed rights:* **Administrator**  

`!moderation spam [on / off]`  
Enable/Disable the spam filter  
*Needed rights:* **Administrator**  

`!moderation symbols [on / off]`  
Enable/Disable the symbol filter  
*Needed rights:* **Administrator**  

`!moderation emotes [on / off]`  
Enable/Disable the emotes filter  
*Needed rights:* **Administrator**  

`!moderation colors [on / off]`  
Enable/Disable the message color filter  
*Needed rights:* **Administrator**  

`!moderation longmessages [on / off]`  
Enable/Disable the longmessages filter  
*Needed rights:* **Administrator**  

`!moderation regulars [links / caps / symbols / spam / emotes / colors / longmessages / spamtracker] [true / false]`  
Enable or disable if regulars get moderated by that filter  
*Needed rights:* **Administrator**  

`!moderation subscribers [links / caps / symbols / spam / emotes / colors / longmessages / spamtracker] [true / false]`  
Enable or disable if subscribers get moderated by that filter  
*Needed rights:* **Administrator**  

`!moderation silenttimeout [links / caps / symbols / spam / emotes / colors / longmessages / blacklist / spamtracker/ all] [true / false]`  
Enable or disable if the warning and timeout message will be said for that filter  
*Needed rights:* **Administrator**  

`!moderation warningtime [links / caps / symbols / spam / emotes / colors / longmessages / spamtracker] [time in seconds]`  
Sets a warning time for a filter. This is when the user gets timed out for the first time  
*Needed rights:* **Administrator**  

`!moderation timeouttime [links / caps / symbols / spam / emotes / colors / longmessages / spamtracker] [time in seconds]`  
Sets a timeout time for a filter. This is when a user gets timed out the for the second time  
*Needed rights:* **Administrator**  

`!moderation linksmessage [message]`  
Sets the link warning message  
*Needed rights:* **Administrator**  

`!moderation capsmessage [message]`  
Sets the cap warning message  
*Needed rights:* **Administrator**  

`!moderation symbolsmessage [message]`  
Sets the symbols warning message  
*Needed rights:* **Administrator**  

`!moderation emotesmessage [message]`  
Sets the emotes warning message  
*Needed rights:* **Administrator**  

`!moderation colorsmessage [message]`  
Sets the color warning message  
*Needed rights:* **Administrator**  

`!moderation longmsgmessage [message]`  
Sets the long message warning message  
*Needed rights:* **Administrator**  

`!moderation spammessage [message]`  
Sets the spam warning message  
*Needed rights:* **Administrator**  

`!moderation blacklistmessage [message]`  
Sets the blacklist warning message  
*Needed rights:* **Administrator**  

`!moderation permittime [seconds]`  
Sets the permit time in seconds  
*Needed rights:* **Administrator**  

`!moderation capslimit [amount]`  
Sets the amount (in percent) of caps allowed in a message  
*Needed rights:* **Administrator**  

`!moderation capstriggerlength [amount]`  
Sets the minimum amount of charaters before checking for caps  
*Needed rights:* **Administrator**  

`!moderation spamlimit [amount]`  
Sets the amount of repeating charaters allowed in a message  
*Needed rights:* **Administrator**  

`!moderation symbolslimit [amount]`  
Sets the amount (in percent) of symbols allowed in a message  
*Needed rights:* **Administrator**  

`!moderation symbolsgrouplimit [amount]`  
Sets the max amount of grouped symbols allowed in a message  
*Needed rights:* **Administrator**  

`!moderation symbolstriggerlength [amount]`  
Sets the minimum amount of charaters before checking for symbols  
*Needed rights:* **Administrator**  

`!moderation emoteslimit [amount]`  
Sets the amount of emotes allowed in a message  
*Needed rights:* **Administrator**  

`!moderation messagecharacterlimit [amount]`  
Sets the amount of characters allowed in a message  
*Needed rights:* **Administrator**  

`!moderation messagecooldown [seconds]`  
Sets a cooldown in seconds on the timeout messages (minimum is 10 seconds)  
*Needed rights:* **Administrator**  

`!moderation messagecooldown messagecooldown [seconds]`  
Sets a cooldown in seconds on the timeout messages (minimum is 10 seconds)  
*Needed rights:* **Administrator**  

`!moderation blacklisttimeouttime [seconds]`  
Sets the timeout time for the blacklist  
*Needed rights:* **Administrator**  

### commandCoolDown.js
*./core/commandCoolDown.js*

`! [seconds]`  
No description  

`!toggleglobalcooldown`  
Enables/Disables the global command cooldown.  
*Needed rights:* **Administrator**  

`!toggleperusercooldown`  
Enables/Disables the per  

`!globalcooldowntime [seconds]`  
Sets the global cooldown time in seconds.  
*Needed rights:* **Administrator**  

`!togglemodcooldown`  
Enable/Disable mods being affected by cooldowns  
*Needed rights:* **Administrator**  

### commandPause.js
*./core/commandPause.js*

`!pausecommands [seconds]`  
Pause all command usage for the given amount of time. If [seconds] is not present, uses a default value  
*Needed rights:* **Moderator**  

`!pausecommands clear [seconds]`  
Unpause commands  
*Needed rights:* **Moderator**  

### commandRegister.js
*./core/commandRegister.js*

### fileSystem.js
*./core/fileSystem.js*

### gameMessages.js
*./core/gameMessages.js*

### jsTimers.js
*./core/jsTimers.js*

### keywordCoolDown.js
*./core/keywordCoolDown.js*

### logging.js
*./core/logging.js*

`!log`  
Get current logging usage  
*Needed rights:* **Administrator**  

`!log rotatedays [days]`  
Display or set number of days to rotate the logs. 0 to disable log rotation.  
*Needed rights:* **Administrator**  

`!log files [days]`  
Toggle the logging of files  
*Needed rights:* **Administrator**  

`!log files [days]`  
Toggle the logging of events  
*Needed rights:* **Administrator**  

`!log files [days]`  
Toggle the logging of errors  
*Needed rights:* **Administrator**  

### misc.js
*./core/misc.js*

### patternDetector.js
*./core/patternDetector.js*

### permissions.js
*./core/permissions.js*

`!users`  
List users currently in the channel  
*Needed rights:* **Moderator**  

`!mods`  
List mods currently in the channel  
*Needed rights:* **Moderator**  

`!permission [username] [groupId]`  
Get your current permission or optionally set the user permission for a user.  
*Needed rights:* **Moderator**  

`! [username] [groupId]`  
No description  

`!permission`  
Give's you all the permissions with there id's  
*Needed rights:* **Moderator**  

### streamInfo.js
*./core/streamInfo.js*

### timeSystem.js
*./core/timeSystem.js*

`!time`  
Announce amount of time spent in channel  
*Needed rights:* **Administrator**  

`!time add [user] [seconds]`  
Add seconds to a user's logged time (for correction purposes)  
*Needed rights:* **Administrator**  

`!time take [user] [seconds]`  
Take seconds from a user's logged time (for correction purposes)  
*Needed rights:* **Administrator**  

`!time promotehours [hours]`  
Set the amount of hours a user has to be logged to automatically become a regular  
*Needed rights:* **Administrator**  

`!time autolevel [hours]`  
Auto levels a user to regular after hitting 50 hours.  
*Needed rights:* **Administrator**  

`!time autolevel autolevel [hours]`  
Auto levels a user to regular after hitting 50 hours.  
*Needed rights:* **Administrator**  

`!streamertime`  
Announce the caster's local time  
*Needed rights:* **Administrator**  

`!timezone [timezone name]`  
Show configured timezone or optionally set the timezone. See List: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones  
*Needed rights:* **Administrator**  

### updates.js
*./core/updates.js*

### whisper.js
*./core/whisper.js*

`!togglewhispermode`  
Toggle whisper mode  


---
## ./games
### brawl.js
*./games/brawl.js*

`!brawl`  
Start a brawl. Stream has to run, cooldown 15 min  
*Needed rights:* **Moderator**  

`!brawl top10`  
Shows top10 brawlers  
*Needed rights:* **Viewer**  

`!pileon`  
Participate in brawl  
*Needed rights:* **Viewer**  

### opferschoki.js
*./games/opferschoki.js*

`!opferschoki`  
Sacrifice up to 5% of your points to the gods (cap 66)  
*Needed rights:* **Viewer**  

`!opferschoki summon`  
Summon schokthulu (for testing purposes)  
*Needed rights:* **Administrator**  

`!opferschoki doom`  
Doom the chat (for testing purposes)  
*Needed rights:* **Administrator**  


---
## ./handlers
### emotesHandler.js
*./handlers/emotesHandler.js*

### gameWispHandler.js
*./handlers/gameWispHandler.js*

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

`!gamewisp`  
Base command for GameWisp options.  

### keywordHandler.js
*./handlers/keywordHandler.js*

`!keyword`  
Base command for keyword options  
*Needed rights:* **Administrator**  

`!keyword add [keyword] [response]`  
Adds a keyword and a response  
*Needed rights:* **Administrator**  

`!keyword remove [keyword]`  
Removes a given keyword  
*Needed rights:* **Administrator**  

`! [keyword]`  
No description  

`! [keyword]`  
No description  

### panelHandler.js
*./handlers/panelHandler.js*

### subscribeHandler.js
*./handlers/subscribeHandler.js*

`!subwelcometoggle`  
Enable or disable subscription alerts  
*Needed rights:* **Moderator**  

`!resubwelcometoggle`  
Eenable or disable resubsciption alerts  
*Needed rights:* **Moderator**  

`!submessage [message]`  
Set a welcome message for new subscribers when a reward is given  
*Needed rights:* **Moderator**  

`!resubmessage [message]`  
Set a message for resubscribers when a reward is given  
*Needed rights:* **Moderator**  

`!subscribereward [points]`  
Set an award for subscribers  
*Needed rights:* **Moderator**  

`!subscribers`  
Enables subscription only chat mode  
*Needed rights:* **Moderator**  

`!subscribersoff`  
Disables subscription only chat mode  
*Needed rights:* **Moderator**  

### youtubeHandler.js
*./handlers/youtubeHandler.js*

`!ytplaylist`  
Shows instructions for the playlist module  
*Needed rights:* **Administrator**  

`!ytplaylist show`  
Shows playlists currently active  
*Needed rights:* **Administrator**  

`!ytplaylist add [playlistID]`  
Adds a youtube playlist  
*Needed rights:* **Administrator**  

`!ytplaylist del [playlistID]`  
Removes a youtube playlist  
*Needed rights:* **Administrator**  

`!ytplaylist api [APIkey]`  
Sets the youtube API key for playlists  
*Needed rights:* **Administrator**  


---
## ./systems
### betSystem.js
*./systems/betSystem.js*

`!bet`  
Performs bet operations.  
*Needed rights:* **Viewer**  

`!bet open [option option option ...]`  
Opens a bet with options; not allowed to be digits, words only.  
*Needed rights:* **Moderator**  

`!bet close [option option option ...]`  
Closes the bet.  
*Needed rights:* **Moderator**  

`!bet arena [option option option ...]`  
Opens an HS arena bet.  
*Needed rights:* **Moderator**  

`!bet dota [option option option ...]`  
Opens a dota bet.  
*Needed rights:* **Moderator**  

`!bet end [option]`  
Ends the bet and selects [option] as the winner.  
*Needed rights:* **Moderator**  

`!bet abort [option]`  
aborts bet.  
*Needed rights:* **Moderator**  

`!bet setminimum [value]`  
Set the minimum value of a bet.  
*Needed rights:* **Administrator**  

`!bet setmaximum [value]`  
Set the maximum value of a bet.  
*Needed rights:* **Administrator**  

`!bet setmaximum setmaximum [value]`  
Set the maximum value of a bet.  
*Needed rights:* **Administrator**  

### cleanupSystem.js
*./systems/cleanupSystem.js*

`!cleanup time [amount in seconds]`  
Will remove users from the times table with less then the seconds you chose.  
*Needed rights:* **Administrator**  

`!cleanup points [amount of points]`  
Will remove users from the points table with less then the points you chose.  
*Needed rights:* **Administrator**  

`!cleanup all [time in seconds]`  
Will remove users from all the db tables with less then the seconds you chose.  
*Needed rights:* **Administrator**  

### noticeSystem.js
*./systems/noticeSystem.js*

`!notice`  
Base command for managing notices  
*Needed rights:* **Administrator - Administrator**  

`!notice get [id]`  
Gets the notice related to the ID  
*Needed rights:* **Administrator**  

`!notice edit [id] [new message]`  
Replace the notice at the given ID  
*Needed rights:* **Administrator**  

`!notice remove [id]`  
Removes the notice related to the given ID  
*Needed rights:* **Administrator**  

`!notice add [message or command]`  
Adds a notice, with a custom message, or a command ex: !notice add command:COMMANDS_NAME  
*Needed rights:* **Administrator**  

`!notice interval [minutes]`  
Sets the notice interval in minutes  
*Needed rights:* **Administrator**  

`!notice req [message count]`  
Set the number of messages needed to trigger a notice  
*Needed rights:* **Administrator**  

`!notice config [message count]`  
Shows current notice configuration  
*Needed rights:* **Administrator**  

`!notice toggle [message count]`  
Toggles notices on and off  
*Needed rights:* **Administrator**  

`!notice toggleoffline [message count]`  
Toggles on and off if notices can be said in chat if the channel is offline  
*Needed rights:* **Administrator**  

### pointSystem.js
*./systems/pointSystem.js*

`!points`  
Announce points in chat when no parameters are given.  
*Needed rights:* **Viewer**  

`!points add [username] [amount]`  
Add an amount of points to a user's balance  
*Needed rights:* **Administrator**  

`!points take [username] [amount]`  
Take an amount of points from the user's balance  
*Needed rights:* **Administrator**  

`!points set [username] [amount]`  
Set the user's points balance to an amount  
*Needed rights:* **Administrator**  

`!points all [amount]`  
Send an amount of points to all users in the chat  
*Needed rights:* **Administrator**  

`!points takeall [amount]`  
Remove an amount of points to all users in the chat  
*Needed rights:* **Administrator**  

`!points setname single [name]`  
Set the points name for single points  
*Needed rights:* **Administrator**  

`!points setname multiple [name]`  
Set the points name for plural points  
*Needed rights:* **Administrator**  

`!points setname delete [name]`  
Deletes single and multiple custom names  
*Needed rights:* **Administrator**  

`!points setgain [amount]`  
Set the amount of points gained per payout interval while the channel is online, can be overriden by group settings  
*Needed rights:* **Administrator**  

`!points setofflinegain [amount]`  
Set the amount of points gained per interval while the channel is offline, can be overridden by group settings  
*Needed rights:* **Administrator**  

`!points setinterval [minutes]`  
Set the points payout interval for when the channel is online  
*Needed rights:* **Administrator**  

`!points setofflineinterval [minutes]`  
Set the points payout interval for when the channel is offline  
*Needed rights:* **Administrator**  

`!points bonus [amount] [time in minutes]`  
Gives a bonus amount of points at each payouts  
*Needed rights:* **Administrator**  

`!points resetall [amount] [time in minutes]`  
Deletes everyones points  
*Needed rights:* **Administrator**  

`!makeitrain [amount]`  
Send a random amount of points to each user in the channel  
*Needed rights:* **Administrator**  

`!gift [user] [amount]`  
Give points to a friend.  
*Needed rights:* **Regular**  

`!penalty [user] [time]`  
Stop a user from gaining points for X amount of minutes.  
*Needed rights:* **Moderator**  

### ranksSystem.js
*./systems/ranksSystem.js*

`!rankedit`  
Displays the usage of rankedit.  
*Needed rights:* **Administrator**  

`!rankedit add [time] [rankname]`  
Add a new rank. Time is in hours.  
*Needed rights:* **Administrator**  

`!rankedit del [time]`  
Deletes the rank associated with the given time  
*Needed rights:* **Administrator**  

`!rankedit custom [user] [rankname]`  
Add a custom rank to a user.  
*Needed rights:* **Administrator**  

`!rankedit customdel [user]`  
Remove a custom rank from a user.  
*Needed rights:* **Administrator**  

`!rankedit settime [time]`  
Number of minimum hours before user can choose custom rank.  
*Needed rights:* **Administrator**  

`!rankedit setcost [points]`  
Cost of custom rank.  
*Needed rights:* **Administrator**  

`!rank`  
Display current rank.  
*Needed rights:* **Viewer**  

`!rank set [rankname]`  
Set rank for self if enough hours and points, if applicable, available in chat.  
*Needed rights:* **Viewer**  

`!rank del [rankname]`  
Deletes customized rank.  
*Needed rights:* **Viewer**  


m1nebot @commandpath Parser. Executed on: 15/09/2016 @ 06:02:07 
