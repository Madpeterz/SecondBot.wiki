Secondbot supports rabbitMQ for the following tasks


- IM
- GroupIM
- Commands
- Notecards

these keep a live socket connection to the rabbit server allowing super fast interaction vs connecting via HTTP

## Json Message Formats
IM: 
```{"UUID":"X","Message":"X"}```

Group IM: 
```{"UUID":"X","Message":"X"}```

Command:
```{"CommandName":"Say","CommandArgs":["0","Hello world"]}```

Notecard:
```{"Name":"X","Subject":"X","Content":"X","UUID":"X"}```


