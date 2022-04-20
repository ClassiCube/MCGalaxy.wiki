## Introduction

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

**Note: Do not share the bot token with anyone else**

---

#### Read permissions

At some point in the future, Discord will prevent bots from reading the contents of messages sent from Discord unless Message Content Intent permission has been enabled in their bot account settings

To enable Message Content Intent in bot account settings:
1. Go to the [Developer Portal](https://discord.com/developers/applications)
2. Click on the bot in the My Applications list
3. Click `SETTINGS -> Bot` in left pane
4. Ensure that `MESSAGE CONTENT INTENT` is enabled
![image](https://user-images.githubusercontent.com/6509348/164329858-5308235a-9365-419b-8a71-fcc0b021e7a7.png)
5. Save Changes

---

#### GUI

Go to *Settings* -> *IRC*, then tick `Enable Discord integration` and paste the bot token into `Bot token`

![image](https://user-images.githubusercontent.com/6509348/119198926-822d4900-bacd-11eb-977b-8ba219de1f64.png)

#### CLI

Open *properties/discordbot.properties* in a text editor, then set `enabled` to *true* and paste the bot token for `token`

![image](https://user-images.githubusercontent.com/6509348/119199551-a2a9d300-bace-11eb-9ac8-6af40cc4253c.png)

## General channels
You can specify one or more Discord channels to treat as general channels
* Anyone can type `.who` to see a list of online players
* All general in-game chat will be sent to these channels
* Any messages sent to these channels will appear in-game

Right click the channel, then click `Copy ID`

![image](https://user-images.githubusercontent.com/6509348/119209541-80be4980-baea-11eb-8307-d33ee9963c87.png)

---

#### GUI

Paste the channel ID into `Channel ID` (Use a comma to separate channel IDs)

![image](https://user-images.githubusercontent.com/6509348/119209399-bdd60c00-bae9-11eb-8f91-cc0ebc9a2702.png)

![image](https://user-images.githubusercontent.com/6509348/119209586-c4b14e80-baea-11eb-8c29-1096f2813c4f.png)

#### CLI

Open *properties/discordbot.properties* in a text editor, then paste the channel ID into `channel-ids`

![image](https://user-images.githubusercontent.com/6509348/119209649-296ca900-baeb-11eb-968c-a81cdce0ce23.png)

![image](https://user-images.githubusercontent.com/6509348/119209677-4608e100-baeb-11eb-972d-21f75cbf2141.png)

## Operator channels
You can specify one or more Discord channels to treat as operator channels
* Anyone can type `.who` to see a list of online players
* All staff-only chat (e.g. /opchat) will be sent to these channels
* Any messages sent to these channels will be appear in-game as /opchat messages 

Right click the channel, then click `Copy ID`

---

#### GUI

Paste the channel ID into `OpChannel ID` (Use a comma to separate channel IDs)

![image](https://user-images.githubusercontent.com/6509348/119210143-1e674800-baee-11eb-95b2-d3159ad33262.png)

![image](https://user-images.githubusercontent.com/6509348/119210152-317a1800-baee-11eb-86bd-d1693345f6e7.png)


#### CLI

Open *properties/discordbot.properties* in a text editor, then paste the channel ID into `op-channel-ids`

![image](https://user-images.githubusercontent.com/6509348/119209763-e19a5180-baeb-11eb-906e-56cf791e82eb.png)

![image](https://user-images.githubusercontent.com/6509348/119209810-3211af00-baec-11eb-81c3-b6e88e5d6759.png)

## Controller users
You can allow certain users to execute in-game commands from Discord

To add a controller user:
1. Right click the user on Discord and then click `Copy ID`

![image](https://user-images.githubusercontent.com/6509348/119210015-6a65bd00-baed-11eb-8c06-a56305e22536.png)

2. In-game type `/DiscordControllers add [user id]`

Controller users can execute in-game commands from Discord by either
1. Typing `.x [command] [arguments]` on a General or Operator channel

![image](https://user-images.githubusercontent.com/6509348/119210447-75b9e800-baef-11eb-94b3-7dc5c3cd856b.png)

2. DMing the bot account `[command] [arguments]`

![image](https://user-images.githubusercontent.com/6509348/119210351-0b08ac80-baef-11eb-9a39-003962a5ee9b.png)

# This page is still a draft - remaining work

## Adjusting messages
replacements.txt stuff

## Advanced stuff 
Extra options available by editing properties/discordbot.properties in a text editor

### Misc options

### Presence options