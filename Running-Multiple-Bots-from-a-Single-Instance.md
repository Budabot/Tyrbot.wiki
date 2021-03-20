Tyrbot 0.7 can now support connecting to the chat server multiple times with multiple different bot chars from a single Tyrbot instance.

The config for Tyrbot 0.7 has also been changed so that it now supports defining multiple bots.  There are two different types of bots that can be declared:  Main bots and non-main bots.

# Main Bots
Main bots will function as a normal bot, will accept tell messages, will handle an org if the bot belongs to an org, and so forth.  Each main bot should belong to a different org.  Chat will automatically be relayed between bots main bots and alts will be shared, online list will be shared, and many other functions of the bot will be shared where applicable.  This is recommended for orgs that have a main org + sister/farm orgs.

```
  "bots": [
    {
      "username": "username",
      "password": "password",
      "character": "Orgbot1",
      "is_main": True
    },
    {
      "username": "username",
      "password": "password",
      "character": "Orgbot2",
      "is_main": True
    }
  ],
```

# Non-Main Bots
Non-main bots extend the buddy list for orgs that have more than 1k members. They take the place of running the an external AOChatProxy.
```
  "bots": [
    {
      "username": "username",
      "password": "password",
      "character": "Orgbot1",
      "is_main": True
    },
    {
      "username": "username",
      "password": "password",
      "character": "Slavebot1",
      "is_main": False
    },
    {
      "username": "username",
      "password": "password",
      "character": "Slavebot2",
      "is_main": False
    }
  ],
```

Note that the first bot must be a main bot.  Also not that you CAN have both multiple main bots and multiple non-main bots at the same time.

The setup wizard does not support defining multiple bots, so you will need to manually edit the config file in order to take advantage of either of these features (./conf/config.py).