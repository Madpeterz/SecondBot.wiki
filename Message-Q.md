Secondbot supports rabbitMQ for the following tasks


- IM
- GroupIM
- Commands
- Notecards

these keep a live socket connection to the rabbit server allowing super fast interaction vs connecting via HTTP

## Json Message Formats
IM: 
```{"UUID":"X","message":"X"}```

Group IM: 
```{"UUID":"X","message":"X"}```

Command:
```{"CommandName":"Say","commandArgs":["0","Hello world"]}```

Notecard:
```{"Name":"X","Subject":"X","Content":"X","UUID":"X"}```


