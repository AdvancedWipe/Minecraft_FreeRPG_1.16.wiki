# Global Skill Tree

Once the global skill tree is complete, any global token earned increases your total EXP multiplier instead. By default, the increase is +1% EXP per global token.


| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----------------------------------------------------------|--------|-------------|
| Gatherer        | N/A | 1 | +20% EXP earned in Digging, Woodcutting, Mining, Farming, and Fishing|
| Scholar         | N/A | 1 |+20% EXP earned in Archery, Beast Mastery, Swordsmanship, Defense, and Axe Mastery|
| Fighter         | N/A | 1 | +20% EXP earned in Repair, Agility, Alchemy, Smelting, and Enchanting|
| Hard Work       | Gatherer                                                  | 1      | +1 skill token in Digging, Woodcutting, Mining, Farming, and Fishing|
| Research        | Scholar                                                   | 1      |+1 skill token in Archery, Beast Mastery, Swordsmanship, Defense, and Axe Mastery|
| Training        | Fighter                                                   | 1      |+1 skill token in Repair, Agility, Alchemy, Smelting, and Enchanting|
| Soul Harvesting | Gatherer, Scholar, Fighter, Hard Work, Research, Training | 1      |Aggressive mobs will now give souls. 250 souls can be used to refund a skill tree. Refunding a skill tree will refund all passive and skill tokens invested in that skill tree, without changing the skill level.|
| Reincarnation+  | Soul Harvesting                                           | 1      |On death, 50% chance to keep some of each valuable item on death. Valuable items are defined by the following list in the [perkConfig.yml (line 277-291)](https://github.com/AdvancedWipe/Minecraft_FreeRPG_1.16/blob/master/src/main/resources/perkConfig.yml) file. For each item in the list, you have a 50% chance to keep any of it. After that, you keep a uniformly random amount of the number of items in the stack (ex. If you had 5 diamonds, you may keep 60% ~ 3 diamonds).|
| Avatar |Soul Harvesting| 1      |10% chance to nullify a killing blow and grant all in game buffs for 10s. This will save you in virtually every case.|
|Master of the Arts|Reincarnation+, Avatar| 1      |All ability cooldowns are decreased by 33.3333%|

# Digging Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
| Big Dig Duration| N/A | N/A | Increased length of the Big Dig ability by 0.02s |
| Treasure Chance| N/A | 2400 | Increases chance of finding treasure by 0.005% |
|Mo’ Drops| N/A | 5 | Unlocks a new drop. New drops (by default) are: (Level 1: Gold Ingot), (Level 2: Name tag), (Level 3: Music disc), (Level 4: Horse Armor), (Level 5: Diamond)|
| Double Treasure| N/A | 5 | +5% chance of receiving double treasure drop whenever receiving treasure |
| Rarer Drops| Mo’ Drops (Level 2) | 5 | Unlocks a new drop. New drops (by default) are: (Level 1: Emerald), (Level 2: Enchanted Book), (Level 3: Dragon Breath), (Level 4: Totem of Undying), (Level 5: Nether Star) |
| Soul Stealer| Double Treasure (Level 2)| 5 | Soul sand is +5% more likely to drop treasure per level (this additively stacks with treasure chance)|
| Flint Finder| Rarer Drops (Level 2) | 1 | Gravel has 100% chance to drop flint |
| Shovel Knight | Soul Stealer (Level 2) | 1 | Shovels do double damage |
| Mega Dig| 10 invested digging skill tokens total | 1 | When using your ability, a 3x3 grid is broken instead of 1 block. (20% of normal treasure chance under default settings) |

# Woodcutting Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Timber Duration|N/A|N/A|Increases length of the Timber ability by 0.02s|
|Double Drops|N/A|2000|Increases chance for logs to double drop by 0.05%|
|Zealous Roots|N/A|5|Logs effectively drop +0.2 XP (minecraft experience) each level|
|Fresh Arms|N/A|5|+12s of Haste I when breaking a log for the first time in 5 minutes each level (max 60s)|
|Hidden Knowledge|<p>Zealous Roots</p><p>Level 2</p>|5|+0.2% chance/level to receive an enchanted book from breaking a log|
|Leaf Scavenger|<p>Fresh Arms</p><p>Level 2</p>|5|<p>Leaves drop table is increased (when broken by hand)</p><p>By default, the drops are:</p><p>Level 1: feather</p><p>Level 2: gold nugget</p><p>Level 3: golden apple</p><p>Level 4: experience bottle</p><p>Level 5: enchanted golden apple</p>|
|Timber+|<p>Hidden Knowledge</p><p>Level 2</p>|1|<p>Timber break limit increases from 64 to 128</p><p>This will allow for breaking of most jungle trees </p>|
|Leaf Blower|<p>Leaf Scavenger</p><p>Level 2</p>|1|Breaking a leaf block now breaks many leaf blocks on a tree at once|
|Able Axe|10 invested woodcutting skill tokens total|1|Double Drops, Zealous Roots, and Hidden Knowledge now apply to Timber at half effectiveness. I.e a 20% double drop chance will be 10%.|

# Mining Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Berserk Pick Duration|N/A|N/A|Increases length of Berserk Pick ability by 0.02s|
|Double Drops|N/A|2000|Increases chance of receiving double drops from ores|
|Blast Mining|N/A|10000|<p>Increases chances to receive extra ores from TNT explosions by 0.01% per level</p><p>Rolled 10 times per explosion, not based on the number of blocks destroyed.</p>|
|Wasteless Haste|N/A|5|<p>Gain Haste after mining an ore</p><p>Level 1: 2s of Haste I</p><p>Level 2: 5s of Haste I</p><p>Level 3: 10s of Haste I</p><p>Level 4: 5s of Haste II, then 5s of Haste I</p><p>Level 5:  10s of Haste II</p>|
|More Bombs|N/A|5|+1 TNT crafted when crafting TNT per level|
|Treasure Seeker|<p>Wasteless Haste</p><p>Level 2</p>|5|<p>+1% chance per level of receiving extra ores dropped when mining per level. Extra ores drop with the following likelihoods:</p><p>50%: Coal</p><p>20%: Iron Ore</p><p>10%: Gold ORe</p><p>9%: Redstone</p><p>5%: Emerald</p><p>5%: Lapis Lazuli</p><p>1%: Diamond</p><p>0.1%: Netherite Scrap</p>|
|Bomb-boyage|<p>More Bombs</p><p>Level 2</p>|5|TNT blast radius increases by roughly 20% each level|
|Vein Miner|<p>Treasure Seeker</p><p>Level 2</p>|1|Ore veins break instantly when mined|
|Demolition Man|<p>Bomb-boyage</p><p>Level 2</p>|1|No damage is taken from tnt explosions (creepers should still do damage)|
|Triple Trouble|10 invested mining skill tokens total|1|All double drops are converted into triple drops|

# Farming Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Natural Regeneration Duration|N/A|N/A|Increases length of Natural Regeneration ability by 0.02s|
|Double Drops (Crops)|N/A|2000|Increases chance of receiving double drops from crops|
|Double Drops (Animals)|N/A|2000|Increases chance of receiving double drops from killing animals (most passive mobs, like pigs, cows, sheep, etc.)|
|Better Fertilizer|N/A|5|+10% chance per level to not consume bonemeal (up to 50%)|
|Animal Farm|N/A|5|<p>Ability to craft animal spawn eggs</p><p>The spawn eggs are as follows:</p><p>Level 1: Cows</p><p>Level 2: Bees</p><p>Level 3: Mooshroom</p><p>Level 4: Horses</p><p>Level 5: Slime</p>|
|Farmer’s Diet|<p>Better Fertilizer</p><p>Level 2</p>|5|<p>Farm food restores +20% hunger and saturation per level</p><p>A list of “farm food” can be found here:</p><p><https://pastebin.com/UZQkSKdV></p>|
|Carnivore|<p>Animal Farm</p><p>Level 2</p>|5|<p>Meat food restore s +20% hunger and saturation per level</p><p>A list of “meat food” can be found here:</p><p><https://pastebin.com/tmy7UipN></p>|
|Green Thumb|<p>Farmer’s Diet</p><p>Level 2</p>|1|Crops replanted by natural regeneration can now be fully grown including melons/pumpkins (melons/pumpkins have 50% chance to be fully grown)|
|Growth Hormones|<p>Carnivore</p><p>Level 2</p>|1|Baby animals can be instantly grown using sugar|
|One with Nature|10 invested farming skill tokens total|1|Gain Regeneration 1 when standing still on a grass block.|

# Fishing Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Super Bait Duration|N/A|N/A|Increases length of Natural Regeneration ability by 0.02s|
|Double catches|N/A|2000|Increases chance to receive a double drop by 0.05%|
|Treasure Finder|N/A|2000|<p>Decreases chance of finding junk by 0.005%</p><p>Increases chance of finding treasure by 0.005%</p>|
|Rob|N/A|5|<p>+15% chance to pull an item off a mob per level.</p><p>What can be pulled off each mob is can be found in this code:</p><p><https://pastebin.com/EXrx7Y5A></p>|
|Scavenger|N/A|5|<p>Unlocks Tiered treasures each level.</p><p>A list of all default items in each tier can be found here:</p><p><https://pastebin.com/6szRNUJA></p>|
|Fisherman’s Diet|<p>Rob</p><p>Level 2</p>|5|<p>Fish restore +20% hunger and saturation per level.</p><p>A list of “fish” can be found here:</p><p><https://pastebin.com/1wvmEVMF></p>|
|Filtration|<p>Filtration</p><p>Level 2</p>|5|<p>Higher Tier Loot because more common, Lower Tier loot becomes less common.</p><p>There are MANY cases for what the distribution could look like.</p>|
|Grappling Hook|<p>Scavenger</p><p>Level 2</p>|1|Fishing rods now act as grappling hooks (can still fish with them)|
|Hot Rod|<p>Fisherman’s Diet</p><p>Level 2</p>|1|Changes some of the drops in the fishing tables. See the pastebin link in “Scavenger”|
|Fish Person|10 invested fishing skill tokens total|1|Permanent night vision and dolphin’s grace buffs when in the water|

# Archery Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Rapid Fire Duration|N/A|N/A|Increases length of the Rapid Fire ability by 0.02s|
|Retrieval|N/A|2000|+0.05% chance for shots to not consume an arrows|
|Extra Arrows|N/A|5|+1 arrow gained from crafting arrows|
|Sniper|N/A|5|Arrow speed increases by 2% per level, Arrow damage increases by ~4% per level (up to 20% damage increase)|
|Arrow of Light|<p>Extra Arrows</p><p>Level 2</p>|5|Spectral arrows do 5% more damage per level (up to 25% damage increase)|
|Explosive Arrows|<p>Sniper</p><p>Level 2</p>|5|Arrows have a +1% chance of creating an explosion on impact per level|
|Dragon-less Arrows|<p>Arrow of Light</p><p>Level 2</p>|1|Can now craft all tipped arrows with regular potions as opposed to lingering potions|
|Crossbow Rapid Load|<p>Explosive Arrows</p><p>Level 2</p>|1|Crossbows load instantly while ability is active|
|Deadly Strike|10 invested Archery skill tokens total|1|Fireworks from crossbows deal double damage|

# Beast Mastery Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Spur Kick Duration|N/A|N/A|Increases length of the Spur Kick ability by 0.02s|
|Critical Bite|N/A|4000|<p>Increases chance for a dog to deal a critical hit by 0.0025%.</p><p>Critical hits deal 1.5x damage.</p>|
|Thick Fur|N/A|5|Dogs take -10% damage every level (up to 50% less damage)|
|Sharp Teeth|N/A|5|Dogs deal +10% damage every level (up to 50% more damage)|
|Healthy Bites|<p>Thick Fur</p><p>Level 2</p>|5|Dogs heal +1 damage every level (up to 5 damage = 2 ½ hearts)|
|Keep Away|<p>Sharp Teeth</p><p>Level 2</p>|5|Dogs have a +5% chance of dealing extra knockback to foes (up to 25% chance)|
|Acro-Dog|<p>Healthy Bites</p><p>Level 2</p>|1|Dogs no longer take fall damage|
|Identify|<p>Keep Away</p><p>Level 2</p>|1|Using a compass on a horse and a wolf will now display their stats in chat|
|Adrenaline Boost|10 invested Beast Mastery skill tokens total|1|Spur Kick speed buff goes from speed II to speed III|

# Swordsmanship Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Swift Strikes Duration|N/A|N/A|Increases length of Swift Strikes ability by 0.02s|
|Double Hit|N/A|5000|<p>Increases chance to hit mob twice (second hid does 50% damage) by 0.02%</p><p>The second hit does additional knockback.</p>|
|Adrenaline|N/A|5|Killings a hostile mob with a sword provides +2 s of speed I per level|
|Killing Spree|N/A|5|Killings a hostile mob with a sword provides +2 s of strength I per level|
|Adrenaline+|<p>Adrenaline</p><p>Level 2</p>|5|<p>+20% of the speed I buff from adrenaline is now speed II.</p><p>The speed II is given immediately after the kill, and eventually changes to speed I if applicable</p>|
|Killing Frenzy|<p>Killing Spree</p><p>Level 2</p>|5|<p>+20% of the strength I buff from killing spree is now strength II.</p><p>The strength II is given immediately after the kill, and eventually changes to strength I if applicable</p>|
|Thirst for Blood|<p>Adrenaline+</p><p>Level 2</p>|1|<p>Killing some aggressive mobs with a sword restores hunger.</p><p>A list of mobs can be found here:</p><p><https://pastebin.com/0Z9zEx2V></p>|
|Sharper!|<p>Killing Frenzy</p><p>Level 2</p>|1|Swift Strikes ability now adds 1 level of sharpness to your sword (no maximum)|
|Sword Mastery|10 invested Swordsmanship skill tokens total|1|All swords permanently do +2 damage (+1 heart)|

# Defense Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Stone Solid Duration|N/A|N/A|Increases length of Stone Solid ability by 0.02s|
|Hard Body|N/A|9900|<p>Increases chance to take reduced damage by 0.01% per level.</p><p>Damage is reduced by 33.3%</p>|
|Double Drops (Hostile Mobs)|N/A|2000|Increases chance to receive double drops from aggressive mobs by 0.05%|
|Healer|N/A|5|Gain +3s of regeneration I buff per level on kills|
|Stiffen|N/A|5|+2% chance to gain resistance I buff for 5s when hit (up to 10% chance)|
|Hard Headed|<p>Healer</p><p>Level 2</p>|5|Hard body decreases damage by an additional 6.6% per level (up an additional 33.3% subtraction for a total of 66.6% reduced damage)|
|Stiffen+|<p>Stiffen</p><p>Level 2</p>|5|<p>+2% chance to gain resistance II buf for 5s when hit (up to 10% chance)</p><p>This is rolled before resistance I buff from stiffen, and if it fails stiffen can still succeed</p>|
|Gift From Above|<p>Hard Headed</p><p>Level 2</p>|1|Stone solid ability now grants 4 absorption hearts for the length of the ability + 1 minute|
|<p>Stronger Legs</p><p></p>|<p>Stiffen+</p><p>Level 2</p>|1|Stone solid now gives slowness I instead of slowness IV|
|Hearty|10 invested defense skill tokens total|1|+2 Hearts permanently. This adds 2 hearts to the baseHP value defined in the config by the server admin.|

# Axe Mastery Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Great Axe Duration|N/A|N/A|Great Axe ability duration increased by 0.02s|
|Divine Crits|N/A|10000|Increase chance for random crits by 0.01%. These crits are 1.25x, activate randomly and stack multiplicatively with normal crits.|
|Greater Axe|N/A|5|Great Axe ability radius increased by 1 block per level|
|Holy Axe|N/A|5|+2% chance for lightning to strike mobs hit by an axe per level (up to 10% chance)|
|Revitalized|<p>Greater Axe</p><p>Level 2</p>|5|Revitalized +1% chance for a full heal on kill per level (up to 5% chance)|
|Warrior Blood|<p>Holy Axe</p><p>Level 2</p>|5|+3s of strength I per level on kills with an axe (up to 15s of strength I)|
|Earthquake|<p>Revitalized</p><p>Level 2</p>|1|AOE damage from ability is increased from 25% to 50% of damage dealt|
|Better Crits|<p>Warrior Blood</p><p>Level 2</p>|1|Divine Crits now have a 1.6x multiplier instead of 1.25x.|
|Axe Man|10 invested Axe Mastery skill tokens total|1|Axes permanently do +2 damage (+1 heart)|

# Repair Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Proficiency|N/A|N/A|<p>Materials restore more durability on repair.</p><p>The percentage repaired differs for every item you repair, but the durability repaired increases linearly with repair level in all cases.</p>|
|Salvaging|N/A|5|<p>Gain more materials from salvaging on average</p><p>Level 5: Enchantments on salvaged items are now stored in a book when salvaging</p>|
|Resourceful|<p>Salvaging</p><p>Level 2</p>|5|<p>+10% chance of keeping materials when repairing (up to 50% chance).</p><p>Experience is still gained when materials are saved.</p><p>You need at least one of the corresponding repair material in your inventory to attempt to repair an item.</p>|
|Magic Repair Mastery|10 invested repair skill tokens total|1|<p>Enchants on an item are guaranteed to be kept upon repair.</p><p>Without this perk, every enchant on the repaired item will decrease by one level when attempting to repair.</p>|

# Agility Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Roll|N/A|N/A|Chance to roll and take reduced fall damage, increases every level|
|Steel Bones|N/A|5|+4% chance to dodge attacks (no damage taken) per level (Up to 20% dodge chance)|
|Resourceful|<p>Steel Bones</p><p>Level 2</p>|5|<p>-10% fall damage taken per level (up to -50% fall damage).</p><p>This stacks additively with roll, at max level no fall damage will be taken on rolls.</p>|
|Graceful Feet|10 invested agility skill tokens total|1|<p>Permanent speed I buff. This can be overwritten with a better speed buff. The refresh rate on the speed I buff is rather slow to prevent server overload, so it may take some time to regain your speed I buff after a speed II buff ends.</p><p>This can be worked around by toggling graceful feet on and off immediately after a speed II buff ends.</p>|

# Alchemy Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Half-life+|N/A|N/A|Increases duration of potions when used. This has no cap.|
|Alchemical Summoning|N/A|5|<p>Gain the ability to craft new potions in a crafting table.</p><p>Level 1: Water breathing</p><p>Level 2: Speed</p><p>Level 3: Fire Resistance</p><p>Level 4: Healing Potion</p><p>Level 5: Strength Potion</p>|
|Ancient Knowledge|<p>Alchemical Summoning</p><p>Level 2</p>|5|<p>Unlocks new potion brewing recipes:</p><p>Level 1: Hero of the Village (Ingredient: Emerald)</p><p>Level 2: Mining Fatigue (Ingredient: Slimeball)</p><p>Level 3: Haste (Ingredient: Clock)</p><p>Level 4: Wither (Ingredient: Poisonous Potato)</p><p>Level 5: Resistance (Ingredient: Golden Apple)</p><p></p><p>Brewing custom potions is a bit finicky, you need to left click the appropriate item into the brewing stand (no shift click/right click drop). </p><p></p><p>All potions can be upgraded/extended and made into splash/lingering.</p>|
|Potion Master|10 invested alchemy skill tokens total|1|<p>All potion effects are increased in level by 1.</p><p></p><p>This effect occurs when you drink the potion, not when you brew it.</p><p>It should not apply for negative buffs such as poison.</p>|

# Smelting Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Fuel Speed|N/A|N/A|<p>Increases cooking speed. This has no cap but it is asymptotic.</p><p>In other words, going from +0% to +100% reduces the time by ½ , but going from +100% to +200% only reduces the time by ⅙.</p><p>(Diminishing returns)</p>|
|Fuel Efficiency|N/A|5|<p>Fuel lasts +20% longer per level (up to 100% longer).</p><p>In other words, if coal burns 8 blocks, at +100% fuel length, it will burn through 16 blocks.</p>|
|Double Smelt|<p>Fuel Efficiency</p><p>Level 2</p>|5|<p>+5% chance for smelted ore to be doubled (up to +25%).</p><p>The doubling occurs when the item is smelted in the furnace, not when the items are taken out.</p>|
|Flame Pickaxe|10 invested smelting skill tokens total|1|<p>Mined ores are instantly smelted, as well as a few other blocks turn into their “cooked” variant.</p><p>All effected blocks are listed in this code chunk:</p><p><https://pastebin.com/23Bir32v> (OUTDATED)</p>|

# Enchanting Skill Tree

| **Perk**            | **Preconditions**| **Levels** | **Description** |
|-----------------|-----|--------|-------------|
|Quicker Development|N/A|N/A|<p>All minecraft XP gained is increased.</p><p>Consequently, the XP you drop on death is decreased, to prevent suicide to increase XP gain.</p>|
|Efficient Enchanting|N/A|5|<p>Levels needed to enchant and repair are decreased by 1 XP level per level.</p><p>Anvils have a minimum cost of 2 levels.</p><p>This currently does not work for renaming items.</p>|
|Booksmart|<p>Efficient Enchanting</p><p>Level 2</p>|5|<p>Unlocks the ability to craft enchantment books.</p><p>Level 1: Power I and Efficiency I</p><p>Level 2: Sharpness I and Protection I</p><p>Level 3: Luck of the Sea I and Lure I</p><p>Level 4: Frost Walker I and Depth Strider I</p><p>Level 5:Mending and Fortune I</p>|
|Immortal Experience|10 invested enchanting skill tokens total|1|Keep experience on death turned on for the player|
