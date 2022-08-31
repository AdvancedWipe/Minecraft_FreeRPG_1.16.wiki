# FreeRPG Wiki

## Player Features

  * Intuitive experience gain
  * 3 different token types to be invested in each skill tree
  * Tree Feller as an ability
  * Fishing system completely reworked, with many new drops
  * A grappling hook perk
  * New potion recipes, such as Haste and Resistance
  * Leaves drop table expanded
  * Custom crafting recipes for mob eggs
  * Custom crafting recipes for tipped arrows, without requiring dragon's breath
  * Ability to check horse stats
  * Much more detailed in the [information page](https://docs.google.com/document/d/1R1nfpqAswGoeWlEdi_hxcUUXmTNOelmtrxxpOGZyoUo/edit) (redirect to docs.google.com)
 
## Admin Features

  * Experience curve control
  * Complete experience drop control
  * Ability to tweak player token gain
  * Ability to modify drop items and rates
  * Permissions for earning exp, using abilities, and every command
  * Ability to set level caps
  * Ability to control custom recipes inputs and outputs
  * Ability to control the custom potions effect, duration, ingredient, and color

## Config, Permissions & Usage

  * For the permissions check the plugin.yml file in this repository.
  * Commands 

      ```
      GUI COMMANDS:
      /frpg or /frpg skills - Opens skills GUI
      /frpg globalGUI - manually opens the global skill tree GUI
      /frpg skillTreeGUI [skillName] - manually opens a skill tree GUI
      /frpg configurationGUI - manually opens the configuration GUI
      /frpg skillConfigGUI [skillName] - manually opens the a skill's configuration GUI

      EXPERIENCE/LEVELING COMMANDS:
      /frpg expGive [playerName] [skillName] [amount] - gives any player experience in any skill
      /frpg setLevel [playerName] [skillName] [newLevel] - sets the skill level for any skill of a player
      /frpg statReset [playerName] [skillName] - resets a skill for a given player (this will not refund any tokens or experience)
      /frpg setSouls [playerName] [amount] - Sets the amount of souls a player has
      /frpg setTokens [playerName] [skillName] [skill/passive] [amount] OR
      /frpg setTokens [playerName] global [amount] - sets the amount of tokens a player has in a particular stat
      /frpg saveStats [playerName] OR /frpg saveStats - saves a singular player or all players' stats to their stat file. Will update the leaderboard
      /frpg setMultiplier [playerName] [multiplier] - Sets the player's personal EXP multiplier (this stacks with perks, the server EXP multiplier, and basically every other multiplier).
      /frpg addMultiplier [playerName] [decimal] - Changes the player's personal EXP multiplier by some positive or negative decimal (this stacks with perks, the server EXP multiplier, and basically every other multiplier).

      TOGGLE COMMANDS:
      /frpg flintToggle - manually toggles the "flint finder" perk
      /frpg speedToggle - manually toggles the "graceful feet" perk
      /frpg potionToggle - manually toggles the "potion master" perk
      /frpg flamePickToggle - manually toggles the "flame pick" perk
      /frpg grappleToggle - manually toggles the "grappling hook" perk
      /frpg hotRodToggle - manually toggles the "hot rod" perk
      /frpg veinMinerToggle - manually toggles the "vein miner" perk
      /frpg megaDigToggle - manually toggles the "mega dig" perk
      /frpg leafBlowerToggle - manually toggles the "leaf blower" perk
      /frpg holyAxeToggle- manually toggles the "holy axe" perk

      OTHER COMMANDS:
      /frpg statLeaders [skillName] [page #] - produces list of highest level players in a particular stat
      /frpg enchantItem [level] - tries to enchant an item in your hand with a given enchantment level
      /frpg help [page #] - displays all the information above in game
      /frpg info - sends the player a message with a link to a google doc that outlines every skill and general mechanics
      /frpg resetCooldown [playerName] [skillName] - sets a skill's current cooldown to 0 seconds
      /frpg statLookup [playerName] - shows the user all of the searched player's stat levels and server ranks
      ```

  * Placeholders
  
      ```
      %FreeRPG_globalLevel%
      %FreeRPG_globalTokens%
      %FreeRPG_personalMultiplier%
      %FreeRPG_totalSkillTokens%
      %FreeRPG_totalPassiveTokens%
      %FreeRPG_souls%
      %FreeRPG_totalEXP%
      %FreeRPG_playTime%
      %FreeRPG_globalLevelRank%
      %FreeRPG_playTimeRank%

      %FreeRPG_<skillName>_Level%
      %FreeRPG_<skillName>_EXP%
      %FreeRPG_<skillName>_passiveTokens%
      %FreeRPG_<skillName>_skillTokens%
      %FreeRPG_<skillName>_Multiplier%
      %FreeRPG_<skillName>_EXPtoNext%
      %FreeRPG_<skillName>_rank%

      %FreeRPG_leaderboard_<leaderboardName>_<rank #>_UUID%
      %FreeRPG_leaderboard_<leaderboardName>_<rank #>_playerName%
      %FreeRPG_leaderboard_<leaderboardName>_<rank #>_sortedStat%
      %FreeRPG_leaderboard_<leaderboardName>_<rank #>_stat2%

      All the following leaderboard placeholders are more convenient expressions for the placeholders above:
      %FreeRPG_leaderboard_<skillName>_<rank #>_exp%
      %FreeRPG_leaderboard_<skillName>_<rank #>_level%
      %FreeRPG_leaderboard_global_<rank #>_totalLevel%
      %FreeRPG_leaderboard_global_<rank #>_totalEXP%
      %FreeRPG_leaderboard_playTime_<rank #>_totalTimePlayed%

      <leaderboardName> is any of the following:
      - Any skillName, must be one word (ex. "beastMastery")
      - "PlayTime"
      - "global"

      Adding "_formatted" to the end of most decimal placeholders will format the string to contain commas. For examples if:
      %FreeRPG_leaderboard_mining_2_level% returns 12345 then
      %FreeRPG_leaderboard_mining_2_level_formatted% will return 12,345
      ```
