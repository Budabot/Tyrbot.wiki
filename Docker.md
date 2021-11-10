# Running with Docker
1. Make sure you have the latest version: `docker pull bigwheels16/tyrbot:latest`
1. Run the bot: `docker run -it --restart=always -v /path/on/host/data:/app/data -e TYRBOT_BOTS_1_USERNAME=username -e "TYRBOT_BOTS_1_PASSWORD=password" -e TYRBOT_BOTS_1_CHARACTER=bot_character -e TYRBOT_BOTS_1_IS-MAIN=true -e TYRBOT_SUPERADMIN=your_character bigwheels16/tyrbot:latest`

If you prefer to run the bot in the background, you can use the `-d` flag instead of the `-it` flags.

### Versions
Currently, all changes to `master` branched are pushed to `bigwheels16/tyrbot:latest`. If and when we do an official release, we will also include a tagged image with that version.

### Configuration
There are two ways to configure the bot. You can either specify ENV vars or you can mount a config file. You cannot use both together as the bot will ignore the config file if it detects any ENV vars that start with "TYRBOT_".

All ENV vars should start with "TYRBOT_", be in all capital letters, and use underscore (`_`) to denote a sub category in the config (ex: TYRBOT_DATABASE_TYPE=sqlite).  For config values that use an underscore in the name, you should use a dash in the ENV var.  For config values that expect an array, you should use a number to indicate that.  Example:
```
TYRBOT_MODULE-PATHS_1="modules/core"
TYRBOT_MODULE-PATHS_2="modules/standard"
TYRBOT_MODULE-PATHS_3="modules/custom"

TYRBOT_BOTS_1_USERNAME=username
TYRBOT_BOTS_1_PASSWORD=password
TYRBOT_BOTS_1_CHARACTER=botchar
TYRBOT_BOTS_1_IS-MAIN=true
```

### Volumes
Here are common mounts you may want to include
* `-v /path/on/host/data:/app/data` for saving user data (strongly encouraged)
* `-v /path/on/host/logs:/app/logs` for capturing logs
* `-v /path/on/host/conf:/app/conf` for specifying a config file or overriding logging configuration

If you do not specify a mount for `/app/data` and you are using SQLite, you are at risk of losing any data stored in your database.

### Permissions
The image is set to run as User with uid 1000. If you encounter permission issues for volumes you've mounted, adding write permissions for user uid 1000 to those volumes should fix that issue. If you cannot do that, you can also add the `--user root` option to the `docker run` command, but this is less secure.

### Building your own image
To build your own image, simply check out a copy of Tyrbot and then run (assuming you are in the root of the Tyrbot directory):

`docker build -t tyrbot-custom .`

By default the Dockerfile uses Python 3.9.1 to build and run Tyrbot. You can override this by setting the `PYTHON_VERSION` build arg.

Example: `docker build --build-arg "PYTHON_VERSION=3.6.6" -t tyrbot .`

We have tested `3.6.6`, `3.7.9`, `3.8.7`, and `3.9.1`. The bot will start with all versions, but it has known issues with `3.8.7`.  We recommend using `3.9.1`, the default.

# Running with Docker-Compose
see: https://github.com/Budabot/Tyrbot/wiki/Running-Tyrbot-with-Docker-Compose

# Running with Kubernetes
see: https://github.com/Budabot/Tyrbot/tree/master/docs/k8s