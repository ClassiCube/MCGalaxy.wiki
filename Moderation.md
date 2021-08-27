As a staff member or owner of a server, at some point you will have to deal with players who spam, insult others, delete builds, and so on.

A variety of commands are included to assist you in dealing with such players. Listed below are the most common commands:

Note: The commands listed below are only a summary. Type `/help [command]` to see more details

## Command syntax

`[]` means a required argument<br>
`<>` means an optional argument

So for instance, with `/Kick [player] <reason>`, you can either do

1) `/kick test`
2) `/kick test annoying`

*TODO: Move to Commands page instead and link to that*

## Dealing punishment

#### `/Kick [player] <reason>`
Forcefully disconnects the player from the server.

#### `/Ban [player] <reason>`
Kicks the player and then blocks them from ever joining again.

#### `/BanIP [ip/player] <reason>`
Blocks all players from joining from the given IP address.

Note: This does not ban the actual player accounts.

#### `/TempBan [player] [duration] <reason>`
Kicks the player and then blocks them from joining for the next given duration.

#### `/Mute [player] [duration] <reason>`
Prevents the player from speaking for the next given duration.

#### `/Freeze [player] [duration] <reason>`
Prevents the player from moving or changing blocks for the next given duration.

#### `/Warn [player] <reason>`
Shows a public message warning the given player. After 3 warnings the player is automatically kicked.

## Observing players

#### `/Patrol`
Teleports you to the next guest player in need of checking. 

Note: 'In need of checking' means guests that have not been patrolled by any staff member in the last minute.

#### `/Hide`
Enters hidden mode which makes lower ranked players unable to see you.

#### `/Follow [player]`
Enters follow mode which makes you automatically follow all the movements of the player.

## Block modification 

#### `/About`
When you next place or delete a block, the server will list all the changes made by players to that block.

#### `/UndoPlayer [player] [duration]`
Reverts all block changes by the player in the given duration on the current map. 

#### `/UndoArea [player] [duration]`
The same as `/UndoPlayer`, but only reverts changes made within a certain area.

## Player information

#### `/Info [player]`
Outputs details about the player (e.g. blocks deleted, times kicked)

#### `/BanInfo [player]`
Outputs details about the player's last ban and unban 

#### `/Clones [player/ip]`
Lists all players who last joined from the given IP address