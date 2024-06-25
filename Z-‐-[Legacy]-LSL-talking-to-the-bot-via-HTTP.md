Sadly due to the move to amazon cloud you are required to set a static HTTP code to issue
http command via SL the dynamic method should still work for the web UI

### Demo code
    string HTTP_url = ""
    string staticToken = "";
    
    key http_post(string workspace,string command,list getargs, list args,list values,string token)
    {
        string request = "";
        string addon = "";
        integer loop = 0;
        integer total = llGetListLength(values);
        while(loop < total)
        {
            request = ""+request+""+addon+""+llList2String(args,loop)+"="+llList2String(values,loop)+"";
            addon = "&";
            loop++;
        }
        
        string getrequest = "";
        addon = "";
        getargs = [workspace,command] + getargs;
        if(token != "")
        {
            getargs = getargs + [token];
        }
        loop = 0;
        total = llGetListLength(getargs);
        while(loop < total)
        {
            getrequest = ""+getrequest+""+addon+""+llList2String(getargs,loop);
            addon = "/";
            loop++;
        }
        string url_out = HTTP_url+"/"+getrequest;
        llOwnerSay(url_out);
        key httpout = llHTTPRequest(url_out,
            [HTTP_BODY_MAXLENGTH,10000,HTTP_PRAGMA_NO_CACHE,TRUE,HTTP_VERBOSE_THROTTLE,FALSE,HTTP_VERIFY_CERT,FALSE,HTTP_METHOD,"POST",HTTP_MIMETYPE,"text/plain;charset=utf-8"],
            request
        );
        return httpout;
    }
    key http_get(string workspace,string command,list args,string token)
    {
        string request = "";
        string addon = "";
        args = [workspace,command] + args;
        if(token != "")
        {
            args = args + [token];
        }
        integer loop = 0;
        integer total = llGetListLength(args);
        while(loop < total)
        {
            request = ""+request+""+addon+""+llList2String(args,loop);
            addon = "/";
            loop++;
        }
        string url_out = HTTP_url+"/"+request;
        key httpout = llHTTPRequest(url_out,
            [HTTP_BODY_MAXLENGTH,10000,HTTP_PRAGMA_NO_CACHE,TRUE,HTTP_VERBOSE_THROTTLE,FALSE,HTTP_VERIFY_CERT,FALSE,HTTP_METHOD,"GET"],"");
        return httpout;  
    }
    key helloworld = NULL_KEY;
    key teleporttome = NULL_KEY;
    key saycommand = NULL_KEY;
    default
    {
        state_entry()
        {
            helloworld = http_get("core","Hello",[],"");
        }
        http_response(key id,integer status,list meta,string body)
        {
            if(id == helloworld)
            {
                llOwnerSay("helloworld reply: "+body);
                vector pos = llGetPos();
                teleporttome = http_get("movement","Teleport",[llGetRegionName(),(integer)pos.x,(integer)pos.y,(integer)pos.z],staticToken);
            }
            else if(id == teleporttome)
            {
                llOwnerSay("Teleport reply: "+body);
                llSleep(10);
                saycommand = http_post("chat","Say",[0],["message"],["Hello there"],staticToken);
            }
            else if(id == saycommand)
            {
                llOwnerSay("Say reply: "+body);
            }
        }
    }