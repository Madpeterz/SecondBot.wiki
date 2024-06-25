the bot now supports taking in commands in IM as a json object

- Command Only
```
{
  "cmd": "GoHome"
}
```

- Command + Args array
```
{
  "cmd": "IM",
  "args": [
    "avatar",
    "message"
  ]
}
```

- Command + Args array + Signing [Used by scripts]
```
{
  "cmd": "IM",
  "args": [
    "avatar",
    "message"
  ],
  "signing": "sha1Bit"
}
```

- Command + Args array + reply target
```
{
  "cmd": "IM",
  "args": [
    "avatar",
    "message"
  ],
  "reply": "channel number, avatar, HTTP URL"
}
```

- Command + Args array + reply target + Signing [Used by scripts]
```
{
  "cmd": "IM",
  "args": [
    "avatar",
    "message"
  ],
  "reply": "channel number, avatar, HTTP URL",
  "signing": "sha1Bit"
}
```