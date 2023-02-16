
## Where
***About:***
All where events are treated as "And" so all checks must pass for the onEvent to trigger

***Default Args:***
The following args are found in all On trigger events
>BotSim - string
>BotParcel - string
>BotSitting - bool

*Example where check:*
``"[BotSitting] {IS} false"``

## Matching words
***About:***
The following are the middle Conditions you can use in a where check

| Check | About | Example |
|--|--|--|
|{IN_GROUP}|Left is in the group on the right  |  `` "[avataruuid] {IN_GROUP} GroupUUID"``|
|{NOT_IN_GROUP}|Left is NOT the group on the right  |  `` "[avataruuid] {NOT_IN_GROUP} GroupUUID"``|
|{IS}|Values match  |  `` "[avatarname] {IS} Madpeter Zond"``|
|{NOT}|Values don't match  |  `` "[avatarname] {NOT} Madpeter Zond"``|
|{IS_EMPTY}|Value on the left is NULL or ""  |  `` "[avatarname] {IS_EMPTY} false"``|
|{HAS}|Value on the left contains value on the right  |  `` "[avatarname] {HAS} Linden"``|
|{MISSING}|Value on the left does NOT contain value on the right  |  `` "[avatarname] {MISSING} Lookup"``|
|{IS_UUID}|Value on the appears to be a UUID  |  `` "[avataruuid] {IS_UUID} true"``|
|{CRON}| Value on the left passes the Cron check  |  `` "/1 * * * * * {CRON} true"``|
|{LOCKOUT}| UUID on the left lockout status (true if in lockout)  |  `` "[avataruuid] {LOCKOUT} false"``|

## Cron checks
*Warning:*
The Cron option is only enabled under the "Clock" On Event!
any other usage will result in a failed check!

when the cron code on the left is vaild for the current time
"min hour day month dayofweek"

| Check  | About |
|--|--|
| * | Any value is vaild |
| Number | Matchs the value only |
| /% | Mod % is zero
| L | Last value
| E | Even values
| O | Odd values

***Support:***

| Check | min | hour | day | month | day of week |
|--|--|--|--|--|--|
| * | Yes | Yes | Yes | Yes | Yes |
| Number | 0:59| 0:23 | 0:31| 1:12 | 1:7 (1 is monday) |
| /%| Yes | Yes | Yes | Yes | Yes |
| L| 59 | 23 | Yes | 12| 7 |
| E| Yes | Yes | Yes | Yes | Yes  |
| O| Yes | Yes | Yes | Yes | Yes  |

***Examples:***

| Check | About |
|--|--|
| "0 * * * * {CRON} true" | First min of every hour |
| "/5 * * * * {CRON} true" | Every 5 mins |
| "L L L * * {CRON} true" | Last min of Last hour of Last day of the month |
| "0 0 1 E * {CRON} true" | First min of First hour of First day of every even month |
| "59 23 * * 7 {CRON} true" |  Last min of Last hour of any day of any month when its Sunday |


## Monitor
*Values*
> Empty
> Group UUID

*About:*
``if you dont set a group to Monitor the "GroupMemberJoins" and "GroupMemberLeaves" events will never fire for the selected groups.``



## On

| Trigger | About | Args |
|--|--|--|
|Clock  | a timer every 60 secs | # |
|GroupMemberJoins   | User joins group| avataruuid, groupuuid, avatarname |
|GroupMemberLeaves   | User leaves group| avataruuid, groupuuid, avatarname |
|GuestEntersArea   | Tracker finds new Avatar| avataruuid,avatarname, AvatarSim, AvatarParcel |
|GuestLeavesArea   | Tracker loses Avatar| avataruuid,avatarname |
|ChangeSim   | Bot leaves a sim| oldSim |
|SimAlertMessage   | Alert message| message |
|StatusMessage   | Bot status change| connected, sim |
|MoneyEvent   | when the bot sends or gets a payment [added 19/09/2022]| balance, amount, touuid, fromuuid, fromname, toname, transactionid, description |

## Actions

Any valid command [(See wiki for commands)](https://wiki.blackatom.live/files/Commands.html)
you can pass in arguments

example
``
IM|||[avataruuid]~#~Hello there [avatarname]
``

you can also pass a UUID into the lockout system

``
lockout=[avataruuid]+240
``

this will add the avatars uuid to the lockout DB for 4 mins, 
good if you want to stop people from getting spammed with group invites 

lockout supports a range from 60 to 9999



## Loading Events from docker

for each event please create the following ENV values

| Value | About | Example |
|--|--|--|
|event_X_enabled  | true/false - Should this event be active | true |
|event_X_title  | string - helper hint about what the event does | autoSit |
|event_X_monitor  | string - groupUUID or empty | 
|event_X_on  | string - groupUUID or empty | Clock |
|event_X_where_Y  | repeatable where check increase Y (starts at 1) | "0 * * * * {CRON} true" |
|event_X_action_Y  | repeatable script command increase Y (starts at 1) | "Fly\|\|\|True" |

event X starts at 1 and increases for each new event you wish to add.

## Example Docker events

	event_1_enabled=true 
        event_1_title=inviter
	event_1_monitor=groupUUIDhere 
	event_1_on=GuestEntersArea
	event_1_where_1=[BotParcel] {IS} Example 
	event_1_where_2=[BotSim] {IS} ExampleSim 
	event_1_where_3=[avataruuid] {IS_UUID} true
	event_1_where_4=[AvatarSim] {IS} [BotSim] 
	event_1_where_5=[avatarname] {MISSING} lookup 
	event_1_where_6=[AvatarParcel] {IS} [BotParcel]
	event_1_where_7=[avataruuid] {LOCKOUT} false
	event_1_where_8=[avataruuid] {NOT_IN_GROUP} groupUUIDhere
	event_1_action_1=GroupInvite|||groupUUIDhere~#~[avataruuid]~#~everyone
	event_1_action_2=lockout=[avataruuid]+240

 .

	event_2_enabled=true event_2_title=inviter
	event_2_monitor=groupUUIDhere event_2_on=GroupMemberJoins
	event_2_where_1=[groupuuid] {IS} groupUUIDhere
	event_2_action_1=Groupchat|||groupUUIDhere~#~Everyone please welcome [avatarname]


## Example Json event

    {
      "title": "demo1",
      "Enabled": true,
      "On": "GuestEntersArea",
      "Monitor": "None",
      "Where": [
        "[BotParcel] {IS} Example",
		"[BotSim] {IS} ExampleSim",
		"[avataruuid] {IS_UUID} true",
		"[AvatarSim] {IS} [BotSim]",
		"[avatarname] {MISSING} lookup",
		"[AvatarParcel] {IS} [BotParcel]"
      ],
      "Actions": [
        "IM|||[avataruuid]~#~Hello there [avatarname] and welcome to the sim"
      ]
    },