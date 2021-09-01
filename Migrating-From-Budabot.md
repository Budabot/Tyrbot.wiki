There is an `extras/migrate` module to migrate data from a Budabot database to a Tyrbot database, although it does require some technical knowledge to use.

There are several steps you must follow to use this module:

1. Copy the `./modules/extras/migrate` folder to `./modules/custom/migrate`
1. Edit the `migrate_controller.py` file:
1. On line 29, set the name of the bot character you are migrating from (if different). You may leave this blank if you are going to run the new primary bot on the same bot character that the old bot ran on.
1. On line 33, set the org_id if you are intending on migrating any org-specific data. You may leave this as `0` if you are going to run the new primary bot in the same org that the old bot ran in.
1. On lines 40 and 41, uncomment ONE of those lines depending on whether the Budabot database is SQLite or MySQL. Fill in the appropriate connection info for the one you choose to uncomment. When using SQLite on Windows, it is recommended to use forward slashes in the path (ex: `C:/bots/mybot/data/budabot.db`).
1. Start the bot and make sure that there are no errors in the console.
1. You can now start to migrate the data. To see a list of migration commands, use `!help budabot`. You must run these commands from the superadmin.

The migration commands are idempotent so running them multiple times will not hurt anything. However, it is recommended that the migration commands be used on a new bot since it might delete existing records as part of the migration.

Once you have finished migrating all the records that you want to migrate, you should restart the bot and verify the data migrated successfully. It is also recommended to delete `./modules/custom/migrate` folder so that the migration cannot be run accidentally later.