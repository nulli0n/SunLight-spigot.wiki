# Commands.yml
Main config file for all the plugin commands and settings. Here you can add/remove/edit command aliases, disable certain commands, edit command settings, create custom command shortcuts, command cooldowns and other thins.

# Command Flags
Some commands has a support for the custom optional flags to provide extra details. Flags can be added anywhere in the command and they do not affect the final command string. But it's more preferable to put them at the end of the command.

The flag syntax is as following: `-flagName:"flagValue"`. Where `flagName` is the flag name, `flagValue` is the flag value.  

Command Example: `/item get diamond 1 -name:"&b&lDiamond!" -lore:"&aA custom diamond|&awith lore and enchants." -enchants:"fortune:1,unbreaking:5"`

# OLD List of commands
This is outdated and not accurate commands list, it will be moved to the section below with the plugin updates.

Command | Aliases | Description | Player only | Permission(s)
-- | -- | -- | -- | --
/sunlight reload | - | Reload the plugin. | Yes | sunlight.admin
/air (player) [amount] | - | Change player's air level. | No | sunlight.cmd.airsunlight.cmd.air.others
/anvil | - | Open portable anvil. | Yes | sunlight.cmd.anvil
/armor | - | Manage player equipment. | Yes | sunlight.cmd.armor
/back (player) | - | Teleport to previous location. | No | sunlight.cmd.backsunlight.cmd.back.others
/broadcast [message] | /bc | Broadcast a message. | No | sunlight.cmd.broadcast
/burn [player] [duration] | /ignite | Ignite player for X seconds. | No | sunlight.cmd.ignite
/clearchat | - | Clear chat. | No | sunlight.cmd.clearchat
/clearinventory (player) | /ci, /clear | Clear inventory. | No | sunlight.cmd.clearinventorysunlight.cmd.clearinventory
/condense | - | Condense items into blocks. | Yes | sunlight.cmd.condense
/deathback (player) | /dback | Teleport to last death location. | No | sunlight.cmd.deathbacksunlight.cmd.deathback.others
/disposal | - | Open portable disposal. | Yes | sunlight.cmd.disposal
/enchant [enchantment] [level] | /ench | Enchant item in hand. | Yes | sunlight.cmd.enchant
/enchanttable | - | Open portable enchanting table. | Yes | sunlight.cmd.enchanttable
/enderchest (player) | /ec | Open portable enderchest. | Yes | sunlight.cmd.enderchest
/exp (help)                 /exp show (player)                 /exp add (player) [amount]                 /exp take (player) [amount]                 /exp set (player) [amount] | - | View or change player's exp and level. Add 'l' letter at the end of amount value to change exp levels. | No | sunlight.cmd.exp                 sunlight.cmd.exp.show                 sunlight.cmd.exp.show.others                 sunlight.cmd.exp.give                 sunlight.cmd.exp.give.others                 sunlight.cmd.exp.take                 sunlight.cmd.exp.take.others
/extinguish (player) | - | Extinguish player. | No | sunlight.cmd.extinguishsunlight.cmd.extinguish.others
/feed (player) | - | Fill the food level. | No | sunlight.cmd.feedsunlight.cmd.feed.others
/fly (player) (0\|1) | - | Toggle fly state. | No | sunlight.cmd.flysunlight.cmd.fly.others
/gamemode (player) [0\|1\|2\|3] | /gm, /gms, /gmc, /gma, /gmsp | Change gamemode. | No | sunlight.cmd.gamemodesunlight.cmd.gamemode.otherssunlight.cmd.gamemode.survivalsunlight.cmd.gamemode.creativesunlight.cmd.gamemode.adventuresunlight.cmd.gamemode.spectator
/give [player] [material] (amount) | - | Give specified item to player. | No | sunlight.cmd.give
/god (player) (0\|1) | - | Change God Mode (invulnerability). | No | sunlight.cmd.godsunlight.cmd.god.others
/hat | - | Put item in hand on helmet slot. | Yes | sunlight.cmd.hat
/heal (player) | - | Fill the health bar. | No | sunlight.cmd.healsunlight.cmd.heal.others
/ignore (player) | - | Ignore specified player or manage ignore list. | Yes | sunlight.cmd.ignore
/inventory [player] | - | View player's inventory. | Yes | sunlight.cmd.inventory
/item [material] (amount) | /i | Get specified item. | Yes | sunlight.cmd.item
/itemlore [add\|remove] [text\|line] | /relore | Change item lore. | Yes | sunlight.cmd.itemlore
/itemname [name] | /rename | Change item display name. | Yes | sunlight.cmd.itemname
/list | - | List of online players. | No | sunlight.cmd.list
/me [action] | - | Send action in chat. | Yes | sunlight.cmd.me
/mobkill [ALL\|Type] | - | Kill specified mobs in the world. | Yes | sunlight.cmd.mobkill
/more | - | Increase amount of item in hand to max value. | Yes | sunlight.cmd.more
/near | - | List of nearby players in certain radius. | Yes | sunlight.cmd.near
/nick (player) [name] | - | Change player display name. | No | sunlight.cmd.nicksunlight.cmd.nick.others
/nophantom (player) (0\|1) | - | Toggle phantom spawn for a player. | No | sunlight.cmd.nophantomsunlight.cmd.nophantom.others
/playerinfo [player] | /pinfo | Displays info about the player. | No | sunlight.cmd.playerinfo
/potion [effect] [level] [duration] | - | Adds potion effect to potion in hand. | Yes | sunlight.cmd.potion
/repair (all) | - | Repair item in hand or all items in inventory. | Yes | sunlight.cmd.repair
/reply [message] | - | Reply to last private message. | No | sunlight.cmd.reply
/skull [playerName] | - | Get skull of specified player. | Yes | sunlight.cmd.skull
/socialspy (player) (0\|1) | - | Toggle private messages spy mode. | No | sunlight.cmd.socialspysunlight.cmd.socialspy.others
/spawner [type] | - | Change spawner type. | Yes | sunlight.cmd.spawnersunlight.cmd.spawner.[type]
/spawnmob [type] (amount) | - | Spawn specified mob(s). | Yes | sunlight.cmd.spawnmobsunlight.cmd.spawnmob.[type]
/speed (player) [0-10] | - | Change player's fly/walk speed. | No | sunlight.cmd.speedsunlight.cmd.speed.others
/sudo [player] [CHAT\|COMMAND] [message\|command] | - | Force player to execute a command or chat message. | No | sunlight.cmd.sudo
/suicide | - | Force kill yourself. | Yes | sunlight.cmd.suicide
/summon [player] | /s | Teleport specified player to you. | Yes | sunlight.cmd.summon
/system | - | Display system and worlds info. | No | sunlight.cmd.system
/teleport [player] (target) | - | Teleport to a player, or teleport one player to another. | No | sunlight.cmd.teleportsunlight.cmd.teleport.others
/tell [player] [message] | - | Send private message to a player. | No | sunlight.cmd.tell
/thunder (player) | - | Summon lightning at the target block/player. | No | sunlight.cmd.thundersunlight.cmd.thunder.others
/time/time set (world) [amount] | - | Display or set a time in the world. | No | sunlight.cmd.timesunlight.cmd.time.setsunlight.cmd.time.[time]
/top (player) | - | Teleport at the highest block of player's current location. | No | sunlight.cmd.topsunlight.cmd.top.others
/tpaccept (player) | - | Accept teleport request. | Yes | sunlight.cmd.tpaccept
/tpa [player] | - | Ask for being teleported to a player. | Yes | sunlight.cmd.tpa
/tpahere [player] | - | Ask player to being teleported to you. | Yes | sunlight.cmd.tpahere
/tpdeny (player) | - | Decline teleport request. | Yes | sunlight.cmd.tpdeny
/tppos (player) [x] [y] [z] | - | Teleport to specified coordinates. | No | sunlight.cmd.tppossunlight.cmd.tppos.others
/tptoggle (player) (0\|1) | - | Toggle player's teleport requests accepting mode. | No | sunlight.cmd.tptogglesunlight.cmd.tptoggle.others
/unignore [player] | - | Remove player from ignore list. | Yes | sunlight.cmd.unignore
/vanish (player) (0\|1) | - | Toggle player's vanish mode. | No | sunlight.cmd.vanishsunlight.cmd.vanish.others
/weather [sun\|storm\|thunder] (world) | - | Change weather in the world. | Yes | sunlight.cmd.weather
/workbench | - | Open portable workbench. | Yes | sunlight.cmd.workbench

# List of commands
Command aliases can be changed in the `commands.yml` config file (see above).  
Permissions for each command you can find on **Permissions** page.  

**[]** - Optional, **<>** - Required

## Ender Chest
<details><summary>Expand</summary>
A set of commands to manage player's ender chests with <b>offline players</b> support.  

**List of sub-commands:**
* `/enderchest [help]` - Display all enderchest sub-commands.
* `/enderchest clear [player]` - Cleans your own or specified player's ender chest.
* `/enderchest copy <from> [to]` - Copies ender chest of specified player to your own or other player ender chest.
* `/enderchest fill <player> <item1> [item2] [item]...` - Fills ender chest of specified player with specified item(s).
* `/enderchest open <player>` - Opens mutable (editable) ender chest of specified player.
</details>

## Inventory
<details><summary>Expand</summary>
A set of commands to manage player's inventories with <b>offline players</b> support.  

**List of sub-commands:**
* `/inventory [help]` - Display all inventory sub-commands.
* `/inventory clear [player]` - Cleans your own or specified player's inventory.
* `/inventory copy <from> [to]` - Copies inventory of specified player to your own or other player inventory.
* `/inventory fill <player> <item1> [item2] [item]...` - Fills inventory of specified player with specified item(s).
* `/inventory open <player>` - Opens mutable (editable) inventory of specified player.
</details>

## Item
<details><summary>Expand</summary>
A set of commands to create and edit item stacks.

**List of flags:**
* `name` - Sets the name for the item.
* `lore` - Sets the lore for the item. Use `|` to break the line.
* `enchants` - Sets the enchantments for the item. Syntax: `enchant:level,enchant2:level,etc`, Example: `sharpness:1,knockback:2`

**List of sub-commands:**
* `/item [help]` - Display all item sub-commands.
* `/item amount [amount]` - Changes amount of the item in hand.
* `/item enchant <enchantment> <level>` - (Dis)Enchants the item in hand with the specified enchantment and level. Use 0 for a level value to disenchant.
* `/item flag` - A set of commands to manage [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).
    * `/item flag [help]` - Display all flag sub-commands.
    * `/item flag add <ItemFlag>` - Adds the specified [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) to the item in hand.
    * `/item flag remove <ItemFlag>` - Removes the specified [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) from the item in hand.
    * `/item flag clear` - Removes all the [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) from the item in hand.
* `/item get <material> [amount] (flags)` - Get an item with the specified material and amount to your inventory. Allowed flags: `name`, `lore`, `enchants`.
* `/item give <player> <material> [amount] (flags)` - Gives an item with the specified material and amount to the specified player. Allowed flags: `name`, `lore`, `enchants`.
* `/item lore` - A set of commands to manage item lore.
    * `/item lore [help]` - Display all lore sub-commands.
    * `/item lore add <text> [line]` - Adds the specified lore text at the specified position to the item in hand.
    * `/item lore remove <line>` - Removes the specified lore line from the item in hand. Lore indexes starts from 0 (not 1).
    * `/item lore clear` - Removes all lores from the item in hand.
* `/item model <model data>` - Sets the **CustomModelData** value for the item in hand.
* `/item name <custom name>` - Sets the display name for the item in hand.
* `/item spawn <material> <amount> [world] [x] [y] [z] (flags)` - Spawns an item with the specified material and amount at the specified location (or on the block you're looking at, if no location is specified). Allowed flags: `name`, `lore`, `enchants`.
* `/item take <player> <material> [amount] (flags)` - Takes the item with the specified material and amount from the specified player's inventory. Allowed flags: `name`, `lore`, `enchants`.
</details>

## Mob
<details><summary>Expand</summary>
A set of commands for entity management.

**List of flags:**
* `name` - Sets the display name for spawned mob.
* `world` - Sets the world to run command in.
* `force` - Includes to kill tamed, invulnerable and villager mobs.

**List of sub-commands:**
* `/mob [help]` - Display all item sub-commands.
* `/mob kill <entity_type> [radius] (flags)` - Kills all mobs in specified radius. Allowed flags: `world`, `force`.
* `/mob spawn <entity_type> [amount] (flags)` - Spawns specified amount (or 1) of mobs on a block you're looking. Allowed flags: `name`.
</details>

## Teleport
<details><summary>Expand</summary>
A set of various teleport commands.

**List of sub-commands:**
* `/teleport [help]` - Display all teleport sub-commands.
* `/teleport accept [player]` - Accept teleport request from a specified player or the latest one if none specified.
* `/teleport decline <player>` - Decline teleport request from a specified player.
* `/teleport invite <player>` - Send a teleport invite to a specified player to teleport to you.
* `/teleport request <player>` - Send a teleport request to a specified player to teleport to him.
* `/teleport location <x> <y> <z> [player]` - Teleport (a player) to the specified location in the world.
* `/teleport settings [player]` - Open Teleport Settings menu (of a specified player).
* `/teleport summon <player>` - Teleport a specified player to you.
* `/teleport to <who> [target]` - Teleport to a specified player, or teleport one player to another.
* `/teleport top [player]` - Teleport (a specified player) to the highest block at the current location.
</details>