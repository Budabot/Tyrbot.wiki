These are general instructions on how to use docker and docker-compose to run one or more Tyrbots on a linux host.  The instructions for running on Windows follow, below.
 
Linux:
1. Install docker. `sudo apt-get install docker`.  Verify that docker and docker-compose are installed with `docker --version` and `docker-compose --version`
1. Create a "bots" directory.  I created mine in my home directory: `mkdir ~/bots`
1. Create subdirectories in "bots" for each Tyrbot that you want to run: `cd ~/bots && mkdir bot1`.
1. In each bot subdirectory, create a "logs" subdirectory and a "data" subdirectory: `cd bot1 && mkdir data && mkdir logs`
1. In `~/bots` create a file called `docker-compose.yaml` and create one entry for each bot you intend to run (see the example below): 
1. From the "bots" directory, start the bots: `docker-compose up -d`

```
Example file: docker-compose.yaml
-----

version: '3.7'
services:
    bot1:
        image: bigwheels16/tyrbot:latest
        volumes:
            - /home/<your_username>/bots/bot1/data:/app/data
            - /home/<your_username>/bots/bot1/logs:/app/logs
        environment:
            - TYRBOT_BOTS_1_USERNAME=username
            - TYRBOT_BOTS_1_PASSWORD=password
            - TYRBOT_BOTS_1_CHARACTER=bot_character
            - TYRBOT_BOTS_1_IS-MAIN=true
            - TYRBOT_SUPERADMIN=your_character
        restart: unless-stopped

    bot2:
        image: bigwheels16/tyrbot:latest
        volumes:
            - /home/<your_username>/bots/bot2/data:/app/data
            - /home/<your_username>/bots/bot2/logs:/app/logs
        environment:
            - TYRBOT_BOTS_1_USERNAME=username
            - TYRBOT_BOTS_1_PASSWORD=password
            - TYRBOT_BOTS_1_CHARACTER=bot_character
            - TYRBOT_BOTS_1_IS-MAIN=true
            - TYRBOT_SUPERADMIN=your_character
        restart: unless-stopped
```

Windows:

These instructions originate within the Windows 10 Pro environment. Docker has additional requirements if you're running Windows Home edition. Check the Docker website for installation instructions and requirements that more closely mirror your OS environment.

1. [Install Docker Desktop for Windows](https://hub.docker.com/search?type=edition&offering=community&operating_system=windows).
** Note that Docker will require Hyper-V to be enabled. You may need to enable this feature in your system's BIOS settings before installation. You may receive some unusual or cryptic database connection errors if this is not done before building and running Tyrbot.

2. Verify that Docker is installed and running correctly by opening a cmd window and issuing the following commands: 
`docker --version` and `docker-compose --version`
You should see something like this as a result:
Docker version 19.03.8, build afacb8b
docker-compose version 1.25.5, build 8a1c60f6

3. Create a root folder for your bot(s). Inside that folder, create subfolders for each of the bots you plan to operate. If you have only one bot, it still doesn't hurt to create a subfolder to organize your Tyrbot installation. Make a note of this location as you will need it when creating the Docker .yaml file needed to build and run the bot.
Example: C:\games\bots with subfolders C:\games\bots\Alphabot, C:\games\bots\Betabot, ....

4. Unzip a copy of Tyrbot into one of your subfolders. Note that the bot's distribution zip file contains a Tyrbot-master folder and then a subfolder with Tyrbot files and other subfolders. Navigate into the distribution subfolder (i.e. into Tyrbot-master) and copy all files and folders into your own Tyrbot subfolder (created in step 3).
Example: Unzip to c:\games\bots\Alphabot\ and not c:\games\bots\Alphabot\Tyrbot-master\

5. Create a docker-compose.yaml file in your bots' home folder. You can use notepad or similar text/code editor.
Example: C:\games\bots\docker-compose.yaml
The format of the .yaml file is specific. If you create it by cutting and pasting from this wiki, you may need to replace tabs with spaces. The indentation of lines matters. You may need to change the version number (on line 1) to match your specific installation. The example below uses two spaces for each indentation level.

```
Example file: docker-compose.yaml
-----

version: '3.7'
services:
  Alphabot:
    build: .\Alphabot\.
    volumes:
      - c:\games\bots\Alphabot:/app
    restart: unless-stopped

  Betabot:
    build: .\Betabot\.
    volumes:
      - c:\games\bots\Betabot:/app
    restart: unless-stopped
```

6. Build the bot using a cmd window in your bots' home folder using the following command:
```
docker-compose up -d
```
Example: 
```
cmd /x
cd c:\games\bots
docker-compose up -d
```

** Docker Desktop should be running before you build the bot. You should see an icon in the Windows task tray. If you right click the icon and select Dashboard, you'll be able to see and control the bot container within Docker.

** When setting up the bot for the first time, you'll be asked for AO account information as well as database connection parameters. If you are using MySQL instead of SQLite, and MySQL is running on the host, when entering the hostname, you must use the local IP address of your Windows host, rather than `localhost` or `127.0.0.1`.
Example: `192.168.0.10` (use ipconfig within a cmd shell to determine which address applies to your installation)



