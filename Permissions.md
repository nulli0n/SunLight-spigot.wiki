# Plugin Permissions
* `sunlight.*` - Access to all plugin functions (including modules).
    * `sunlight.command.*` - Access to all plugin basic (non-module) commands.
    * `sunlight.bypass.*` - Bypasses all plugin basic (non-module) restrictions.

# Bypass Permissions
* `sunlight.bypass.command.cooldown` - Bypasses all command cooldowns from **commands.yml**.
* `sunlight.bypass.ignore.pm` - Bypasses disabled PMs if you're ignored by a player.
* `sunlight.bypass.ignore.teleports` - Bypasses disabled teleport requests if you're ignored by a player.
* `sunlight.bypass.teleport.requests.disabled` - Bypasses disabled player's teleport requests.

# Command Permissions
* `sunlight.command.anvil` - Access to the **/anvil** command.
    * `sunlight.command.anvil.others` - Access to the **/anvil** command on other players.
* `sunlight.command.air` - Access to the **/air** command.
    * `sunlight.command.air.others` - Access to the **/air** command on other players.
* `sunlight.command.back` - Access to the **/back** command.
    * `sunlight.command.back.others` - Access to the **/back** command on other players.
    * `sunlight.command.back.bypass.worlds` - Bypasses disabled worlds.
    * `sunlight.command.back.bypass.causes` - Bypasses disabled teleport causes.
* `sunlight.command.condense` - Access to the **/condense** command.
* `sunlight.command.deathback` - Access to the **/deathback** command.
    * `sunlight.command.deathback.others` - Access to the **/deathback** command on other players.
    * `sunlight.command.deathback.bypass.worlds` - Bypasses disabled worlds.
* `sunlight.command.disposal` - Access to the **/disposal** command.
    * `sunlight.command.disposal.others` - Access to the **/disposal** command on other players.
* `sunlight.command.dimension` - Access to the **/dimension** command.
    * `sunlight.command.dimension.others` - Access to the **/dimension** command on other players.
* `sunlight.command.enchant` - Access to the **/enchant** command.
    * `sunlight.command.enchant.others` - Access to the **/enchant** command on other players.
* `sunlight.command.enchanting` - Access to the **/enchanting** command.
    * `sunlight.command.enchanting.others` - Access to the **/enchanting** command on other players.
* `sunlight.command.enchantmentseed` - Access to the **/enchantmentseed** command.
    * `sunlight.command.enchantmentseed.others` - Access to the **/enchantmentseed** command on other players.
* `sunlight.command.exp` - Access to the **/exp** command.
    * `sunlight.command.exp.others` - Access to the **/exp** command on other players.
* `sunlight.command.extinguish` - Access to the **/extinguish** command.
    * `sunlight.command.extinguish.others` - Access to the **/extinguish** command on other players.
* `sunlight.command.equip` - Access to the **/equip** command.
    * `sunlight.command.equip.[slot]` - Access to the **/equip** command for specified slot. Where [slot] is [EquipmentSlot](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/EquipmentSlot.html) in lower case.
* `sunlight.command.feed` - Access to the **/feed** command.
    * `sunlight.command.feed.others` - Access to the **/feed** command on other players.
* `sunlight.command.fire` - Access to the **/fire** command.
    * `sunlight.command.fire.others` - Access to the **/fire** command on other players.
* `sunlight.command.fly` - Access to the **/fly** command.
    * `sunlight.command.fly.others` - Access to the **/fly** command on other players.
* `sunlight.command.flyspeed` - Access to the **/flyspeed** command.
    * `sunlight.command.flyspeed.others` - Access to the **/flyspeed** command on other players.
* `sunlight.command.food` - Access to the **/food** command.
    * `sunlight.command.food.others` - Access to the **/food** command on other players.
* `sunlight.command.foodgod` - Access to the **/foodgod** command.
    * `sunlight.command.foodgod.others` - Access to the **/foodgod** command on other players.
* `sunlight.command.gamemode` - Access to the **/gamemode** command.
    * `sunlight.command.gamemode.others` - Access to the **/gamemode** command on other players.
    * `sunlight.command.gamemode.survival` - Access to **Survival** gamemode.
    * `sunlight.command.gamemode.creative` - Access to **Creative** gamemode.
    * `sunlight.command.gamemode.adventure` - Access to **Adventure** gamemode.
    * `sunlight.command.gamemode.spectator` - Access to **Spectator** gamemode.
* `sunlight.command.god` - Access to the **/god** command.
    * `sunlight.command.god.others` - Access to the **/god** command on other players.
    * `sunlight.command.god.bypass.worlds` - Allows to use God Mode in disabledw worlds.
* `sunlight.command.grindstone` - Access to the **/grindstone** command.
    * `sunlight.command.grindstone.others` - Access to the **/grindstone** command on other players.
* `sunlight.command.heal` - Access to the **/heal** command.
    * `sunlight.command.heal.others` - Access to the **/heal** command on other players.
* `sunlight.command.health` - Access to the **/health** command.
    * `sunlight.command.health.others` - Access to the **/health** command on other players.
* `sunlight.command.ignore` - Access to the **/ignore** command (with all sub-commands).
    * `sunlight.command.ignore.others` - Access to the **/ignore** command on other players.
* `sunlight.command.loom` - Access to the **/loom** command.
    * `sunlight.command.loom.others` - Access to the **/loom** command on other players.
* `sunlight.command.near` - Access to the **/near** command.
* `sunlight.command.nophantom` - Access to the **/nophantom** command.
    * `sunlight.command.nophantom.others` - Access to the **/nophantom** command on other players.
* `sunlight.command.nomobtarget` - Access to the **/nomobtarget** command.
    * `sunlight.command.nomobtarget.others` - Access to the **/nomobtarget** command on other players.
* `sunlight.command.playerinfo` - Access to the **/playerinfo** command.
* `sunlight.command.playerlist` - Access to the **/playerlist** command.
* `sunlight.command.skull` - Access to the **/skull** command.
    * `sunlight.command.skull.others` - Access to the **/skull** command to get other player heads.
* `sunlight.command.smite` - Access to the **/smite** command.
    * `sunlight.command.smite.others` - Access to the **/smite** command on other players.
* `sunlight.command.spawner` - Access to the **/spawner** command.
    * `sunlight.command.spawner.[type]` - Access to the **/spawner <type>** command.
* `sunlight.command.speed` - Access to the **/speed** command.
    * `sunlight.command.speed.others` - Access to the **/speed** command on other players.
* `sunlight.command.sudo` - Access to the **/sudo** command.
    * `sunlight.command.sudo.bypass` - Prevents from being affected by the **/sudo** command.
* `sunlight.command.suicide` - Access to the **/suicide** command.
* `sunlight.command.vanish` - Access to the **/vanish** command.
    * `sunlight.command.vanish.others` - Access to the **/vanish** command on other players.
    * `sunlight.command.vanish.bypass.see` - Allows to see vanished players.
* `sunlight.command.weather` - Access to the **/weather** command.
* `sunlight.command.workbench` - Access to the **/workbench** command.
    * `sunlight.command.workbench.others` - Access to the **/workbench** command on other players.

## Nick
* `sunlight.command.nick` - Access to the **/nick** command (without sub-commands).
* `sunlight.command.nick.set` - Access to the **/nick set** sub-command.
* `sunlight.command.nick.change` - Access to the **/nick change** sub-command.
* `sunlight.command.nick.clear` - Access to the **/nick clear** sub-command.
    * `sunlight.command.nick.clear.others` - Access to the **/nick clear** command on other players.
* `sunlight.command.nick.colors` - Allows to use colors in **/nick set** and **/nick change** commands.
* `sunlight.command.nick.bypass.length` - Bypasses length restrictions for the **/nick change** command.
* `sunlight.command.nick.bypass.words` - Bypasses banned words for the **/nick change** command.

## Time
* `sunlight.command.time` - Access to the **/time** command (without sub-commands).
* `sunlight.command.time.show` - Access to the **/time show** command.
* `sunlight.command.time.set` - Access to the **/time set** command.
* `sunlight.command.time.personal` - Access to the **/time personal** command.
    * `sunlight.command.time.personal.others` - Access to the **/time personal** command on other players.

## Ender Chest
* `sunlight.command.enderchest` - Access to the main **/enderchest** command (without sub-commands).
* `sunlight.command.enderchest.clear` - Access to the **/enderchest clear** command.
* `sunlight.command.enderchest.clear.others` - Access to the **/enderchest clear** command on other players.
* `sunlight.command.enderchest.copy` - Access to the **/enderchest copy** command.
* `sunlight.command.enderchest.copy.others` - Access to the **/enderchest copy** command on other players.
* `sunlight.command.enderchest.fill` - Access to the **/enderchest fill** command.
* `sunlight.command.enderchest.open` - Access to the **/enderchest open** command.
* `sunlight.command.enderchest.open.others` - Access to the **/enderchest open** command on other players.
* `sunlight.command.enderchest.repair` - Access to the **/enderchest repair** command.
* `sunlight.command.enderchest.repair.others` - Access to the **/enderchest repair** command on other players.

## Inventory
* `sunlight.command.inventory` - Access to the main **/inventory** command (without sub-commands).
* `sunlight.command.inventory.clear` - Access to the **/inventory clear** command.
* `sunlight.command.inventory.clear.others` - Access to the **/inventory clear** command on other players.
* `sunlight.command.inventory.copy` - Access to the **/inventory copy** command.
* `sunlight.command.inventory.copy.others` - Access to the **/inventory copy** command on other players.
* `sunlight.command.inventory.fill` - Access to the **/inventory fill** command.
* `sunlight.command.inventory.open` - Access to the **/inventory open** command.
* `sunlight.command.inventory.repair` - Access to the **/inventory repair** command.
* `sunlight.command.inventory.repair.others` - Access to the **/inventory repair** command on other players.

## Item
* `sunlight.command.item` - Access to the main **/item** command (without sub-commands).
* `sunlight.command.item.amount` - Access to the **/item amount** command.
* `sunlight.command.item.damage` - Access to the **/item damage** command.
* `sunlight.command.item.enchant` - Access to the **/item enchant** command.
* `sunlight.command.item.flag` - Access to the **/item flag** command.
* `sunlight.command.item.get` - Access to the **/item get** command.
* `sunlight.command.item.give` - Access to the **/item give** command.
* `sunlight.command.item.lore` - Access to the **/item lore** command.
* `sunlight.command.item.model` - Access to the **/item model** command.
* `sunlight.command.item.name` - Access to the **/item name** command.
* `sunlight.command.item.potion` - Access to the **/item potion** command.
* `sunlight.command.item.spawn` - Access to the **/item spawn** command.
* `sunlight.command.item.take` - Access to the **/item take** command.
* `sunlight.command.item.unbreakable` - Access to the **/item unbreakable** command.

## Mob
* `sunlight.command.mob` - Access to the main **/mob** command (without sub-commands).
* `sunlight.command.mob.spawn` - Access to the **/mob spawn** command.
* `sunlight.command.mob.kill` - Access to the **/mob kill** command.
* `sunlight.command.mob.clear` - Access to the **/mob clear** command.

## Teleport
* `sunlight.command.teleport` - Access to the main **/teleport** command (without sub-commands).
* `sunlight.command.teleport.accept` - Access to the **/teleport accept** sub-command.
* `sunlight.command.teleport.decline` - Access to the **/teleport decline** sub-command.
* `sunlight.command.teleport.invite` - Access to the **/teleport invite** sub-command.
* `sunlight.command.teleport.request` - Access to the **/teleport request** sub-command.
* `sunlight.command.teleport.location` - Access to the **/teleport location** sub-command.
* `sunlight.command.teleport.location.others` - Access to the **/teleport location** sub-command on other players.
* `sunlight.command.teleport.toggle` - Access to the **/teleport toggle** sub-command.
* `sunlight.command.teleport.toggle.others` - Access to the **/teleport toggle** sub-command on other players.
* `sunlight.command.teleport.summon` - Access to the **/teleport summon** sub-command.
* `sunlight.command.teleport.to` - Access to the **/teleport to** sub-command.
* `sunlight.command.teleport.send` - Access to the **/teleport send** sub-command.
* `sunlight.command.teleport.top` - Access to the **/teleport top** sub-command.
* `sunlight.command.teleport.top.others` - Access to the **/teleport top** sub-command on other players.