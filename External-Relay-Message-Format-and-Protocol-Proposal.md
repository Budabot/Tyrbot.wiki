# Introduction
This page discusses a proposal for linking multiple bots together.  In this case, linking means relaying chat messages and also sharing online lists, but could be extended for other things such as sharing alt lists, news, etc.

# Goals
* The message format should be usable across many different mediums, including but not limited to private group chat, tell chat, websockets, and AMQP. Some mediums may require splitting a message into multiple pieces due to a single message being too large.  The splitting, ordering, and recombining of those messages are left as implementation details of the respective mediums.
* The message format should support encryption, such that messages can be passed securely through public mediums.  Any encryption mechanism should be supported across a wide variety of programming languages.
* The message format should be extensible so that new message types can be added as needed.

# Message Types
### message
The `message` type is used for relaying chat messages. All implementations should support this message.
```
{
  "type": "message",
  "sender": {
    "char_id": 0,
    "name": ""
  },
  "channel": "",
  "message": ""
}
```

### logon
```
{
  "type": "logon",
  "sender": {
    "char_id": 0,
    "name": ""
  },
  "channel": ""
}
```

### logoff
```
{
  "type": "logoff",
  "sender": {
    "char_id": 0,
    "name": ""
  },
  "channel": ""
}
```

### online_list
```
{
  "type": "online_list",
  "channels": [
    {
      "name":
      "members": [
        "sender": {
          "char_id": 0,
          "name": ""
        },
        ...
      ]
    },
    ...
  ]
}
```

### online_list_request
```
{
  "type": "online_list_request"
}
```


