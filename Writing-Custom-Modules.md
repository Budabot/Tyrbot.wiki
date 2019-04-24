Any module you write should go in the `./modules/custom/` folder.  This prevents the modules from conflicting with the defaults modules and also makes it easy to upgrade the bot.

### Example of creating a custom module
- Create a the folder `./modules/custom/my_services/`
- In `./modules/custom/my_services/` create a file called `my_services_controller.py` with the following code:

```
from core.chat_blob import ChatBlob
from core.command_param_types import Character
from core.decorators import instance, command


@instance()
class MyServicesController:
    def inject(self, registry):
        self.bot = registry.get_instance("bot")
        self.text = registry.get_instance("text")
        self.info_controller = registry.get_instance("info_controller")

    @command(command="ad", params=[Character("name")], access_level="admin",
             description="Send my services to a character")
    def ad_cmd(self, request, char):
        if not char.char_id:
            return "Could not find <highlight>%s<end>." % char.name
        else:
            services_info = self.info_controller.get_topic_info("services")
            if not services_info:
                return "Error retrieving services info."

            blob = ChatBlob("services", services_info)
            msg = "Thanks for visiting <myname>. I provide other " + self.text.paginate(blob, 10000, 1)[0]
            self.bot.send_private_message(char.char_id, msg)
```

- Restart the server and the module should work (the command could be called with `/tell bot !ad SomeName`)