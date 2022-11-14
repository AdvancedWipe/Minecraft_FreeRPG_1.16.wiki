# User

## General

* `/frpg` or `/frpg skills` Opens FreeRPG GUI
* `/frpg help [page #]` Displays all the information above in game
* `/frpg info` Sends the player a message with a link to this wiki.

**Note**: All commands below open some part of the GUI provided by the plugin. The menu, following commands open, can be opened by clicking on the items in the GUI opened by typing `/frpg`. You may interpret below commands as some kind of shortcut for the user.

## Skill Tree
* `/frpg globalGUI` Opens the global skill tree GUI
* `/frpg skillTreeGUI [skillName]` Manually opens a skill tree GUI

## Stats
* `/frpg statLeaders [skillName] [page #]` Produces list of highest level players in a particular stat
* `/frpg statLookup [playerName]` Shows the user all the searched player's stat levels and server ranks

## Configuration

**Note**: To access the configuration menu, type `/frpg` and select the Restone Dust. This will open the global configuration menu for you.

* `/frpg configurationGUI` Manually opens the configuration GUI

**Note**: To access the configuration menu, type `/frpg` and select a skill and click the Restone Dust. This will open the configuration menu for the skill you selected, here you can enable/disable the skill's ability or perks.

* `/frpg skillConfigGUI [skillName]` Manually opens the skill's configuration GUI

## Toggle

* `/frpg flintToggle` Manually toggles the "flint finder" perk
* `/frpg speedToggle` Manually toggles the "graceful feet" perk
* `/frpg potionToggle` Manually toggles the "potion master" perk
* `/frpg flamePickToggle` Manually toggles the "flame pick" perk
* `/frpg grappleToggle` Manually toggles the "grappling hook" perk
* `/frpg hotRodToggle` Manually toggles the "hot rod" perk
* `/frpg veinMinerToggle` Manually toggles the "vein miner" perk
* `/frpg megaDigToggle` Manually toggles the "mega dig" perk
* `/frpg leafBlowerToggle` Manually toggles the "leaf blower" perk
* `/frpg holyAxeToggle` Manually toggles the "holy axe" perk

<br/><br/>

# Administration

The below commands can only be used by a server operator.

## Experience/ Leveling

* `/frpg expGive [playerName] [skillName] [amount]` Gives any player experience in any skill
* `/frpg setLevel [playerName] [skillName] [newLevel]` Sets the skill level for any skill of a player
* `/frpg statReset [playerName] [skillName]` Resets a skill for a given player (this will not refund any tokens or experience)
* `/frpg setSouls [playerName] [amount]` Sets the amount of souls a player has
* `/frpg setTokens [playerName] [skillName] [skill/passive] [amount]` or `/frpg setTokens [playerName] global [amount]` Sets the amount of tokens a player has in a particular stat
* `/frpg saveStats [playerName]` or `/frpg saveStats` Saves a singular player or all players' stats to their stat file. Will update the leaderboard
* `/frpg setMultiplier [playerName] [multiplier]` Sets the player's personal EXP multiplier (this stacks with perks, the server EXP multiplier, and basically every other multiplier).
* `/frpg addMultiplier [playerName] [decimal]` Changes the player's personal EXP multiplier by some positive or negative decimal (this stacks with perks, the server EXP multiplier, and basically every other multiplier).

## Other

* `/frpg resetCooldown [playerName] [skillName]` Sets a skill's current cooldown to 0 seconds
/frpg enchantItem [level] - tries to enchant an item in your hand with a given enchantment level