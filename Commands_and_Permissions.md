# Plugin Commands and Permissions

This documentation provides detailed information about each command, its usage, and the corresponding permissions required to use them.

## Commands and Associated Permissions

### **/kore**

- **`/kore help`**: Displays help information for the plugin.  
  **Permission**: `kore.reload`

- **`/kore reload`**: Reloads the plugin configuration.  
  **Permission**: `kore.reload`

- **`/kore info`**: Shows information about the plugin.  
  **Permission**: `kore.reload`

### **/gamemode**

- **`/gamemode (gamemode) [player]`**: Changes the game mode of a player.
  - **`gamemode`**: Can be `creative`, `survival`, `adventure`, or `spectator`.
  - **`[player]`**: Optional. The player whose game mode will be changed.
  - **Permission**: 
    - `kore.gamemode.creative` for Creative mode.
    - `kore.gamemode.survival` for Survival mode.
    - `kore.gamemode.adventure` for Adventure mode.
    - `kore.gamemode.spectator` for Spectator mode.

### **/gmc**

- **`/gmc [player]`**: Switches the specified player's game mode to Creative.  
  **Permission**: `kore.gamemode.creative`

### **/gms**

- **`/gms [player]`**: Switches the specified player's game mode to Survival.  
  **Permission**: `kore.gamemode.survival`

### **/gma**

- **`/gma [player]`**: Switches the specified player's game mode to Adventure.  
  **Permission**: `kore.gamemode.adventure`

### **/gmsp**

- **`/gmsp [player]`**: Switches the specified player's game mode to Spectator.  
  **Permission**: `kore.gamemode.spectator`

### **/fly**

- **`/fly [player]`**: Toggles flight mode for the specified player.  
  **Permission**: `kore.gamemode.creative` (as flight is generally associated with Creative mode)

### **/teleport /tp**

- **`/teleport /tp (player| x y z) [player| x y z]`**: Teleports a player to a specified location or another player.
  - **`(player| x y z)`**: Required. The target location or player.
  - **`[player| x y z]`**: Optional. The player or coordinates to teleport to.
  - **Permission**: `kore.teleport`

### **/heal**

- **`/heal [player]`**: Heals the specified player.  
  **Permission**: `kore.heal`

### **/god**

- **`/god [player]`**: Toggles god mode for the specified player.  
  **Permission**: `kore.godmode`

### **/vanish /v**

- **`/vanish /v [player]`**: Makes the specified player invisible.  
  **Permission**: `kore.vanish`

### **/setspawn**

- **`/setspawn`**: Sets the spawn location of the world.  
  **Permission**: `kore.setspawn`

### **/spawn**

- **`/spawn [player]`**: Teleports the specified player to the spawn location.  
  **Permission**: `kore.spawn`

### **/trash /disposal**

- **`/trash /disposal`**: Opens the trash or disposal menu.  
  **Permission**: `kore.trash`

### **/orbitalcannon**

- **`/orbitalcannon (player | x y z)`**: Activates the orbital cannon targeting a player or location.  
  **Permission**: `kore.orbitalcannon`

### **/smite**

- **`/smite (player)`**: Strikes the specified player with lightning.  
  **Permission**: `kore.smite`

### **/kill**

- **`/kill [player]`**: Kills the specified player.  
  **Permission**: `kore.kill`

### **/warp**

- **`/warp (add|remove) (name)`**: Adds or removes a warp point.
  - **`(add|remove)`**: Required action.
  - **`(name)`**: Required name of the warp point.
  - **Permission**: `kore.warp.admin`

- **`/warp (name) [player]`**: Teleports the specified player to the warp point.
  - **`(name)`**: Required name of the warp point.
  - **`[player]`**: Optional. The player to teleport.
  - **Permission**: `kore.warp`

### **/home**

- **`/home [set|remove]`**: Sets or removes a home location.
  - **`[set|remove]`**: Required action.
  - **Permission**: `kore.home`

### **/speed**

- **`/speed (value) [player] [type]`**: Sets the speed for the specified player or type.
  - **`(value)`**: Required. The speed value.
  - **`[player]`**: Optional. The player whose speed will be changed.
  - **`[type]`**: Optional. The type of speed adjustment.
  - **Permission**: `kore.speed`

### **/killmobs**

- **`/killmobs`**: Kills all mobs in the world.  
  **Permission**: `kore.killmobs`

### **/spawnmob**

- **`/spawnmob (mob) [number]`**: Spawns the specified number of a mob.
  - **`(mob)`**: Required type of mob.
  - **`[number]`**: Optional. The number of mobs to spawn.
  - **Permission**: `kore.spawnmob`

### **/tpa**

- **`/tpa (accept|deny|player_name)`**: Accepts, denies, or requests a teleportation request.
  - **`(accept|deny)`**: Required action.
  - **`[player_name]`**: Optional. The player to send a request to.
  - **Permission**: `kore.tpa`

### **/item**

- **`/item (material) [quantity]`**: Gives you an item
  - **`(material)`**: Requires Material.
  - **`[quantity]`**: Optional.
  - **Permission**: `kore.item`


## Permissions Overview

- **`kore.gamemode.adventure`**: Allows use of `/gamemode adventure`.
- **`kore.gamemode.spectator`**: Allows use of `/gamemode spectator`.
- **`kore.gamemode.creative`**: Allows use of `/gamemode creative`.
- **`kore.gamemode.survival`**: Allows use of `/gamemode survival`.
- **`kore.orbitalcannon`**: Allows use of `/orbitalcannon`.
- **`kore.spawn.other`**: Allows teleporting other players to spawn with `/spawn`.
- **`kore.chatbypass`**: Bypasses chat restrictions.
- **`kore.warp.admin`**: Allows managing warps with `/warp add` and `/warp remove`.
- **`kore.gamemode.*`**: Grants access to all gamemode changes.
- **`kore.teleport`**: Allows use of `/teleport`.
- **`kore.gamemode`**: General permission for all gamemode-related commands.
- **`kore.setspawn`**: Allows use of `/setspawn`.
- **`kore.killmobs`**: Allows use of `/killmobs`.
- **`kore.godmode`**: Allows use of `/god`.
- **`kore.reload`**: Allows use of `/kore reload`.
- **`kore.vanish`**: Allows use of `/vanish`.
- **`kore.spawn`**: Allows use of `/spawn`.
- **`kore.trash`**: Allows use of `/trash`.
- **`kore.smite`**: Allows use of `/smite`.
- **`kore.speed`**: Allows use of `/speed`.
- **`kore.item`**: Allows use of `/item` and `/i`.
- **`kore.heal`**: Allows use of `/heal`.
- **`kore.kill`**: Allows use of `/kill`.
- **`kore.warp`**: Allows use of `/warp` commands.
- **`kore.home`**: Allows use of `/home` commands.
- **`kore.tpa`**: Allows use of `/tpa`.
- **`kore.tp`**: Allows use of `/teleport` and `/tp`.
- **`kore.*`**: Grants all permissions.