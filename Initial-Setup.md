# Installation
1. Download a copy of the [GitHub repo](https://github.com/Budabot/Tyrbot/archive/master.zip).
1. Unzip the folder to a location of your choice.
1. Run Start.bat(Windows) or Start.sh(Linux). The bot should open a command prompt/terminal window.
1. Proceed through the setup wizard. You will need to provide the following:
   - superadmin character's name  
     - _The character who will manage the bot (most likely your main character)_
   - bot character's account username
   - bot character's account password
   - bot character's name  
     - _The character in game that will respond to commands. If this will be an orgbot, this character will need to already be in the org._
   - database information  
     - _If you do not have a specific reason to use mysql, press enter and the default (sqlite) will be chosen._  
     - MYSQL: provide the username, password, host, port, and name for the database  
     - SQLITE: press enter through all of these prompts.
   - Server information  
     - _For Rubi-Ka, press enter through all 3 of these prompts._  
     - Choose the appropriate dimension 
     - Enter the server host address  
     - Enter the chat server's port
> To run a bot on testlive, set the dimension to '4', the server host to 'chat.dt.funcom.com', and the server port to '7109'.

The bot will then start up and respond to commands ingame via the bot character defined during the setup.