### Hello world

    key botUUID = "";
    string secret = "";
    
    // This packs the message in a way the bot will accept
    parseCmd(string cmd,list args,string replytarget)
    {
        string raw = cmd+llDumpList2String(args, "~#~");
        string cooked = llSHA1String(raw+secret);
        string built = cmd+"|||"+llDumpList2String(args, "~#~")+"#|#"+replytarget+"@@@"+cooked;
        llInstantMessage(botUUID, built);
    }
    
    default
    {
        touch_end(integer a)
        {
            parseCmd("say",[0,"hi there: "+llDetectedName(0),"0"]);
        }
    }
