This is to replace the old broken relay thats currently built into the bot


> CustomRelay_1 = "encode-as-json::true,source-type::discord,source-filter::123451231235@12351312321,target-type::localchat,target-config::4"

> CustomRelay_2 = "encode-as-json::false,source-type::discord,source-filter::123451231235@12351312321,target-type::localchat,target-config::4"

or via the config file
customrelays

>{
>"CustomRelays": [
>	encode-as-json::false,source-type::discord,source-filter::123451231235@12351312321,target-type::chat,target-config::4
>]
}

To config the relay please use the settings below.


    source-type
	    discord
		    source-filter: serverid@serverchannel
	
	    localchat
		    source-filter: talker uuid or "all"

	    avatarim
		    source-filter: avatar uuid or "all"

	    objectim
		    source-filter: object uuid or "all"

	    groupchat
		    source-filter: group uuid or "all"


    target-type
	    discordTTS
		    target-config: serverid@serverchannel
	    discord
		    target-config: serverid@serverchannel
	
	    localchat
		    target-config: channel (default is 0)

	    avatarchat
		    target-config: avatar uuid

	    groupchat
		    target-config: group uuid

        http
            target-config: full url


notes:

discordTTS - acts the same as discord but enables Text to Speech output