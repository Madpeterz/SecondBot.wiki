This is to replace the old broken relay thats currently built into the bot

CustomRelay_X
```
           _asJson="true"

           _sourceType="discord"

           _sourceFilter="123451231235@12351312321"

           _targetType="localchat"

           _targetConfig="4"
```

example
```
CustomRelay_1_asJson="false"
CustomRelay_1_sourceType="discord"
CustomRelay_1_sourceFilter="123451231235@12351312321"
CustomRelay_1_targetType="localchat"
CustomRelay_1_targetConfig="4"
```

or via the config file

To config the relay please use the settings below.


    sourceType
	    discord
		    sourceFilter: serverid@serverchannel
	
	    localchat
		    sourceFilter: talker uuid or "all"

	    avatarim
		    sourceFilter: avatar uuid or "all"

	    objectim
		    sourceFilter: object uuid or "all"

	    groupchat
		    sourceFilter: group uuid or "all"


    targetType
	    discordTTS
		    targetConfig: serverid@serverchannel
	    discord
		    targetConfig: serverid@serverchannel
	
	    localchat
		    targetConfig: channel (default is 0)

	    avatarchat
		    targetConfig: avatar uuid

	    groupchat
		    targetConfig: group uuid

        http
            targetConfig: url@|@endpoint
                          - example https://blackatom.live/demo.php@|@endpoint


notes:

discordTTS - acts the same as discord but enables Text to Speech output