# About the Websocket Relay

The websocket relay uses websockets to connect multiple bots through a websocket server. Right now this relay method is only compatible with other Tyrbots. If you need to link non-Tyrbot bots, you should consider the `alliance` module in `modules/extra`.

The websocket relay will relay chat channels as well as commands and command output.  It will also sync online lists. You can use `!messagehub` to control which channels messages are relayed to and from.

# How to setup the Websocket Relay
The Tyrbot project hosts a public websocket server that anyone can use. The source code is here (https://github.com/Budabot/websocket-relay-server) in case you want to host your own server.

The `websocket_relay_server_address` setting controls which websocket server and relay to use. By default it will connect to `wss://relay.jkbff.com/subscribe/relay`. The `relay` at the end indicates the name of the relay to use. `relay` is the one that we use for testing and you are free to join it and say hello. `echo` is a special relay that will relay the bot with itself. This can be used for testing.

These steps will need to be performed on all bots that are part of the relay.

1. Configure the websocket relay address. Remember that the last parameter in the URL is the relay name which can be anything.  You should choose a relay name that is specific to you.  Example: `!config setting websocket_relay_server_address set wss://relay.jkbff.com/subscribe/my-org-name`
1. Enable the relay. `!config setting websocket_relay_enabled set true`
3. Configure the bot channels that you would like include relay messages from. Typically you will want to link the websocket_relay with the org and private channels. You will need to make sure they are configured in both directions.
These four commands are typically what you want:
```
!messagehub subscribe org_channel websocket_relay
!messagehub subscribe private_channel websocket_relay
!messagehub subscribe websocket_relay org_channel
!messagehub subscribe websocket_relay private_channel
```
You can also use !messagehub to view and configure other channels.

That's it! Your bots should now be connected via websocket relay with synced online lists.