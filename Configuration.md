# config.py
 
This page details each section and value of the config file.

### superadmin
who is the superadmin of the bot  

`superadmin`: The name of the character who will manage the bot
  
### database
what database should the bot use and how should it connect

 - `type`: the type of database the bot will use
 - `username`: username to log in to the database when using mysql
 - `password`: password to log in to the database when using mysql
 - `host`: server address to connect to the database when using mysql
 - `port`: port to connect to the database when using mysql
 - `name`: name of the database when using mysql/database file when using sqlite

### bots
What characters should the bot log in  

 - `username`: username of the bot's account to log in to the chat server/game client
 - `password`: password of the bot's account to log in to the chat server/game client
 - `character`: character to connect to the chat server as
 - `is_main`: defines if the bot is a main bot (org bot or raid bot) or not (used for additional buddylist slots + chat message balancing)
 - `id` **OPTIONAL**: a customized identifier for the bot to be used in logs and console output
 - `web_username` **OPTIONAL**: username to use to log in on https://account.anarchy-online.com for the account to be auto unfrozen, if different than `username`
 - `web_password` **OPTIONAL**: password to use to log in on https://account.anarchy-online.com for the account to be auto unfrozen, if different than `password`
> if `web_username` and `web_password` are not defined, the bot will default to using `username` and `password` to log in and attempt auto unfreezing.

### server
What server to connect to  

 - `dimension`: dimension used to query PoRK for character info
 - `host`: address of chat server to connect to
 - `port`: port of chat server to connect to

### features
Additional feature flags that must be enabled or disabled here.  

 - `text_formatting_v2`: alternate text formatting implementation (not recommended)
 - `use_tower_api`: enable/disable public API for tracking tower wars
 - `force_large_messages_from_slaves`: messages that must be sent as multiple pages will be sent from slave bots to avoid being throttled by chat server
 - `ignore_failed_bots_on_login`: continue with login even if some of the bots fail, as long as the first bot in the config logs in successfully
 - `auto_unfreeze_accounts`: attempt to auto unfreeze accounts
> If a bot is on a child/sub account, ensure `web_username` and `web_password` of the parent account are defined.  
> If a different password is used for the game than the account page, ensure at least `web_password` is defined.  
> If the same username and password is used for both the web and game, only `username` and `password` are required

***
# default Config_template.py
The most up to date config template is [here](conf/config.py).