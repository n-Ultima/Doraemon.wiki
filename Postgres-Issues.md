# Postgres Issues

Sometimes, postgres may mess up, and you can't access anything db related inside the bot. However, you can still do manual queries.
## Adding claims
```sql
insert into "UserClaimMaps"("UserId", "Type") values (<userId> 12)
```
This would give the user ID provided the 'AuthorizationManage' claim.