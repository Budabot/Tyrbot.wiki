The bot has the ability to automatically unfreeze bot characters.  This is enabled by default for new bots.  To make sure it's enabled for your bot, open your `conf/config.py` file, find the `features` section, and make sure that `auto_unfreeze_accounts` is set to `True`.

```json
"features": {
    "text_formatting_v2": False,
    "use_tower_api": True,
    "force_large_messages_from_slaves": True,
    "ignore_failed_bots_on_login": False,
    "auto_unfreeze_accounts": True,
}
```

By default, the bot will use the username and password defined in the `conf/config.py` to log into `register.funcom.com` to unfreeze the bot account.  This should work for most cases.

If you have configured a account/web password that is different than the game password, you can set the `web_password` field in the bot config:
```json
{
    "username": "game_username",
    "password": "game_password",
    "character": "Botcharacter",
    "is_main": True,
    "web_password": "web_password"
}
```

If your bot account is on a linked account, you can set the `web_username` field in the bot config.  This will tell the bot to switch to the sub-account first before unfreezing.

```json
{
    "username": "game_username",
    "password": "game_password",
    "character": "Botcharacter",
    "is_main": True,
    "web_username": "web_username"
}
```

You can also use the `web_username` and `web_password` fields together if needed.

Note that you will need to add these fields to each bot in the config that they apply to.  Using the `web_username` and `web_password` fields require version 1.3-28-g24de71ee or later.