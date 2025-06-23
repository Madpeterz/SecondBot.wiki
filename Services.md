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

### RabbitMQ
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#rabbit)
* [About](https://github.com/Madpeterz/SecondBot/wiki/Message-Q)

### Commands 
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#commands) 
* [Commands library](https://wiki.blackatom.win/)
* [Demo SL scripts](https://github.com/Madpeterz/SecondBot/wiki/Events-API-%E2%80%90-LSL-example)

Allows the bot to take commands from supported inputs (chat,im,http,discord) and do something in the grid with them.

chat based commands i.e IM,discord,localchat (if enabled) follow this formatting

```
command|||arg[~#~arg](#|#reply_target)(@@@sha1 hash of command)(;|;unixtime of command)
```

the parts in (  ) are totaly option if needed based on your setup
the parts in [  ] are repeatable

example

```
Say|||0~#~Hello world
```
or
```
Say|||0~#~What is going on?@@@52418c2e69c12cac93f0d1...
```

the hash check is made up as follows

1. command
2. then the args joined by the split char
3. then the current unixtime (if enabled)
4. the bots command secret

example
```
Say0~#~Hello World1739391779ThisisSecret
```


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
* [Help docs](https://github.com/Madpeterz/SecondBot/wiki/Chat-AI-support-%5BChatGPT-ect%5D)

Enable the bot to use a ML system to respond to messages (local chat, group chat [limit 1 group], IM)

### SMTP
* [View Config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#smtp)

Enable the bot to send emails for alerts, logins, command replys and via commands

_requires a vaild SMTP connection_


