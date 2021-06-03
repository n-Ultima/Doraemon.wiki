Doraemon starts via a modded ```IHostBuilder```, where we use ```Discord.Addons.Hosting```. This is detailed in ```Startup.cs```, inside Doraemon/Startup.cs

# Roadmap of features and projects
## Doraemon
Doraemon is where all command modules and Startup are stored. This is the main front end of the bot.
##Doraemon.Common
This holds all Common methods or anything of the sort, such as attributes, extensions, etc.
##Doraemon.Data
By far the biggest project of the 3, Doraemon.Data contains all the backend services needed. These mainly being Services relating to the PostgreSQL server. We also have our CommandHandler here, which is used to handle and read commands.
### Message Received Handlers
Found inside Doraemon.Data.Events.MessageReceivedHandlers, this is used for AutoModeration. For example, spam check, Discord Invite link check, Restricted word check, etc, all takes place here. We simply declare the event in CommandHandler.cs, and have the method take a ```SocketMessage``` as a parameter.