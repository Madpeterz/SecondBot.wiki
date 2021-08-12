By default the bots should not write anything to disk (unless running in command line mode) 
but this leaves the issue of them forgetting things when they restart (due to update / server reboot)

by setting up a mysql DB and filling in the SQLDB config values you can allow the bot to store and retrieve data.

### New commands as part of KeyValue storage
1. ReadKeyValue
2. SetKeyValue
3. ClearKeyValue

### Guest logging
as part of the OnEvents system you can call "LogGuestEntry" when someone enters the area.
and "LogGuestExit" when they leave. example OnEvents will be Added/Updated soon for these


### Lockout saving
without the DB when the bot restarts the onEvent lockout is losts SQL allows the bot to recover this so no more
unwanted invites or other onEvent actions.


The Structure for the database can be found here: - LINK TO SQL Structure soon TM - 


