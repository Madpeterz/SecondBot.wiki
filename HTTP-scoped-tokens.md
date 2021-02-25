Scoped tokens allow you to hardcode access to the HTTP interface (if enabled)
and set more detailed control over what areas can be accessed
plus no need to give the full http 

> Security_WebUIKey 

You get set these tokens up by file or Environment Variables.
##### File

> {   
> "ScopedTokens": [
>     "t:[10charcode],ws:core,ws:group",
>     "t:[10charcode],cm:chat/localchathistory",   
>     ]
>   }


##### Environment Variables
|Name  |  Value|
|--|--|
| ScopedToken1 |  "t:[10charcode],ws:core,ws:group" |
| ScopedToken2 |  "t:[10charcode],cg:chat" |
| ScopedToken3 |  "t:[10charcode],cm:chat/LocalChatHistory" |


###  HTTP scoped tokens (info)
---

    command [cm] "example: `cm:chat/LocalChatHistory`
        "a single command, formated as cm:[workspace]/[commandname]"
    
    workspaces [ws] "example: ws: core, ws: group"
        "all commands under a workspace"

        "known workspaces"
        animation
        avatars
        chat
        core
        dialogs
        estate
        friends
        group
        home
        im
        info
        inventory
        movement
        notecard
        parcel
        self
        streamadmin
        +ALL
    
    commandgroups [cg] "example: `cg:chat`"
        chat
            chat/IM
            chat/LocalChatHistory
            chat/Say
            group/Groupchat
            group/GetGroupList
            group/GroupchatListAllUnreadGroups
            im/getimchat
            im/chatwindows
            im/haveunreadims
            im/listwithunread

        giver
            inventory/SendItem
            inventory/SendFolder
            inventory/InventoryFolders
            inventory/InventoryContents

        movement
            movement/AutoPilot
            movement/AutoPilotStop
            movement/Fly
            movement/RequestTeleport
            movement/RotateTo
            movement/RotateToFace
            movement/RotateToFaceVector
            movement/SendTeleportLure
            movement/Teleport