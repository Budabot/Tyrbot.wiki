When you first start Tyrbot, it will start the setup wizard which asks you questions on how to configure the bot.

The **username** and **password** is the username and password for your AO account.

The **character** is the name of the character the bot will run as.  This character needs to already be created.  If this is going to be an org bot, you should have also invited the character to your org.  If you want tower information, you need to promote the character to at least Squad Commander, or equivalent.

The **superadmin** is the name of the character who will manage the bot.  Enter your main character here.

The database is where the bot will store the data.  If you don't know what to put here, just press _&lt;Enter&gt;_ for database **type**, **username**, **password**, **host**, and **name** and it will just use the defaults.

**Server** is the AO server to connect to.  If you are connecting to RK5, you can press _&lt;Enter&gt;_ to use the defaults.

If you are connecting to RK6 (RK2019) you will enter `6` for the **dimension** and `7106` for the **port**.  The host can stay the same so just press _&lt;Enter&gt;_ to use the default for **host**.

### AO Chat Proxy
If you are connecting using the AO Chat Proxy, you should enter `localhost` for the **host** and `9993` for the **port**, assuming that you are running the proxy locally on port 9993. If you have already gone through the setup wizard, you can set these values in the `conf/config.hjson` file, under the **server** section.

After that the bot should start.  If you mess up or want to go through the setup wizard again, simply delete the "conf/config.hjson" file and then run the bot again.