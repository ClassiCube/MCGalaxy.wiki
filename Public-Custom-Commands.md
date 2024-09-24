#  ClassiCube Team / Official
- ## Features
  - ### [CmdAnnounce](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdAnnounce.cs)
    - Shows text in the middle of the screen.
  - ### [CmdBestMaps](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdBestMaps.cs)
    - Teleports to a randomly curated map. Often used for displaying the most impressive maps on the server.
  - ### [CmdBottom](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdBottom.cs)
    - /top, but sorts in ascending order.
  - ### [CmdChevify](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdChevify.cs)
    - Turns your map into a funky ~~abomination~~ masterpiece.
  - ### [CmdExportDat](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdExportDat.cs)
    - Saves a level as a .dat file.
  - ### [CmdFakeGive](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdFakeGive.cs)
    - A troll command to falsely tell players they have received money.
  - ### [CmdImpersonate](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdImpersonate.cs)
    - Fake a chat message as if it came from another player.
  - ### [CmdImportICraft](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdImportICraft.cs)
    - Imports an ICraft level.
  - ### [CmdImportPRSchematic](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdImportPRSchematic.cs)
    - Imports a .schematic level using the Puissant Royale blocks.
  - ### [CmdListRankLevels](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdListRankLevels.cs)
    - Shows a list of levels with perbuild/pervisit matching a specified rank. 
  - ### [CmdMapHack](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdMapHack.cs)
    - Allows you to bypass -hax on your own `/os` maps. (or ranks >= the extra permission)
  - ### [CmdMapsBy](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdMapsBy.cs)
    - Lists all maps created by the given user.
  - ### [CmdPreset](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdPreset.cs)
    - Easier access for /os env preset that also allows people with build access to change.
  - ### [CmdQuote](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdQuote.cs)
    - Add and view quotes from players.
  - ### [CmdReward](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdReward.cs)
    - Used primarily in message blocks to give rewards to players.
  - ### [CmdTempBlock](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdTempBlock.cs)
    - Creates a client-side block. (only the given player sees the block change)
  - ### [CmdZoneInfo](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/features/CmdZoneInfo.cs)
    - Shows some information of a specified zone as well as visually highlighting it in-game.
<br>![Preview](https://i.imgur.com/GaNbigf.png)
- ## Utilities
  - ### [CmdAdventure](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdAdventure.cs)
    - Easily toggle /map buildable and /map deletable in one command.
  - ### [CmdBiggestTables](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdBiggestTables.cs)
    - Lists database tables with the most rows. Unlikely to be useful except for debugging.
  - ### [CmdCopyServerMap](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdCopyServerMap.cs)
    - Copies a map from another server located on the same computer.
  - ### [CmdFileManager](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdFileManager.cs)
    >**!!! Use at own risk! !!!**<br>
    >CAN BE USED TO DELETE SERVER FILES

    - Allows players to modify files without file access. Useful for trusted admins needing remote file access.<br>**Please only allow this command to be used by players you trust as it has huge security risks.**
  - ### [CmdFixTP](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdFixTP.cs)
    - Replaces all map textures with a newly-specified one. Useful for mass-fixing levels with broken textures.
  - ### [CmdGBInsert](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdGBInsert.cs)
    - Reorders a global block's position in the inventory.
  - ### [CmdLevelMemEstimate](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdLevelMemEstimate.cs)
    - Estimates how much memory is being used by all currently loaded levels.
  - ### [CmdMoveEverything](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdMoveEverything.cs)
    - Moves all bots/MBs/portals in a map. Useful for moving builds.
  - ### [CmdPruneDB](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdPruneDB.cs)
    >**!!! Use at own risk! !!!**<br>
    >CAN BE USED TO PERMANENTLY DELETE BLOCK DB CHANGES BY A PLAYER

    - Removes a player's entries from a level's BlockDB.
  - ### [CmdRemove](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdRemove.cs)
    >**!!! Use at own risk! !!!**<br>
    >CAN BE USED TO DELETE ANY PLAYER'S INFORMATION

    - Removes a player from the database.
  - ### [CmdRemoveTable](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdRemoveTable.cs)
    >**!!! Use at own risk! !!!**<br>
    >CAN BE USED TO DELETE ALL PLAYER INFORMATION OR TABLES IN THE DATABASE !!!

    - Removes a table from the database.
  - ### [CmdSetSoftwareName](https://github.com/ClassiCube/MCGalaxy-Plugins/blob/master/commands/utilities/CmdSetSoftwareName.cs)
    - Sets the name of the software shown in `/sinfo` and the server list.
- # Not Awesome 2 / Goodly
  - ### [Cmdadventure](https://github.com/NotAwesome2/Commands/blob/main/Cmdadventure.cs)
    - Instantly toggles buildable and deletable, to turn your map into an \"adventure\" map with unbreakable blocks.
  - ### [Cmdboost](https://github.com/NotAwesome2/Commands/blob/main/Cmdboost.cs)
    - Allows you to boost the player's velocity in a given direction
  - ### [Cmdreplacevars](https://github.com/NotAwesome2/Commands/blob/main/Cmdreplacevars.cs)
    - Replaces a specified block type and its stairs, slabs, etc, with another block type and its stairs, slabs, etc.
- # MCCH / Panda
  - ### [CmdBanAll](https://github.com/brycemthompson/McClassic-ClassiCube-Plugins-Cmds/blob/main/MCGalaxy/Commands/CmdBanAll.cs)
    - Originally banned all online players from the server - Modified for meme usage here :)
  - ### [CmdBetaMute](https://github.com/brycemthompson/McClassic-ClassiCube-Plugins-Cmds/blob/main/MCGalaxy/Commands/CmdBetaMute.cs)
    - Workaround command to mute-kick betacraft users to enforce a working mute.
  - ### [CmdKiss](https://github.com/brycemthompson/McClassic-ClassiCube-Plugins-Cmds/blob/main/MCGalaxy/Commands/CmdKiss.cs)
    - A command that permits users to "kiss" a provided target user with random messages.
  - ### [CmdVoteBan](https://github.com/brycemthompson/McClassic-ClassiCube-Plugins-Cmds/blob/main/MCGalaxy/Commands/CmdVoteBan.cs)
    - A command forked and rewritten from MCDzienny so that players can start a vote to remove a player from the game for 1 hour.
  - ### [CmdVoteKick](https://github.com/brycemthompson/McClassic-ClassiCube-Plugins-Cmds/blob/main/MCGalaxy/Commands/CmdVoteKick.cs)
    - A command forked and rewritten from MCDzienny so that players can start a vote to remove a player from the game.
- # VeryUnfinishedServer / icanttellyou
  - ### [CmdDecide](https://github.com/forkiesassds/veryuninfishedserver-plugins-and-cmds/blob/master/CmdDecide.cs)
    - Command for deciding on things, originally came from The Build, but this version has different wording.