# ENV config for the bot

### Basic
- env keyword: basic_

| Value | Type | Default | Notes |
|--|--|--|--|
| Username | String | Firstname Lastname| Last name is optional if Resident
| Password | String | passwordHere| yep
| LoginURI | String | secondlife | other grids need this as a url
| LogCommands| Bool | true | output commands from Commands service into console
| DefaultHoverHeight| Float | 0.1 | how high does the bot hover off the ground


### DataStore
- env keyword: datastore_

| Value | Type | Default | Notes |
|--|--|--|--|
| AutoCleanAvatars| Bool| True | Should it forget about avatars its not seen/used after some time
| AvatarsCleanAfterMins| Int| 10| How long to wait before forgeting and avatar
| LocalChatHistoryLimit| Int| 150| How many entrys to keep in localchat history
| GroupChatHistoryLimitPerGroup| Int| 50| How many entrys to keep per group chat
| ImChatHistoryLimit| Int |50 | How many entrys to keep per IM chat window
| PrefetchInventory | Bool | True | Should the bot preload the inventory contents
| PrefetchInventoryDepth | Int | 2 | How far into the inventory should it preload
| PrefetchAvatarDisplaynames | Bool | True | Should it try and auto fetch display names for avatars
| PrefetchGroupMembers | Bool | False | Should it auto load group membership
| PrefetchGroupRoles | Bool | False | Shoud it auto load group roles
| PrefetchEstateBanlist | Bool | True | Shoud it also load estate banlists
| AutoCleanKeyValueStore | Bool | True | Shoud it auto clean the KeyValue pair store
| CleanKeyValueStoreAfterMins | Int | 10 | How long should it keep a entry from when it was last accessed
| CommandHistoryLimit | Int | 30 | How many commands should it keep in the history
| HideStatusOutput | Bool | False | Hide this service from the status output system

### Events
- env keyword: events_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | False | Enable the Homebound service
| GroupMemberJoins| Bool | True | Enable the trigger when someone joins a group we are in
| GroupMemberLeaves| Bool | True | Enable the trigger when someone leaves a group we are in
| GroupMemberEventsGroupUUID | String | Zero UUID| The group UUID to watch
| GuestEntersArea| Bool | True | Enable the trigger when someone enters the Parcel+Sim we are watching
| GuestLeavesArea| Bool | True | Enable the trigger when someone leaves the Parcel+Sim we are watching
| GuestTrackingSimname| String | example | What sim they need to be in to trigger guest enter/leave events
| GuestTrackingParcelname| String | example | What parcel do they need to be in as well
| SimAlertMessage| Bool| True | Enable the trigger when we get a service status message (Normaly region restarts)
| StatusMessage| Bool| True | Enable the trigger when the bots status message updates
| MoneyEvent| Bool| True | Enable the trigger when the bots funds update
| ChangeSim| Bool| True | Enable the trigger when the bots changes sim
| ChangeParcel| Bool| True | Enable the trigger when the bots changes parcel
| OutputChannel| Int| -1 | a chat channel to output events to
| OutputIMuuid| String| Zero UUID | an avatar UUID to IM output events to
| OutputHttpURL| String| NA | a http url to send events to
| OutputSecret| String| NA | a secret to sign the event so we know its from the bot and not a fake
| HideStatusOutput | Bool | False | Hide this service from the status output system



### Http
- env keyword: http_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | False | Enable the HTTP service so the bot can take commands via HTTP
| DisableCommandValidation | Bool | False | Skip command interface hashing validation checks
| HideStatusOutput | Bool | False | Hide this service from the status output system

### Commands
- env keyword: commands_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | True | Enable the commands service
| AllowFundsCommands | Bool | False | Allow commands that move money from the bot
| AllowIMcontrol | Bool | True | Allow commands via IM to control the bot
| SharedSecret| String | ThisIsMySecret| a salt to use when sending signed commands to the bot
| EnableMasterControls | Bool | True | Should it accept commands from the master without signing
| ObjectMasterOptout | Bool | False | Should it accept commands owned by objects as if they are from the owner themselfs without signing
| MastersCSV | String | Madpeter Zond | A comma split list of avatars to treat as master
| CheckDotNames | Bool | False | should master names be checked in the dot format as well? eg "madpeter.zond" as well as "Madpeter Zond"
| EnforceTimeWindow | Bool | False | Should the bot force unixtime on signed commands to stop replay attacks
| TimeWindowSecs | Int | 35 | How long should commands be treated as vaild for (larger windows help stop commands failing due to poor clock sync but increase attack time period)
| AllowServiceControl | Bool | False | Allow commands to control bot services (including config) [excludes commands service]
| CommandHistoryLogResults | Bool | False | Also log the results from the command, if false results are replaced with a empty string
| HideStatusOutput | Bool | False | Hide this service from the status output system


### Discord
- env keyword: discord_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | False | Enable the Discord service
| ServerID | Int| 0| the server id to use as the command and control 
| ClientToken | String | tokenPlzKThanks | the discord client token used to login
| AllowDiscordCommands | Bool | False | Allow commands to control Discord
| InteractionEnabled | Bool | False | Send events from discord to a custom target
| InteractionCommandName | String | Go | What a message has to start with to trigger the interaction
| InteractionHttpTarget | String | https://localhost/interaction.php | where should it send the event if HTTP (to disable set to anything without http at the start)
| InteractionChannelNumber | Int | -1 | What discord text chat channel should the bot be listening to for this
| ClearChatOnConnect | Bool | True | Should the bot clear non command channels on start
| hideChatterName | Bool | False | Should the bot not use the persons name from discord in the chat (example SecondBot: Madpeter: Hello)
| HideStatusOutput | Bool | False | Hide this service from the status output system

### Interaction
- env keyword: interaction_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | True | Enable the Interaction service
| AcceptTeleports | Bool | True | Should the bot process Teleport request (includes lures)
| AcceptGroupInvites | Bool | True | Should the bot process group invite requests
| AcceptInventory | Bool | True | Should the bot process inventory transfer requests (to the bot)
| AcceptFriendRequests | Bool | True | Should the bot process friend requests
| FriendRequestLevel | String | Owner | What level is needed to accept a friend request [Owner,Anyone]
| InventoryTransferLevel | String | Owner | What level is needed to accept inventory requests [Owner,Friends,Anyone]
| GroupInviteLevel| String | Owner | What level is needed to accept group invite requests [Owner,Friends,Anyone]
| TeleportRequestLevel | String | Owner | What level is needed to accept teleport requests [Owner,Friends,Anyone]
| EnableJsonOutputEvents | Bool | False | Create a json output for events triggered
| JsonOutputEventsTarget | String | none | where to send the event to http url, avatar UUID, chat channel
| EnableDebug | Bool | False | Send debug info to bot console - good for working out what you did wrong
| HideStatusOutput | Bool | False | Hide this service from the status output system

### Homebound
- env keyword: homebound_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | False | Enable the Homebound service
| HomeSimSlUrl| String | Viserion/46/163/23| Where should it try to be at all times
| BackupSimSLUrl| String | Sandbox%20Decorus/128/128/27| Where should it be if unable to be at home sim
| ReturnToHomeSimAfterMins | Int | 1 | How long to wait before trying to go back to the home sim
| AtHomeSeekLocation| Bool| True | If in the home sim should it try to get to the X,Y,Z
| AtBackupSeekLocation | Bool | True | if in the backup sim should it try to get to the X,Y,Z
| AtHomeAutoSitUuid| String | Zero UUID | The UUID of a object to try and auto sit on if in the home sim
| HideStatusOutput | Bool | False | Hide this service from the status output system

### Dialog
- env keyword: dialogrelay_

| Value | Type | Default | Notes |
|--|--|--|--|
| RelayChannel | Int | -1 | What chat channel should the bot output dialog events to
| RelayAvatar| String|Zero UUID | What avatar should the bot output dialog events to
| RelayObjectOwnerOnly| String |Zero UUID | What owner of the object should the bot filter for
| RelayHttpurl| String | - | What http url should the bot output dialog events to
| HideStatusOutput | Bool | False | Hide this service from the status output system

### Custom Commands
- env keyword: customcommands_

| Value | Type | Default | Notes |
|--|--|--|--|
| count | Int | 1 | How many commands are there?
| [X]_trigger | String | exitplease | What is the command we are creating where 
| [X]_args | Int | 0 | How many arguments does this command need
| [X]_steps | Int | 1 | How many steps does this command have
| [X_]commands[_Y] | String | Command and args| What should this step do? 
| HideStatusOutput | Bool | False | Hide this service from the status output system

> [X] is a number starting at 1 and can be repeated multiple times example 2_trigger and 3_trigger
> [Y] is a number for the step in the chain example _2


### Relay
- env keyword: relay_
> This service has 2 config modes [Normal or Short]

> Normal config

| Value | Type | Default | Notes |
|--|--|--|--|
| count | Int | 1 | How many relays are there
| HideStatusOutput | Bool | False | Hide this service from the status output system
| UseShortEncoder | Bool | False | set to True to use the shorter encoding option
| [X]_enabled | Bool | True | Enable the [X] Relay
| [X]_source_type | Text | pick 1 from: avatar,object,localchat,group,discord | Controls what triggers this relay
| [X]_source_option | Text | selected filter | see source filters below
| [X]_target_type | Text | pick 1 from: avatar,localchat,group,http,discord,rabbit | Controls were the message is sent to
| [X]_target_option | Text | selected option | see target options below
| [X]_extended | Bool | use the extended json reply | you might want it I dont know.

> Short config

note while in short config the enabled option defaults to true, to disable it you will need to remove
the entry

| Value | Type | Default | Notes |
|--|--|--|--|
| count | Int | 1 | How many relays are there
| HideStatusOutput | Bool | False | Hide this service from the status output system
| UseShortEncoder | Bool | True | set to Fakse to use the long encoding option
| [X]_RelayConfig | Text | sType::localchat{}sFilter::system{}tType::avatar{}tConfig::UUID here | sType::[source type]{}sFilter::[source option]{}tType::[target type]{}tConfig::[target option]



#### Source filters

- source type: avatar
> Avatar IM messages
- Filter options: UUID of avatar

- source type: object
> Object IM messages
- Filter options: UUID of object

- source type: localchat
> localchat messages
- Filter options: avatar,object,system,ownersay or UUID of source

- source type: group
> Group IM messages
- Filter options: groupname, groupuuid

- source type: discord
> Chat messages on a discord text channel
- filter options: channelid, chatterid

#### target options

- target type: avatar
> The UUID to send the IM to

- target type: localchat
> the channel number to talk on (Must be positive or zero)

- target type: group
> the group UUID to send the message to

- target type: discord
> serverid|channelid to send the message to

- target type: rabbit
> the Q to send the message to

- target type: http
> the URL to send a post request to
post fields
```
token: a SHA1 hash cooked as follows:  "[unixtime]RelayService[botuuid][message][secret]"
replace [XXX] with the value 

unixtime: the unixtime this post request was created

method: Relay
action: Service
botname: the name of the bot
event: the message
```


### OnEvents
- env keyword: onevent_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | False | Enables OnEvents service
| HideStatusOutput | Bool | False | Hide this service from the status output system
| DebugMe | Bool | False | makes the on events system log more to console
| WaitSecsToStart | Int | 10 | Makes the bot wait X secs before enabling events
| Count | Int | 0 | How many events are there to load
| Event[X]Enabled | Bool | False | Should we try and load this on event
| Event[X]Source  | Text | ... | What source should trigger this event
| Event[X]Monitor | Text | ... | What preevent filter do we use
| Event[X]ActionCount | Int | 0 | How many actions does this event take
| Event[X]WhereCount | Int | 0 | How many in event where values do we check are true
| Event[X]ActionCount | Int | 0 | How many actions does this event take
| Event[X]Where[Y] | string |  | What are we checking for
| Event[X]Action[Y] | string |  | What are we doing on this step

> [X] is a number starting at 1 and can be repeated multiple times example 2_trigger and 3_trigger
> [Y] is a number for the step in the chain example _2

### RLV
- env keyword: rlv_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | Bool | False | Enables RLV object commands (Disables homebound service)
| HideStatusOutput | Bool | False | Hide this service from the status output system

### ChatGPT
- env keyword: chatgpt_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled | bool | False | Enables the chatGPT service
| FakeTypeDelay | bool | True | Plays a typing animation for local chat replys and adds a delay to replys of messages
| CustomName | string | <!FIRSTNAME!> | changes the bots name by default is uses the secondlife firstname
| ApiKey | string | none | The API key to access chat GPT service
| OrganizationId | string | none | the org ID (required for new style access) otherwise use none
| AllowImReplys | bool | False | Should the bot respond via chat GPT to IMs
| ImReplyFriendsOnly | bool | True | for IM do they have to be on the friends list for the bot
| ImReplyRateLimiter | int | 3 | How long to wait before reacting to a new IM message (1 to 10) in secs
| AllowGroupReplys | bool | False | Should the bot respond via chat GPTto group chat
| GroupReplyForGroup | string | none | The group the bot will resond to with GPT(must be a uuid)
| GroupReplyRateLimiter | int | 3 | How long to wait before reacting to a new group message (1 to 10) in secs
| LocalchatReply | bool | False | Should the bot respond vit chat GPT to local chat from avatars
| LocalchatRateLimiter | int | 3 | How long to wait before responding to a new local chat message
| UseModel | string | gpt-3.5-turbo | see [Chat GPT help docs](https://github.com/Madpeterz/SecondBot/wiki/ChatGPT-&-Others)
| ChatHistoryMessages | int | 5 | range from 3 to 10, How many messages to keep in the history for processing replys (bigger costs more but helps the bot know whats going on)
| ChatPrompt | string | respond as if you are a horse that knows its going to the glue factory and you are upset about this fact | How the bot should act
| ChatHistoryTimeout | int | 15 | How long to keep chat in history for replys used by AI (in mins) 
| Provider | string | openai | What provider to use for the AI see [Chat GPT help docs](https://github.com/Madpeterz/SecondBot/wiki/ChatGPT-&-Others)
| UseRedis | Bool | false | On startup fill the bots messages from redis, and then push updates to it aswell, helps the bot not forget when restarted
| RedisSource | string | 127.0.0.1:6379 | the ip and port to connect to for redis
| RedisPrefix | string | sbot | The prefix to add for data stored in redis, you should change this for each bot so they dont see each others messages and get weird
| RedisLocalchat | bool | false | disables the in bot memory ChatHistoryMessages for local chat, and does calls to redis for history
| RedisGroupchat | bool | false | disables the in bot memory ChatHistoryMessages for group chats, and does calls to redis for history
| RedisImchat | bool | true | disables the in bot memory ChatHistoryMessages for Im chats, and does calls to redis for the history
| RedisMaxageMins | int | 120 | the max age of a message to be kept for older messages are dropped and redis will auto cleanup as well
| RedisCountLocal | int | 60 | the max number of messages from local chat to store in redis
| RedisCountGroup | int | 60 | the max number of messages from each group chat to store in redis
| RedisCountIm | int | 60 | the max number of message from each im chat to store in redis
| ShowDebug | Bool | false | Show error messages in console for chat AI

### Smtp
- env keyword: smtp_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled| Bool | False | allow the bot to access the smtp service
| AllowEmailAsReplyTarget | Bool | False | allows the bot send replys to emails via smart reply
| AllowCommandSendMail | Bool | False | allows the bot to send emails via commands
| UseAllowedRecivers | Bool | False | if true forces the to address to match a entry in the CSV
| AllowedReciversCSV | String | none | how high does the bot hover off the ground
| AllowSendAlertStatus | Bool | False | allow the bot to send alert message to the SendAlertsAndLoginsTo email
| AllowSendLoginNotice | Bool | False | allow the bot to send login messages to the SendAlertsAndLoginsTo email
| MailReplyAddress | String | me@myemail.tld | the email address that should show as the reply to address
| Port | Int | 587 | the port for the smtp server
| Host | String | smtp.mail.example | the smtp host
| useSSL | Bool | False | use SSL for the smtp client (not supported on all hosts)
| User | String | me@email.addr.tld | the username for the smtp auth
| Token | String | none | the auth token (maybe password) for the smtp auth (if none auth is skipped)
| SendAlertsAndLoginsTo | String | me@somewhere.tld | the email address to send alerts and login messages to
| HideStatusOutput | Bool | False | show updates in the status page

### Rabbit
- env keyword: rabbit_

| Value | Type | Default | Notes |
|--|--|--|--|
| Enabled| Bool | False | Should we even try and use this
| HideStatusOutput | Bool | False | show updates in the status page
| HostIP | String | 127.0.0.1 | what is the IP for the rabbitMQ server
| HostPort | Int | 5672 | what port number is it one
| HostUsername | String | guest | what username can we connect with
| HostPassword | String | guest | what password do we use
| NotecardQueue| String | notecards | What is the name of the Q for notecards
| NotecardQueue| String | notecards | What is the name of the Q for notecards
| ImQueue | String | ims | What is the name of the Q for instant messages
| CommandQueue | String | commands | What is the name of the Q for commands
| GroupImQueue | String | groupims | What is the name of the Q for group chat messagess
| LogDebug | Bool | false | Should debug logging be enabled (good if your setting it up)
