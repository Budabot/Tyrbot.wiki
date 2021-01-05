# Introduction
This page is a proposal for linking multiple bots together.  In this case, linking means relaying chat messages and also sharing online lists, but could be extended for other things such as sharing alt lists, news, etc.

# Goals
* The message format should be usable across many different mediums, including but not limited to private group chat, tell chat, websockets, and AMQP. Some mediums may require splitting a message into multiple pieces due to a single message being too large.  The splitting, ordering, and recombining of those messages are left as implementation details of the respective mediums.
* The message format should support encryption, such that messages can be passed securely through public mediums.  Any encryption mechanism should be supported across a wide variety of programming languages.
* The message format should be extensible so that new message types can be added as needed.
* Relay should be accomplished without sharing access to the same database. Put another way, this should work equally well when bots who are part of the relay are each hosted on a separate server.

# Message Types
### message
The `message` type is used for relaying chat messages.
```
{
    "type": "message",
    "user": {
        "id": 0,                          // optional, but recommended
        "name": "Tyrence"
    },
    "source": {
        "name": "Friends With Benefits",  // for raid bots, could be bot name instead of org name
        "label": "FWB",                   // optional, when not present, use name as label
        "channel": "Guest",               // optional
        "type": "org|priv|discord|...",
        "server": "5|6"                   // optional if source is not an ao channel
    },
    "message": "Hi guys"
}
```

### user_status
```
{
    "type": "user_status",
    "status":  "online|offline",
    "user": {
        "id": 0,
        "name": "Tyrence"
    },
    "source": {}
}
```

### online_list
The response includes the full list of online members for this bot. Any bot who receives this message should erase the list of members they currently have for this bot's channel and use the incoming list instead.
```
{
    "type": "online_list",
    "online": [
        {
            "source": {
                "name": "Friends With Benefits",  // for raid bots, could be bot name instead of org name
                "label": "FWB",                   // optional, when not present, use name as label
                "channel": "Guest",               // optional
                "type": "org|priv",
                "server": "5|6"                   // optional if source is not an ao channel
            }
            "users": [
                {
                    "id": 0,
                    "name": "Tyrence"
                },
                ...
            ]
        },
        ....
    ]
}
```


### online_list_request
An `online_list_request` message is sent when the bot would like the other bots of the relay to send a full online list. Any bot who receives this message should immediately send an `online_list` message. This would most commonly be sent when a bot first joins the relay, but could be sent at any time.
```
{
    "type": "online_list_request"
}
```

# TODO
* ~~maybe `sender` should be renamed to something else~~ `sender` renamed to `user`
* ~~perhaps `logon` and `logoff` should be merged into `online_list`~~ now `user_status`
* ~~right now, `sender` only has `name` and `char_id`, but it could include a full char_info listing~~
* ~~`channel` could be expanded to be an object, with both a `name` and an `id` field, to support the channel being renamed upstream. converting it to an object might be a good idea anyway, to make parsing easier, given it already being an object in the `online_list` message.~~
* ~~another improvement with `channel` would be to add a way to distinguish between the several different chat channels of a bot: org channel, priv channel, possibly a discord channel, and possibly others as well. one solution could be to make `channel` an object and add a `sub_channel` field or similar~~
* ~~there is a chance for a broadcast storm if all bots happen to join around the same time.~~ I don't think there is a good solution for this given the low severity of the problem.
* ~~`user.type` seems redundant give that type is really a property of the source as much as the user. if `source.type` is "org" or "priv" it implies that `user.type` is ao, and any other value implies something else.~~ `user.type` has been removed
* ~~how to handle linking bots between different dimensions (eg. rk5 and rk2019)? if we handle it, we should indicate it in the `source`, rather than the `user`~~ added `source.server` to handle linking bots between different servers


# Implementation Thoughts
* The encryption that is currently implemented in Tyrbot may not be compatible with PHP. I believe the encryption is using AES, which should be widely compatible, however, the way it uses a password to generate an encryption key may not be.  It is also currently hard-coding "tyrbot" as the salt which should probably be changed. see: https://github.com/Budabot/Tyrbot/blob/b16eccb040ab2d175b95e81e62b2e8506cc26745/modules/standard/relay/websocket_relay_controller.py#L52-L59
* This should be easily usable in private group and tell relays. I would anticipate a new command to handle the new format (`!gcrnew` is presented solely as an example, not as a recommendation). However, there is a question of message length, as wrapping these messages in a JSON object will increase the size. The chat server employs a message length on ChatBlobs, but I am not sure if the same limits apply to string messages.  If it does, the tell relay and private group relay implementations would need to handle message splitting and combining, and some coordination would need to happen to ensure that the implementations are compatible across bots. A basic first impl could be to just truncate the messages, since this may not come up very often.
* Old implementations of relays using `!gcr` could be coerced to use the new format. The `sender` and `channel` could be parsed out. Alternatively, a more basic implementation could set the `channel` and `sender` as null, and just post the message as it, with no extra processing/formatting.  Implementations would need to handle null values for both fields if we wanted to support this. This should notably decrease the complexity of the code base for relay features, while still allowing support for both old and new formats.
* `source.name` should be the org name if the bot is an org bot, or the bot name otherwise
* when bot is an org bot, `source.channel` should be blank when referencing the org channel, and "Guest" when referencing the private channel, all other channels should have an appropriate value. this allows for <blank> to mean "the main channel".
* when bot is not an org bot, `source.channel` should be blank when referencing the private channel, and all other channels should have an appropriate channel. this allows for <blank> to mean "the main channel".
* given the "always on" nature of discord, it does not seem beneficial to include discord users when sending `online_list` or `user_status` messages. whether other users outside of AO should be included is TBD.
* the `user` object for the `message` type should not be set when relaying a system message or a message from the bot itself

