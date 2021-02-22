```
from core.command_service import CommandService
from core.decorators import instance
from core.private_channel_service import PrivateChannelService


@instance(name="command_service", override=True)
class CustomCommandService(CommandService):
    def process_command(self, message: str, channel: str, char_id, reply, conn):
        if channel == PrivateChannelService.PRIVATE_CHANNEL_COMMAND:
            return
        else:
            super().process_command(message, channel, char_id, reply, conn)
```
If the channel is the private channel, we simply return.  Otherwise, we call the parent's version of process_command() and proceed as normal.

Here we override the existing `command_service` with a custom version.  `override=True` is tells the bot that this is intentional, to prevent accidental name clashes.  We extend the existing CommandService since we only want to change the `process_command()` method, rather then implement a entirely new class.