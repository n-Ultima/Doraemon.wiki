# Configuration Options(Continued)
As Doraemon is very advanced, there are a lot of things to configure! These include:
* Role claims/User claims
* Punishment escalations

I'll walk you through how to set all this up!
* Note, please make sure your Postgres Database is up and running, and that your bot is able to start.

## Role Claims
Role claims are different "claims" that each role has. For example, your "Moderator" role should have the "InfractionCreate" claim. Or say you have an alt account that you want to have every claim.
### Commands:
To add a claim to a role, use this command:
```
role claims add <role> <claim>
```
To add a claim to a user, use this command:
```
user claims add <user> <claim>
```
Then it's just vice versa for removing claims, using ```remove``` instead of ```add```.
Valid Claims:
```
InfractionView - View Infractions
InfractionCreate - Create Infractions
InfractionDelete - Delete Infractions
InfractionUpdate - Update Infractions
BypassAutomoderation - Bypass all automoderation related checks to messages.
ModmailManage - Manage modmail tickets
PromotionRead - See ongoing promotions
PromotionStart - Start campaigns for other users
PromotionComment - Vote/comment on other campaigns
PromotionManage - Accept/Reject campaigns
TagManage - Create/Manage tags that you own
GuildManage - Manage guild invites that are whitelisted/blacklisted.
AuthorizationManage - Manage claims and have access to all other claims.
```
The claims above are valid for users and roles.

### Some things to note
* Server Owner automatically will be granted access to the "AuthorizationManage" claim, which already gives access to every other claim.
* Users with the Administrator permission are given the "GuildManage" claim.

## Escalations
By default, no punishment escalations are configured. Something you can do though, is configure them.
Escalations can have up to 5. So you can't configure actions for anything above 5 warns.
To add an escalation, use:
```
set punishment escalation <NumberOfInfractions> <InfractionType> <OptionalDuration>
```
To modify an escalation, use:
```
update punishment escalation <NumberOfInfractions> <Duration>
OR
update punishment escalation <NumberOfInfractions> <InfractionType>
```
To remove an escalation all together, use:
```
remove punishment escalation <NumberOfInfractions>
```
Note that all these commands require the user to have the AuthorizationManage claim.
