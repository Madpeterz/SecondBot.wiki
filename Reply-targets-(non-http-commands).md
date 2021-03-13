All commands not requested via the http interface now support the smart reply targets
system seen in some of the older commands.

just add `#|#` followed by where you would want the reply to go

* a positive channel from 0 [local chat] up.
* a http URL
* or a avatar UUID

for example

`GetParcelDesc#|#0`

could return something like

`{"reply":"A happy little parcel in the sea\n\n/*Windlight Sky: \"Anime - 3PM\" RegionOverride*/","status":true}`