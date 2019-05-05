These are general instructions on how to use docker and docker-compose to run one or more Tyrbots on a linux host.  The instructions for running on Windows should be similar.

1. Install docker. `sudo apt-get install docker`.  Verify that docker and docker-compose are installed with `docker --version` and `docker-compose --version`
1. Create a "bots" directory.  I created mine in my home directory: `mkdir ~/bots`
1. Clone copies of Tyrbot into sub-directories of "bots" for each Tyrbot that you want to run: `cd ~/bots && git clone https://github.com/Budabot/Tyrbot.git bot1`.  Choose an appropriate name for the bot and bot directory (in the example I used "bot1" as the name).
1. In `~/bots` create a file called `docker-compose.yaml` and create one entry for each bot you intend to run (see the example below): 
1. For each bot, make sure dev.sh is executable: `chmod +x ~/bots/bot1/dev.sh`
1. From the "bots" directory, start the bots: `docker-compose up -d`

```
file: docker-compose.yaml
-----

services:
	bot1:
		build: ./bot1/.
		network_mode: bridge
		volumes:
			- /home/<your_username>/bots/bot1:/app
		restart: unless-stopped

	bot2:
		build: ./bot2/.
		network_mode: bridge
		volumes:
			- /home/<your_username>/bots/bot2:/app
		restart: unless-stopped
```


