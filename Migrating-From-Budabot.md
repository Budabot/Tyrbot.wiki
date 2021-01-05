There is a `migrate_from_budabot.py` script to help migrate to Tyrbot from Budabot, although it does require some technical knowledge to use.

There are several steps you must follow to use this script:

1. Start Tyrbot at least once until it has successfully come online and verify that it works correctly, then shut it down. You should only run this script on a new Tyrbot as it can overwrite existing values.
1. If you are using SQLite with Budabot, you should copy the `budabot.db` to the `data/` directory in the new Tyrbot. This is not strictly necessary but will make it easier.
1. Open the `migrate_from_budabot.py` file and make the following edits:
1. On line 15 enter the name of the character that the bot will run as
1. Un-comment line 19 if your Budabot was using SQLite or line 20 if it was using MySQL (NOT both)
1. Un-comment line 24 if your Tyrbot is using SQLite or line 25 if it is using MySQL (NOT both)
1. Edit the lines you un-commented so that the SQLite or MySQL connection information is correct, and then save the file (remember to save your changes!)
1. Run the migration script: `python migrate_from_budabot.py`
1. Address any errors that come up and re-run the script as necessary.
1. Once the script has finished successfully, start Tyrbot to verify it everything still works and that it migrated the data successfully.
1. Delete the `budabot.db` file copied in step 1 if applicable, and re-comment lines 19, 20, 24, and 25 to prevent the script from being run accidentally.

Currently, this script will attempt to migrate these tables:
* admin
* ban_list
* alts
* members (autoinvite)
* name_history
* news
* notes
* cloak_status (city)
* org_activity
* org_member (lastseen)
* player
* quote

