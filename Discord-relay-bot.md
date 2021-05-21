# This page is still a draft

MCGalaxy includes a built-in Discord relay bot which allows you to:
* Send in-game chat to Discord
* Send Discord chat to in-game
* Run in-game commands from Discord

This guide will explain how to setup and configure the Discord relay bot

Note: You should enable **Developer Mode** in *User Settings* -> *App Settings* - you'll need this later
![image](https://user-images.githubusercontent.com/6509348/119200540-74c58e00-bad0-11eb-9dde-ed1b7c67d7b5.png)

## Setting up a bot account

1. Create a bot account in [Developer Portal](https://discord.com/developers/applications)
2. Invite the bot account to the guild/server
3. Copy the bot account's token

See [here](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) for a more detailed guide

---

**GUI**

Go to *Settings* -> *IRC*, then tick `Enable Discord integration` and paste the bot token into `Bot token`

![image](https://user-images.githubusercontent.com/6509348/119198926-822d4900-bacd-11eb-977b-8ba219de1f64.png)

**CLI**

Open *properties/discordbot.properties* in a text editor, then set `enabled` to *true* and paste the bot token for `token`

![image](https://user-images.githubusercontent.com/6509348/119199551-a2a9d300-bace-11eb-9ac8-6af40cc4253c.png)

## General channels

General text messages [todo explain more]

* Anyone can type `.who` to see a list of online players
* All general in-game chat will be sent to this channel
* Any messages sent to this channel will appear in-game
[todo explain more]

## Operator channels
You can optionally specify channels as opchannels -

* Anyone can type `.who` to see a list of online players
* All staff-only chat (e.g. /opchat) will be sent to this channel
* Any messages sent to this channel will be appear in-game as /opchat messages 
[todo explain more]

## Controllers
You can optionally allow certain users to execute commands from Discord

1. Copy User ID by right clicking their name (todo screenshot)
2. /DiscordControllers add [user id]
3. Then you can type .x [command] [command arguments] or DM bot directly (todo example)

## Advanced stuff 
??? replacements, banned commands, who knows