
### Level data
* `levels/${level}.lvl`
<br>Level blocks, physics actions and zone properties
* `levels/level properties/${level}.properties`
<br>Properties and options for level
* `blockdefs/lvl_${level}.json`
<br>Properties defined by from /levelblock command
* `blockprops/_${level}.txt`
<br>Properties from "/blockprops level" command
* `extra/bots/${level}.json`
<br>Bots on this level (links to BotAI scripts)

<br>

* `text/lockdown.txt`
<br>List of levels that are under /lockdown (Players cannot /goto)
* `text/autoload.txt`
<br>List of levels to load on startup

<br>

* `blockdb/${level}.cbdb`
<br>Block changes recorded for level
* `levels/${level}.lvl.backup` `levels/prev/${level}.lvl.prev`
<br>Copies of the main level file.
* `levels/backups/${level}/${BkpID}/`
<br>Numbered backup of levels
> * `${level}.lvl`
> <br>Backup of levels/${level}.lvl
> * `map.properties`
> <br>Backup of levels/level properties/${level}.properties
> * `blockdefs.json`
> <br>Backup of blockdefs/lvl_${level}.json
> <br>Does not include blockdefs/lvl_${level}.json
> * `blockprops.txt`
> <br>Backup of blockprops/_${level}.txt
> <br>Does not include blockprops/default.txt
> * `bots.json`
> <br>Backup of extra/bots/${level}.json

### Deleted levels
* `levels/deleted/${level}${seq}.lvl`
<br>Only has Blocks, Zones and physics actions. Eg: no blockdefs.

### Multi level data
* `bots/${botiaName}`
<br>BotAI scripts
* `properties/block.properties`
<br>Ranks allowed to modify different blocks
* `blockdefs/global.json`
<br>Additions to blockdefs/lvl_${level}.json for all levels.
* `blockdefs/global.json.bak`
<br>Copy of blockdefs/global.json
* `blockprops/default.txt`
<br>Additions to blockprops/_${level}.txt for all levels.

### MCGalaxy.db
* `Players`
<br>player details: ip, blocks changed, deaths, login data.
<br>Name colour and title.
<br>Money field -- cf. Economy table.
* `Portals{$level}`
<br>portal blocks on a level -- where they go
* `Messages{$level}`
<br>message blocks on a level -- what they say.
* `Opstats`
<br>Log of OP actions
* `Economy`
<br>Player Bank and fines.

### Server data
* `properties/server.properties`
<br>Major server properties and some subsystem settings (IRC, Logging,
<br>colours, bad words, spam limits, level defaults)
* `logs/${iso_date}.txt`
<br>Main log files
* `properties/ranks.properties`
<br>Properties for each rank, including rank names and limits
* `ranks/banned-ip.txt`
<br>List of IP addresses which are banned
* `text/badwords.txt`
<br>Words to be replaced by ****

<br>

* `text/welcome.txt`
<br>Text printed after user login.
* `text/messages.txt`
<br>List of text lines printed for periodic server announcments (random)
* `text/customcolors.txt`
<br>Text definition lines for the TextColors CPE extension.

<br>

* `text/aliases.txt`
<br>Additional lines which give different names to existing commands.
<br>Beware, /cmdset on an alias changes underlying commands.
* `properties/command.properties`
<br>Ranks allowed to run various commands (/cmdset)
* `properties/ExtraCommandPermissions.properties`
<br>Ranks allowed to run subportions of cmds (/cmdset extra permission)

### Data for and about users
* `extra/passwords/${user}.pwd`
<br>Passwords for /pass
* `extra/reported/${user}.txt`
<br>Users that have been /report'ed, contents is text, reporter and date.
* `extra/savecopy/${user}/${copysavename}.cpb`
<br>Named copy buffers.
* `ranks/ignore/${user}.txt`
<br>Who and what the user is ignoring.

<br>

* `extra/reach.txt`
<br>List of users and their "reach" values.
* `extra/skins.txt`
<br>List of users and their skin names or URLs
* `extra/models.txt`
<br>List of users and their current /model
* `extra/modelscales.txt`
<br>List of users with Oversized and mismatched model scales.
* `extra/rotations.txt`
<br>List of users with Model rotations
* `extra/invalidids.txt`
<br>List of users who have faked ids (id is based on line no in file)

<br>

* `ranks/${rankid}_rank.txt`
<br>List of users who are ranked ${rankid}, including bans
* `ranks/agreed.txt`
<br>List of users who have typed /agree
* `ranks/whitelist.txt`
<br>List of users who can connect to "use-whitelist=true" server.
* `ranks/frozen.txt`
<br>List of users who are frozen
* `ranks/hidden.txt`
<br>List of users who are hidden
* `ranks/muted.txt`
<br>List of users who are muted
* `ranks/IRC_Controllers.txt`
<br>List of users who can control the IRC link

<br>

* `text/vip.txt`
<br>List of users who can still join a full server
* `text/emotelist.txt`
<br>List of users that don't want to use emotes (/emote)
* `text/tempbans.txt`
<br>List of users who have a temp ban including timestamps.
* `text/tempranks.txt`
<br>List of users who have a temp rank change including timestamps.

<br>

* `text/rankinfo.txt`
<br>Log of changes of user ranks
* `text/bans.txt`
<br>Log of user bans
* `text/unbans.txt`
<br>Log of user unbans
* `text/notes.txt`
<br>Log of user warnings and similar

### Command Data
* `extra/text/help.txt`
<br>Help text for a bare /help
* `text/oprules.txt`
<br>Text for /oprules command
* `text/rules.txt`
<br>Text for /rules command
* `text/faq.txt`
<br>Text for /faq command
* `text/news.txt`
<br>Text for /news command

<br>

* `text/custom$s.txt`
<br>Fixed strings to translate from $token's.

* `text/8ball.txt`
<br>List of responses for /8ball
* `text/eatmessages.txt`
<br>List of items for the /eat command

* `extra/palettes/${palname}.pal`
<br>Palette files for /imgprint command
* `extra/import/${filename}.bmp`
<br>Images for /imgprint

### System data
* `properties/cpe.properties`
<br>Flags to disable indvidual CPE extensions.
* `properties/authservices.properties`
<br>List of authentication services and their name affixes.
* `text/cmdautoload.txt`
<br>List of command DLLs to load on startup
* `text/externalurl.txt`
<br>Public "play" URL downloaded from authentication service.

<br>

* `plugins/${plugin}.cs`  `plugins/${plugin}.dll`
<br>C# code for /plugin, with the compiled DLL

### Other files

* `properties/economy.properties`
* `text/awardsList.txt`
* `text/playerAwards.txt`
* `text/infectmessages.txt`
* `text/irccmdblacklist.txt`
* `properties/discordbot.properties`
* `text/discord/controllers.txt`
* `text/discord/replacements.txt`
