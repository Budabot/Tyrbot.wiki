This section is supposed to work as a guide to how you setup the **Discord module**.
The Discord module enables relaying between AO and one or more Discord servers.

### Prerequisites:
- Must be server owner of the Discord server(s) that you want to relay to/from
- Must be superadmin of the Tyrbot (to alter the bot token)

### Setup a Discord app
1. Go to https://discordapp.com/developers/applications/ and Login with your Discord username/password
2. Click the blue "New Application" button in top-right corner
3. Name your application something (recommended: use the name of your bot char) and click OK/Confirm
4. It should open up a page showing information about the new app you created.  If not, select the app from the list of apps to open it.
5. Select "Bot" from the left-hand navigation, then click "Add Bot".  Discord will warn you that this is not reversible, which is fine.
6. Select "OAuth2" from the left-hand navigation.  Under "Scopes" select "bot".
7. A new "Bot Permissions" area should open underneath. Select "View Channels", "Send Messages", and "Embed Links". If you want the bot to be able to show invites, also select the "Manage Server" permission.
8. Above that you will see a link that looks like this: https://discord.com/api/oauth2/authorize?client_id=0000000000000&permissions=19456&scope=bot Click the "Copy" button.
9. In a new browser window, paste the link into the browser. Select the sever you want to add the bot to from the Dropdown. Only Discord servers that you have the "Managed Server" permission will appear in the list.  Click "Authorize" to confirm.  You should see a message that says "Authorized" if it worked correctly.
10. Back in the Discord Developer Portal, select "Bot" from left-hand navigation. Disable "Public Bot". Enable "Server Members Intent" AND "Message Content Intent". Then click "Save Changes". DO NOT SKIP THIS STEP.
11. At the top of the page, click "Copy" under the token to copy the bot token. Do NOT share the token with anyone.
12. You should now see a new offline bot user in your Discord server for your bot.

### Set Up Tyrbot's Discord Module
1. Ingame, write `/tell <botname> config mod standard.discord`
2. You'll see `Discord bot token: <hidden> (change)` at the top
3. If you click "change", you'll be told how you can change this setting, but for good measure, the command is always: `/tell <botname> config setting discord_bot_token set YOUR_SECRET_BOT_TOKEN_HERE`. This setting will always stay "hidden", as in invisible, so no one can actually read/copy the token. Be aware, a superadmin can query the DB for the bot token, as it is stored as plain text - if you're not the superadmin, make sure you trust the superadmin, as they might be able to take advantage of the bot token. The bot token is the value you copied from step 11 above.
3. After setting the bot token restart your Tyrbot
4. In the logs, you should be able to see the following:

```python
WARNING - discord.client - PyNaCl is not installed, voice will NOT be supported
# you can ignore this, as we do not support any voice-related features anyway

INFO - discord.client - logging in using static token
# bot token was correctly saved before your restart

INFO - discord.gateway - Created websocket connected to wss://gateway.discord.gg?encoding=json&v=6 
# this means an initial connection to the Discord API has been established

INFO - discord.gateway - sent the identify payload to create the websocket 
# this means that the initial handshake and "authentication" was successful

INFO - discord.gateway - Unhandled event PRESENCES_REPLACE
# ignore this 

# By now, we should be connected
```

### Setup relaying to/from AO and the connected Discord bot
After the bot connects to discord, you can do `!discord` to give you the current Discord information.

In order to relay chat between Discord and AO, you need to tell the Discord module which Discord channel you want to use for relay.  To do this, first do `!discord relay`, which should show you a list of all the channels the bot can see. Select the channel you want to use for relaying chat.  The channel will also be the channel that processes commands from Discord.  You can use `!messagehub` to control which channels on the bot receive messages from and send messages to Discord. Note that you need to configure the messages in both directions, otherwise the relay will only be one-way.

### Using bot commands in discord
If you want to be able to use bot commands from Discord, you must first link your Discord user to your AO main character.  From Discord, do `!discord link <your_main_char>` in the channel you selected above, and then follow the instructions. This will allow you to use commands the configured discord channel(s) and in private messages directly to the bot.

- The library used to build the module can be found [here](https://discordpy.readthedocs.io/en/latest/index.html).
- The official Discord API documentation can be found [here](https://discordapp.com/developers/docs/intro).
- The official Discord API server can be joined [here](https://discord.gg/discord-api).