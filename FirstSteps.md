Below is a guide on how to start using Doraemon. However, this isn't a definitive guide, as every use case is different.

# Prerequisites
To begin using Doraemon, you need a few things:
* A Discord Application(found <a href=https://discordapp.com/developers/applications> here </a>), add a bot, and copy your token. Generate a OAuth2 Link. Make sure you enable all the privileged gateway intents.
* <a href=https://www.postgresql.org/download/> PostgreSQL Database </a>.
* <a href=https://www.microsoft.com/net/download> The latest .NET Core SDK for your platform.</a>

If all of these have been met, then you can move on to opening the ```Doraemon.sln``` file.

# Setting the Configuration
## Config File
Configuration settings are set within ```config.json.example```, located in ```Doraemon.Data```.
> Make sure that config.json's properties are set to "Copy if Newer" inside your properties.

## List of Configuration Options
* DbConnection - This is your login to your PostgreSQL database. A connection string usually looks like:
```Server=127.0.0.1;Port=5432;Database=myDataBase;User Id=myUsername;Password=myPassword;```
* Token - This is required to even start your bot. It's how Doraemon connects to the Discord API.
* MainGuildId - The ID of the guild you will be running Doraemon in mainly. This is used for setting up the Mute role in all of your channels.
* Prefix - This is what the default command prefix should be! You can change this to whatever you like.
* PromotionRoleId - The role users can be promoted to using the ```PromotionModule```. 
* StaffRoleId - The role that all of your Staff members have, such as a generic ```Staff``` role.

### Log Configs
* ModLogChannelId - Logs all Moderator actions that are actioned using Doraemon.
* UserJoinedLogChannelId - Logs all user joins.
* MessageLogChanneId - Where messages that are either edited or deleted are sent to.
* PromotionLogChannelId - The channel where user promotions will be logged.

## Database
I tried to make the bot as easy as possible to use, there's one thing you have to do yourself though. I'll walk you through it:
1. Download <a href=https://www.pgadmin.org/download/> pgAdmin </a>. This will allow you to have a user-interface to use your postgres database required for Doraemon.
2. Connect to the database in pgAdmin, then, open the ```Query Tool```. Here, run the following query:
```
CREATE EXTENSION citext;
```
This is the only thing you have to run here. This will allow certain columns for things like Tag names, Guild names, etc, to be case-insensitive.

Now, open a Command-Line tool, and cd (change directory) into the ```Doraemon.Data``` folder. There, you need to run the following command:
```
dotnet tool install --global dotnet-ef
```
This will install the Entity Framework Command-Line tools into your computer. We can use this to add migrations, and most importantly, interact with the database. However, you only need to run one command:
```
dotnet ef database update
```
This will automatically setup your postgres database to have all the tables required.
If this has been setup, you can start the bot, to learn how, view <a href=https://github.com/n-Ultima/Doraemon/wiki/Starting> this wiki page </a>!