The "Events" version of the bot is built on "Services" vs the older way that had just a ever expanding single core.

### BotClient [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

the first service that gets setup all other services get their start triggers from this.
controls logging into the grid.


### DataStore [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

keeps a history of stuff that has been seen / said / done, without having to hit the grid repeatedly
giving faster results


### Http [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services) 

* [API example](HttpApiexampleurl)

Allows the bot to accept inbound HTTP connections so you can control the bot from outside of the grid


### Commands [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services) 

* [Commands library](CommandsLiburl)
* [Demo SL scripts](SLStoreUrl)

Allows the bot to take commands from supported inputs (chat,im,http,discord) and do something in the grid with them.


### Discord [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

* [Discord setup guide](DiscordSetupUrl)

Gives a interface to control the bot, and chat via local/im/group in the grid from Discord, you can also
control discord using the commands service.


### Interaction [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

Expand what the bot will do with a set trigger like getting a group invite without needing any scripts


### Homebound [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

Attempts to get the bot to be at a known location and avoid restart events that could take the bot offline


### Events [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services) 

* [Example Json output](EventsJsonOutputExample)

take some triggers from the grid like Group membership changes and route them to something else


### Dialog [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

interact with script dialog boxs with the bot


### Custom Commands [View Config](https://github.com/Madpeterz/SecondBot/wiki/Services)

create your own chain of commands that are triggered by one command
~ Note: Custom commands can not trigger other custom commands.