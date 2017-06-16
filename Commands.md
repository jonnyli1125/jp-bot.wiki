# Commands

To show all commands available to you, type `!help` anywhere the bot can see. You will receive a private message listing all commands available to you.

### Syntax Help
* `[]` - optional argument
* `<>` - required argument
* `*` - any number of arguments
* `k=v` - kwargs style argument (each key-value pair is separated by space, and the key and value are separated by the "=" character).
* `**` - any number of kwargs

## General Commands
### !help  
Syntax: `!help [command/section]`  
Aliases: `info` `h` `cmds` `commands`  
Show all commands available to you. You can also specify a specific command or section.
### !jisho
Syntax: `!jisho [limit] <query>`  
Aliases: `j`  
Searches Japanese-English dictionary http://jisho.org/.  
See http://jisho.org/docs for extra search options (the bot supports them all!), such as kanji, example sentences, etc.
### !alc
Syntax: `!alc [limit] <query>`  
Searches English-Japanese dictionary http://alc.co.jp/.
### !strokeorder
Syntax: `!strokeorder <character>`  
Aliases: `so`  
Shows stroke order for a kanji character.
### !tag
Syntax: `!tag <tag> [content/delete]`  
Display, add, edit, or delete tags (text stored in the bot's database).  
Anyone can create a tag, but only the creator of the tag or moderators can edit/delete a tag.
### !timezone
Syntax: `!timezone <time> <from> <*to>` or `!timezone <*timezone>`  
Aliases: `tz`  
Displays time in given timezone(s).
### !showvc
Syntax: `!showvc`  
Aliases: `hidevc`  
Toggles visibility to the #voice-* text channels.
### !studying
Syntax: `!studying <resource>`  
Add/remove a role to yourself, i.e. `!studying Genki 1`.
### !yourei
Syntax: `!yourei [limit] <query> [context=bool]`  
Searches Japanese example sentences from http://yourei.jp/.
### !nyanglish
Syntax: `!nyanglish [limit] <query> [context=bool]`  
Searches English example sentences from http://nyanglish.com/.
### !google
Syntax: `!google [limit] <query>`  
Aliases: `g`  
Searches the web through google.
### !taekim
Syntax: `!taekim [limit] <query>`  
Aliases: `tk`  
Searches http://guidetojapanese.org/.

## Moderation Commands:
### !warn
Syntax: `!warn <user> [reason]` or `!warn <user> [duration=hours] [reason=str]`  
Adds a warning to a user. The user will not be restricted in any way.  
Users may not have more than one warning at once. By default, warnings last for 14 days, unless specified in the command arguments. Warnings do not show in #mod-log.
### !mute
Syntax: `!mute <user> [reason]` or `!mute <user> [duration=hours] [reason=str]`  
Adds a mute to a user. The user will not be able to send messages or speak in voice channels.  
Users may not have more than one mute at once. By default, mutes last for 2 days, unless specified in the command arguments. Mutes will show in #mod-log.
### !ban
Syntax: `!ban <user> [reason]`  
Bans a user. The user will be kicked, banned, and have their message history for the last 24 hours deleted.  
The user must be specified by @mention or name#discriminator (4 letter ID number).  
If the user does not exist, has already left the server, or was not given in one of the two above search formats, the bot will prompt the moderator to search server chat logs for the user.  
Bans are indefinite, and show in #mod-log.
### !unwarn
Syntax: `!unwarn <user> [reason]`  
Removes a warning for a user.
### !unmute
Syntax: `!unmute <user> [reason]`  
Removes a mute for a user.
### !reason
Syntax: `!reason <user> <reason>`  
Edits the reason of the given user's most recent punishment.
### !modhistory
Syntax: `!modhistory <user>`  
Aliases: `modh`  
Displays punishment history for a user.
### !bans
Syntax: `!bans [page]`  
Lists the bans in this server, including banned users' Discord IDs.

## Bot Commands:
### !uptime
Syntax: `!uptime`  
Displays bot process uptime.
### !userinfo
Syntax: `!userinfo <user>`  
Aliases: `uinfo` `u` `ui`  
Displays discord user info for a user.