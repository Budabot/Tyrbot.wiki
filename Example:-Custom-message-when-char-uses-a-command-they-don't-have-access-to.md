```
from core.command_service import CommandService
from core.decorators import instance


@instance(name="command_service", override=True)
class CustomCommandService(CommandService):
    def inject(self, registry):
        super().inject(registry)

        self.member_controller = registry.get_instance("member_controller")

    def access_denied_response(self, message, sender, cmd_config, reply):
        if not self.member_controller.get_member(sender.char_id):
            reply("You must !register before you can use this bot.")
        else:
            super().access_denied_response(message, sender, cmd_config, reply)
```
If the char is not a member, we return a message telling them how to become a member of this bot.  Otherwise, the default message is displayed.