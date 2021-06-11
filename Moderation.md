# Moderation
Moderation is by far one of the most appealing aspects of Doraemon, so I'm here to explain every command related to moderation!

Syntax: ```<parameter> (optional parameter) the symbols aren't actually used in the commands. [OVERLOAD] will be placed when there's an overload for the same command. What this means is that there are two versions of the command, usually taking different parameters.```

## note <user> <content>
Applies a note to a user's moderation record, only Staff can view these notes.
## purge <amount>
Purges the amount of messages specified in the current channel.
## [OVERLOAD] purge <amount> <user>
Purges messages in the current channel sent by a specific user.
## kick <user> <reason>
Kicks the user for the specified reason from the guild. DM's them the reason.
## warn <user> <reason>
Warns a user for the specified reason. This will also DM the user a message detailing the warn, like the reason.
## ban <user> <reason>
Bans the user from the guild, and notifies them via DM.
## [OVERLOAD] <userId> <reason>
You can provide a userId here instead of a mention, allowing for bans to be placed on users even if they aren't in the guild, however, the bot will not attempt to DM the user.
## tempban <user> <duration> <reason> 
Temporarily-bans a user from the guild. Valid time formats are ```h -> hours, m -> minutes, s -> seconds, w -> weeks, d -> days```.
## massban <user id's>
Bans all the userId's provided from the guild. Valid usage is ```!massban 851701919340953640 533776358980059137``` you can specify as many id's as you want.
## unban <userId> (reason)
Unbans a user from the guild.
## mute <user> <duration> <reason>
Mutes a user from talking in chat, same time formats as in the ```!tempban``` command.
## unmute <user> (reason)
Removes a currently existing mute from a user.

