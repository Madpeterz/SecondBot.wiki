The "Events" version of the bot is built on "Services" vs the older way that had just a ever expanding single core.

### BotClient 
[View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#basic)

the first service that gets setup all other services get their start triggers from this.
controls logging into the grid.


### DataStore 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#datastore)

keeps a history of stuff that has been seen / said / done, without having to hit the grid repeatedly
giving faster results


### Http 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#http) 
* [API example](https://github.com/Madpeterz/SecondBotAPIDemo)

Allows the bot to accept inbound HTTP connections so you can control the bot from outside of the grid


### Commands 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#commands) 
* [Commands library](https://wiki.blackatom.win/)
* [Demo SL scripts](https://github.com/Madpeterz/SecondBot/wiki/Events-API-%E2%80%90-LSL-example)

Allows the bot to take commands from supported inputs (chat,im,http,discord) and do something in the grid with them.


### Discord 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#discord)
* [Discord setup guide](DiscordSetupUrl)

Gives a interface to control the bot, and chat via local/im/group in the grid from Discord, you can also
control discord using the commands service.


### Interaction 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#interaction)
* The AcceptNext command under Avatars make this alot more flexable
Expand what the bot will do with a set trigger like getting a group invite without needing any scripts


### Relay
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#relay)

Relay messages the bot gets to somewhere else example discord to local chat


### Homebound 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#homebound)

Attempts to get the bot to be at a known location and avoid restart events that could take the bot offline


### Events 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#events) 
* [Example Json output](EventsJsonOutputExample)

take some triggers from the grid like Group membership changes and route them to something else


### Dialog 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#dialog)

interact with script dialog boxs with the bot


### Custom Commands 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#dialog)

create your own chain of commands that are triggered by one command
~ Note: Custom commands can not trigger other custom commands.

### OnEvents 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#onevents)
* [View help docs](https://github.com/Madpeterz/SecondBot/wiki/OnEvents-%E2%80%90-Service-docs)
* [Event maker](soon)

automated bot actions based on triggers

### RLV 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#rlv)

Enable support for RLV to control the bot (requires a relay like a collar to be attached first!)
based on the RLV core from Radegast (so some stuff might not work)
~ Note Disables Homebound service

### ChatGPT
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#chatgpt)

Enable the bot to use ChatGPT to respond to messages (local chat, group chat [limit 1 group], IM)

you will need a to register an account [Open AI platform](https://platform.openai.com/docs/overview) 

some models / request limits require a paid for account [Usage limits](https://platform.openai.com/settings/organization/limits)

You will want to create a org key for the bot [Create api key](https://platform.openai.com/organization/api-keys)