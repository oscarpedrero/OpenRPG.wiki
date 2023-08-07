# OpenRPG Description and Explanations

## Server-Exclusive RPG Mod
An exclusive mod designed for server use, focusing on enhancing RPG systems and integrating chat commands.

## Experience System Enhancement
Replace the VRising Gear Level system with a traditional RPG experience system. This new system facilitates experience sharing among clan members.

## Mastery System Evolution
- **Weapon Mastery**
  - Gain progressive stat bonuses by mastering weapons.
  - Mastery increases through creature kills and combat, up to 60 seconds (0.001% per second).
  - Spell mastery boosts when no weapon is equipped.
- **Mastery Decay**
  - Mastery gradually decays during offline periods, even when the server is offline.
  - Decay accumulates per minute of offline time for vampires, ensuring balanced gameplay.

## Ambush System Introduction
- **Ambush Wanted Level**
  - NPC kills contribute to a wanted level.
  - Higher wanted levels summon tougher ambusher squads.
  - Cooldown periods allow the wanted level to decrease.

> Note:
> - Ambush only occurs during combat.
> - All spawned mobs are assigned to Faction_VampireHunters for World Dynamics.

## PvP System Enhancement
- **Configurable PvP Announcements**
  - Serverwide announcements for PvP kills.
- **Toggle PvP Mode**
  - Players can enable/disable PvP status using a command.
  - Toggle only functions on configured PvP servers.
  - PvP status toggle can be overridden by Hostility Mode if the honor system is active.
- **PvP Punishments**
  - Punishment system penalizes players killing lower-level players.
  - Built-in anti-cheese mechanisms prevent exploiting.
  - Punishment applies debuffs, reducing combat efficiency.

## Honor System Integration
- **Neutral Honor Rank**
  - All vampires start with neutral honor.
  - Killing vampires with different honor ranks affects points.
  - Grinding mobs and specific actions contribute honor.
  - Title prefixes reflect honor status in player names.

> Note 1:
> Honor title prefix updates are not automatic in chat messages.
> Other interactions like building ownership update automatically.

## Hostility Mode Introduction
- **[ON] = Aggressive**
  - Can damage any player without reputation loss upon death.
- **[OFF] = Passive**
  - Cannot damage players with positive reputation.

## Castle Siege Mechanics
- **[ON] = Siegable**
  - Player castles become vulnerable during sieges.
  - Aggressive state is enforced during siege times.
  - Global Siege affects all castles unless honor bonus dictates otherwise.
- **[OFF] = Defensive**
  - Exit castle siege mode, rendering castles invulnerable.
- **Global Siege**
  - All castles become vulnerable during global siege.
  - Aggressive state is not enforced during global siege.

## Honor Titles and Bonuses
A table depicting honor titles, requirements, rewards, and bonuses.

## World Dynamics Overview
Factions in the world grow stronger over in-game days.
Regularly eliminating faction mobs weakens or prevents faction growth.
Admins can manually configure faction strength, stat bonuses, and growth details.

<details>
<summary>Faction Stats Details</summary>
Detailed faction statistics and modifiers are outlined, specifying dynamic and static values for various attributes.

</details>

<details>
<summary>Ignored Monsters</summary>
List of ignored monsters by their Prefab Name.

</details>

## Command Permissions & VIP Whitelist
Commands require specific permission levels.
VIP System allows higher-level players to bypass capacity limits if enabled.

<details>
<summary>VIP Buffs</summary>
VIP players receive buffs, affecting various in-game parameters during combat and non-combat states.

</details>

<details>
<summary>VIP Buffs</summary>
VIP players receive buffs, affecting various in-game parameters during combat and non-combat states.

</details>

## Configuration Details
Comprehensive configurations for various aspects of the mod.

<details>
<summary>Basic Configuration</summary>
Includes settings for prefix, command delay, disabled commands, and waypoint limits.

</details>

<details>
<summary>VIP Configuration</summary>
Contains settings for enabling VIP features, including buffs and whitelist access.

<details>
<summary>VIP Buffs in Combat</summary>
Adjusts parameters for buffs applied to VIP players during combat.

</details>

<details>
<summary>VIP Buffs Out of Combat</summary>
Adjusts parameters for buffs applied to VIP players outside of combat.

</details>

</details>

<details>
<summary>PvP Configuration</summary>
Settings for PvP announcements, honor system, PvP toggle, and more.

</details>

<details>
<summary>Siege Configuration</summary>
Configurations for buffing Siege Golem's damage reduction.

</details>

<details>
<summary>HunterHunted Configuration</summary>
Settings for the HunterHunted system, controlling heat reduction, cooldown intervals, and ambush mechanics.

</details>

<details>
<summary>Experience Configuration</summary>
Settings for experience gain, loss, and modifiers.

</details>

<details>
<summary>Mastery Configuration</summary>
Settings for enabling mastery and controlling its progression and decay.

</details>

## Chat Commands Summary
A comprehensive list of available chat commands, their usages, and applicable parameters. Admin commands are marked accordingly.

|Command         |Short                      | Params | Optional Params     | Usage | Description                                                                               | Admin
|----------------|-------------------------------|---------------|----------------------|----------------------|-------------------------------------|------------------------------------------------------|
|`.autorespawn` |  `.aresp`   | NO APPLY | `<PlayerName>`  |  `.autorespawn [<PlayerName>] ` | Toggle auto respawn on the same position on death |  No, Only if PlayerName is specified                   |
|`.ban info` |  `.ban info`   | `<PlayerName>` | NO APPLY  |  `.ban info <PlayerName> ` | Check the status of specified player |  No                |
|`.ban player` |  `.ban p`   | `<PlayerName> <days> <"<reason><"` | NO APPLY  |  `.ban p <PlayerName> <playername> <days> "<reason>"` | Ban a player, 0 days is permanent. |  Yes                 |
|`.unban` |  `.uban `   | `<PlayerName>` | NO APPLY  |  `.uban <PlayerName>` | Unban the specified player. |  Yes                 |
|`.unban` |  `.uban `   | `<PlayerName>` | NO APPLY  |  `.uban <PlayerName>` | Unban the specified player. |  Yes                 |
|`.experience log` |  `.xp l `   | `<True/False>` | NO APPLY  |  `.xp log <True/False>` | Toggle the exp gain notification. |  Yes                 |
|`.experience set` |  `.xp s `   | `<PlayerName> <Value>` | NO APPLY  |  `.xp set <PlayerName> <Value>` | Sets the specified players current xp to a specific value. |  Yes                 |
|`.experience` |  `.xp i`   | NO APPLY | NO APPLY  |  `.xp i` | Shows your currect experience and progression to next level" |  No                 |
|`.godmode` |  `.gm `   | NO APPLY | NO APPLY  |  `.gm` | Toggles god mode. |  Yes                 |
|`.health` |  `.h `   | `<percentage>` | `[<PlayerName>]` |  `.h <percentage> [<PlayerName>]` | Sets your current Health or a specific player. |  Yes                 |
|`.heat` |  `.heat `   |  NO APPLY | NO APPLY |  `.heat` | Shows your current wanted level. |  No                 |
|`.heat set` |  `.heat set`   |  `<ValueHeatHumans> <ValueHeatBandits> <PlayerName>` | NO APPLY |  `.heat set <ValueHeatHumans> <ValueHeatBandits> <PlayerName>` | Sets a player's wanted level. |  Yes                 |
|`.heat set` |  `.heat set`   |  `<ValueHeatHumans> <ValueHeatBandits> <PlayerName>` | NO APPLY |  `.heat set <ValueHeatHumans> <ValueHeatBandits> <PlayerName>` | Sets a player's wanted level. |  Yes                 |
|`.kick` |  `.kick`   |  `<PlayerName>` | NO APPLY |  `.kick <PlayerName>` | Kick the specified player out of the server. |  Yes                 |
|`.kit` |  `.kit`   |  `<Name>` | NO APPLY |  `.kit <Name>` | Gives you a previously specified set of items. |  Through configuration                 |
|`.mastery` |  `.m`   |  NO APPLY | NO APPLY |  `.mast` | Display your current mastery progression. |  No                |
|`.mastery log` |  `.m l `   | `<True/False>` | NO APPLY  |  `.mast log <True/False>` | Toggle the mastery gain notification. |  Yes                 |
|`.mastery set` |  `.m s `   | `<type> <value>` | `<PlayerName>`  |  `.mast set <type> <value> [<PlayerName>]` | Mastery setting for yourself or a specific player by type. The types are sword, spear, crossbow, slashers, scythe, fishingpole, mace or axes |  Yes                 |
|`.ping` |  `.ping`   | NO APPLY | NO APPLY  |  `.ping` | Shows your latency. |  No                 |
|`.playerinfo` |  `.pi`   | NO APPLY | `<PlayerName>`   |  `.pinfo [<PlayerName>]` | Display your or another the player information details. |  No                 |
|`.powerup` |  `.pu`   | `<PlayerName> <add/remove> <max hp> <p.atk> <s.atk> <p.def> <s.def>` | NO APPLY   |  `.pu <PlayerName> <add/remove> <max hp> <p.atk> <s.atk> <p.def> <s.def>` | Buff specified player with the specified value. |  Yes                 |
|`.punish` |  `.punish`   | `<PlayerName>` | `<remove(True/False>`   |  `.punish <PlayerName> [<remove(True/False>]` | Manually punish someone or lift their debuff. |  Yes                 |
|`.pvp` |  `.pvp`   | `<PlayerName>` | `<on>|<off>|<top> <PlayerName>`   |  `.pvp [<on>|<off>|<top> <PlayerName>]` | Display your PvP statistics or toggle PvP/Castle Siege state. |  No, Only if PlayerName is specified                 |
|`.save` |  `.sv`   | NO APPLY | `"<Name>"`   |  `.sv ["<name>"]` | Force the server to save the game as well as write OpenRPG DB to a json file.   | Yes              |
|`.shutdown` |  `.shutdown`   | NO APPLY | NO APPLY   |  `.shutdown` | Trigger the exit signal & shutdown the server.   | Yes              |
|`.siege` |  `.siege`   | NO APPLY | `<on>|<off>`   |  `.siege [<on>|<off>]` | Display all players currently in siege mode, or engage siege mode.   | No              |
|`.speed` |  `.speed`   | NO APPLY | NO APPLY   |  `.speed` | Toggles increased movement speed.   | Yes              |
|`.sunimmunity` |  `.si`   | NO APPLY | NO APPLY   |  `.si` | Toggles sun immunity.   | Yes              |
|`.waypoint` |  `.wp`   | `"<Name>"` | NO APPLY   |  `.wp "<Name>"` | Teleports you to the specific waypoint.   | No              |
|`.waypoint set` |  `.wp s`   | `"<Name>"` | NO APPLY   |  `.wp set "<Name>"` | Creates the specified personal waypoint.   | Through configuration              |
|`.waypoint remove` |  `.wp r`   | `"<Name>"` | NO APPLY   |  `.wp remove "<Name>"` | Removes the specified personal waypoint.   | Through configuration              |
|`.waypoint set global` |  `.wp sg`   | `"<Name>"` | NO APPLY   |  `.wp set global"<Name>"` | Creates the specified global waypoint.   | Yes              |
|`.waypoint remove global` |  `.wp rg`   | `"<Name>"` | NO APPLY   |  `.wp remove global"<Name>"` | Removes the specified global waypoint.   | Yes              |
|`.waypoint list` |  `.wp l`   | NO APPLY | NO APPLY   |  `.wp list` | Lists waypoints available to you.   | No              |
|`.worlddynamics` |  `.wd`   | NO APPLY | `<faction>`   |  `.wd [<faction>]` | List all or specific faction stats.   | No              |
|`.worlddynamics ignore` |  `.wd ignore`   | `<NpcPrefabName>` | NO APPLY   |  `.wd ignore <NpcPrefabName>` | Ignores a specified mob for buffing.   | Yes              |
|`.worlddynamics unignore` |  `.wd unignore`   | `<NpcPrefabName>` | NO APPLY   |  `.wd unignore <NpcPrefabName>` | Removes a mob from the world dynamics ignore list..   | Yes              |
|`.worlddynamics save` |  `.wd save`   | NO APPLY | NO APPLY  |  `.wd save` | Save to the json file.   | Yes              |
|`.worlddynamics load` |  `.wd load`   | NO APPLY | NO APPLY  |  `.wd load` | Load from the json file.   | Yes              |
