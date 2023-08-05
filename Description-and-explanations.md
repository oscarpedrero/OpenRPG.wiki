# OpenRPG description and explanations.
### Server Only Mod!
A server only mod for RPG systems, which also includes Chat Commands.

## Experience System
Disable the VRising Gear Level system and replace it with a traditional RPG like experience system, complete with exp sharing between clan members.

## Mastery System
- Weapon Mastery
> Mastering a weapon will now progressively give extra bonuses to the character's stats.
> Weapon mastery will increase when the weapon is used to kill a creature, and while in
> combat to a maximum of 60 seconds. (0.001%/Sec) Spell mastery can only increase and take
> effect when no weapon is equipped.
- Mastery Decay
> When the vampire goes to sleep (offline), all their mastery will continuously decay per 
> minute passed while offline. This decay will keep on counting even while the server is
> offline.

## Ambush System
- Ambush Wanted Level
> A system where every NPC you kill contributes to a wanted level system, if you kill too
> many NPCs from that faction, eventually your wanted level will rise higher and higher.
> The higher your wanted level is, a more difficult squad of ambushers will be sent by
> that faction to kill you. Wanted level will eventually cooldown the longer you go without
> killing NPCs from that faction, space your kills so you don't get hunted by an extremely
> elite group of assassins. Otherwise, if you are dead for any reason at all, your wanted
> level will reset back to anonymous.
```
Note:
- Ambush may only occur when the player is in combat.
- All mobs spawned by this system is assigned to Faction_VampireHunterst for World Dynamics.
```

## PvP System
> Configurable PvP kill serverwide announcement. Kill/Death will also be recorded, and a 
> ladder board for the Top 10 K/D on the server.

- Toggle PvP
> If enabled, players can toggle their pvp status on/off via the pvp command. If their pvp
> status is off, they are excluded from all PvP damage. Your server must be configured as a
> PvP server for the toggle to work, players will otherwise never be able to do any pvp damage
> despite toggling pvp status to be on.
```
Note:
- PvP toggle will be overridden by Hostility Mode if the honor system is active.
```

- PvP Punishments
> Additionally, there's a punishment system which can be used to punish players who kill lower
> level players, which is configurable in the config. The punishment system also has an
> anti-cheese built-in in case the server is not using the EXP system. Purposefully unequiping
> gear to appear as lower level to cheese the punishment system will not work.
```
Note:
Punishment will apply a debuff that reduces player combat efficiency.
* -25% Physical & spell power
* -15 Physical, spell, holy, and fire resistance
* Gear level down (Overridden by EXP system if active)
```

## Honor System
> All vampires start with Neutral honor rank. Killing a vampire with a neutral or positive honor
> rank will deduct some honor points, while killing a vampire with a negative honor rank will
> reward the player with some honor points. Another way to gain honor is by grinding mobs.
> Each mob kill will give 1 honor point. There's a hard limit of 250p/hours gain to prevent grind.
> The honor title is added as a prefix to the player's name. All chat commands which are included
> within RPGMods should still be used without the honor title prefix if a player name is required.
> Other stuff like whispering to other players does require the title prefix to be used.
```
Note 1:
Honor title prefix is not automatically updated for chat messages,
everything else like building ownership and hovering player names
are automatically updated.
Note 2:
For all the mechanics to work correctly, please set your server settings to:
- `Game Mode: PvP`
- `Castle Damage Mode: Always`
- `Player Damage Mode: Always`
```
### Hostility Mode
- `[ON] = Aggressive`
> Can damage any player. No reputation loss will be given to the aggressor when killed.
- `[OFF] = Passive`
> Cannot damage other players with a positive reputation.
### Castle Siege
- `[ON] = Siegable`
> Player castle(s) are now vulnerable, and can damage other sieging player castle(s). Aggressive 
> state is enforced during siege time. Siege mode cannot be exited until a 3 hour window has passed
> since activation. Activating siege mode will also affect your allies.
- `[OFF] = Defensive`
> Exit castle siege mode. Castle(s) are now invulnerable. Player is able to enter passive state
> again.
- `Global Siege`
> In global siege mode, all castles are vulnerable unless the player's honor bonus says otherwise.
> Player aggressive state is not enforced during global siege.
### All Honor Titles
| Title | Requirement | Reward/Kill | Bonus |
| --- | --- | --- | --- |
| Glorious | 10000 | -1000 | Castle(s) is permanently invulnerable. Bonus is negated if allied with Dreaded players. |
| Noble | 5000 | -500 | Castle(s) receive -50% reduced damage. Bonus is negated if allied with Dreaded players. |
| Virtuous | 1500 | -100 | +15% resource gathering. |
| Reputable | 500 | -50 | -25% durability loss. (Does not affect durability loss from combat.) |
| Neutral | 0 | -25 | No additional stats. |
| Suspicious | -1 | 0 | No additional stats. |
| Infamous | -1000 | 10 | Enforced aggressive state. |
| Villainous | -3000 | 50 | -20% damage taken from positive rep vampires. |
| Nefarious | -10000 | 100 | +20% damage dealt to positive rep vampires. |
| Dreaded | -20000 | 150 | Enforced castle siege participation |

## World Dynamics
> Each factions in the world will continously gain strength for every in-game day cycle. Vampires will
> need to regularly cull these factions mobs to prevent or weaken the faction. For each mobs killed,
> the faction growth will be hampered, if enough are killed, the faction may even weaken. Every faction
> strength gain and stat buff can be manually configured, by the server admin via config & json file.

<details>
<summary>Faction Stats Details</summary>

Use [Gaming.Tools](https://gaming.tools/v-rising) to look up NPCs faction.
```json
//-- DO NOT COPY PASTE - JUST EDIT THE FILE BUILD BY THE AUTOMATICALLY
//-- INFO:
//-- - Dynamic value: can and will change during gameplay.
//-- - Static value: will not change during game play.
//-- - FactionBonus: this section is all static.

"-413163549": {
    "Name": "Faction_Bandits",
    "Active": false,        //-- Set to true to activate this faction
    "Level": 0,             //-- Dynamic value.
    "MaxLevel": 0,          //-- Static value. Faction will never go above this level.
    "MinLevel": 0,          //-- Static value. Faction will never go below this level.
    "ActivePower": 0,       //-- Dynamic value. Current active power that will get exported to stored power.
    "StoredPower": 0,       //-- Dynamic value. Once it reach required power, faction level up. If it reach < 0, faction level down.
    "DailyPower": 0,        //-- Static value. Active power will be set to this for every in-game day cycle.
    "RequiredPower": 0,     //-- Static value. Stored power need to reach this value for faction to level up.
    "FactionBonus": {
        "Level_Int": 0,                             //-- Stats bonus that will be given to the faction mobs. Formula: OriginalValue + (Value * Level)
        "HP_Float": 0,                              //-- Leave at 0 to not give bonus. Negative to debuff when level up, buff when level down. Postitive to buff when level up, debuff when level down.
        "PhysicalPower_Float": 0,
        "PhysicalResistance_Float": 0,              //-- Unit will be invulnerable to physical damage if this reach 1
        "PhysicalCriticalStrikeChance_Float": 0,
        "PhysicalCriticalStrikeDamage_Float": 0,
        "SpellPower_Float": 0,
        "SpellResistance_Float": 0,                 //-- Unit will be invulnerable to spell damage if this reach 1
        "SpellCriticalStrikeChance_Float": 0,
        "SpellCriticalStrikeDamage_Float": 0,
        "DamageVsPlayerVampires_Float": 0,          
        "ResistVsPlayerVampires_Float": 0,          //-- Unit will be invulnerable to player if this reach 1
        "FireResistance_Int": 0
    }
}
```

</details>

<details>
<summary>Ignored Monsters</summary>

Use [Gaming.Tools](https://gaming.tools/v-rising) to look up NPCs GUID.
You can add some monster to the ignored list with their Prefab Name.
```json
[
  "CHAR_Undead_Banshee",
  "CHAR_Cultist_Pyromancer"
]
```

</details>


## Command Permission & VIP Login Whitelist
> Commands are configured to require a minimum level of permission for the user to be able to use them.
> When there's no minimum permission set in the command_permission.json, it will default to a minimum
> requirement of permission lv. 100. VIP System, when enabled, will enable the user with permission level
> higher or equal to the minimum requirement set in the config, to be able to bypass server capacity.
```
Permission levels range from 0 to 100.
With 0 as the default permission for users (lowest),
and 100 as the highest permission (admin).
```

## Config
<details>
<summary>Basic</summary>

- `Prefix` [default `.`]\
The prefix use for chat commands.
- `Command Delay` [default `5`]\
The number of seconds user need to wait out before sending another command.\
Admin will always bypass this.
- `DisabledCommands` [default `empty`]\
Enter command names to disable them. Seperated by commas.
- `WayPoint Limits` [default `3`]\
Set a waypoint limit per user.

</details>

<details>
<summary>VIP</summary>

- `Enable VIP System` [default `false`]\
Enable the VIP System.
- `Enable VIP Whitelist` [default `false`]\
Enable the VIP user to ignore server capacity limit.
- `Minimum VIP Permission` [default `10`]\
The minimum permission level required for the user to be considered as VIP.

<details>
<summary>-- VIP.InCombat Buff</summary>

- `Durability Loss Multiplier` [default `0.5`]\
Multiply durability loss when user is in combat. -1.0 to disable.\
Does not affect durability loss on death.
- `Garlic Resistance Multiplier` [default `-1.0`]\
Multiply garlic resistance when user is in combat. -1.0 to disable.
- `Silver Resistance Multiplier` [default `-1.0`]\
Multiply silver resistance when user is in combat. -1.0 to disable.
- `Move Speed Multiplier` [default `-1.0`]\
Multiply move speed when user is in combat. -1.0 to disable.
- `Resource Yield Multiplier` [default `2.0`]\
Multiply resource yield (not item drop) when user is in combat. -1.0 to disable.

</details>

<details>
<summary>-- VIP.OutCombat Buff</summary>

- `Durability Loss Multiplier` [default `0.5`]\
Multiply durability loss when user is out of combat. -1.0 to disable.\
Does not affect durability loss on death.
- `Garlic Resistance Multiplier` [default `2.0`]\
Multiply garlic resistance when user is out of combat. -1.0 to disable.
- `Silver Resistance Multiplier` [default `2.0`]\
Multiply silver resistance when user is out of combat. -1.0 to disable.
- `Move Speed Multiplier` [default `1.25`]\
Multiply move speed when user is out of combat. -1.0 to disable.
- `Resource Yield Multiplier` [default `2.0`]\
Multiply resource yield (not item drop) when user is out of combat. -1.0 to disable.

</details>

</details>

<details>
<summary>PvP</summary>

- `Announce PvP Kills` [default `true`]\
Make a server wide announcement for all PvP kills.
- `Enable Honor System` [default `false`]\
Enable the honor system.
- `Enable Honor Title` [default `true`]\
When enabled, the system will append the title to their name.\
Honor system will leave the player name untouched if disabled.
- `Max Honor Gain/Hour` [default `250`]\
Maximum amount of honor points the player can gain per hour.
- `Enable Honor Benefit & Penalties` [default `true`]\
If disabled, the hostility state and custom siege system will be disabled.\
All other bonus is also not applied.
- `Custom Siege Duration` [default `180`]\
In minutes. Player will automatically exit siege mode after this many minutes has passed.\
Siege mode cannot be exited while duration has not passed.
- `Enable Hostile Glow` [default `true`]\
When set to true, hostile players will glow red.
- `Enable Proximity Hostile Glow` [default `true`]\
If enabled, hostile players will only glow when they are close to other online player.
If disabled, hostile players will always glow red.
- `Enable the PvP Ladder` [default `true`]\
Hmm... well it enables the ladder board in .pvp command.
- `Sort PvP Ladder by Honor` [default `true`]\
This will automatically be false if honor system is not enabled.
- `Enable PvP Toggle` [default `true`]\
Enable/disable the pvp toggle feature in the pvp command.
- `Enable PvP Punishment` [default `true`]\
Enables the punishment system for killing lower level player.
- `Punish Level Difference` [default `-10`]\
Only punish the killer if the victim level is this much lower.
- `Offense Limit` [default `3`]\
Killer must make this many offense before the punishment debuff is applied.
- `Offense Cooldown` [default `300`]\
Reset the offense counter after this many seconds has passed since last offense.
- `Debuff Duration` [default `1800`]\
Apply the punishment debuff for this amount of time.


</details>

<details>
<summary>Siege</summary>

- `Buff Siege Golem` [default `false`]\
Enabling this will reduce all incoming physical and spell damage according to config.
- `Physical Damage Reduction` [default `0.5`]\
Reduce incoming damage by this much. Ex.: 0.25 -> 25%
- `Spell Damage Reduction` [default `0.5`]\
Reduce incoming spell damage by this much. Ex.: 0.75 -> 75%

</details>

<details>
<summary>HunterHunted</summary>

- `Enable` [default `true`]\
Enable/disable the HunterHunted system.
- `Heat Cooldown Value` [default `35`]\
Set the reduction value for player heat for every cooldown interval.
- `Bandit Heat Cooldown Value` [default `35`]\
Set the reduction value for player heat from the bandits faction for every cooldown interval.
- `Cooldown Interval` [default `60`]\
Set every how many seconds should the cooldown interval trigger.
- `Ambush Interval` [default `300`]\
Set how many seconds player can be ambushed again since last ambush.
- `Ambush Chance` [default `50`]\
Set the percentage that an ambush may occur for every cooldown interval.
- `Ambush Despawn Timer` [default `300`]\
Despawn the ambush squad after this many second if they are still alive. Ex.: -1 -> Never Despawn.

</details>

<details>
<summary>Experience</summary>

- `Enable` [default `true`]\
Enable/disable the Experience system.
- `Max Level` [default `80`]\
Configure the experience system max level..
- `Multiplier` [default `1`]\
Multiply the experience gained by the player.
- `VBlood Multiplier` [default `15`]\
Multiply the experience gained from VBlood kills.
- `EXP Lost / Death` [default `0.10`]\
Percentage of experience the player lost for every death by NPC, no EXP is lost for PvP.
- `Constant` [default `0.2`]\
Increase or decrease the required EXP to level up.\
[EXP Table & Formula](https://bit.ly/3npqdJw)
- `Group Modifier` [default `0.75`]\
Set the modifier for EXP gained for each ally(player) in vicinity.\
Example if you have 2 ally nearby, EXPGained = ((EXPGained * Modifier)*Modifier)
- `Ally Max Distance` [default `50`]\
Set the maximum distance an ally(player) has to be from the player for them to share EXP with the player

</details>

<details>
<summary>Mastery</summary>

- `Enable Weapon Mastery` [default `true`]\
Enable/disable the weapon mastery system.
- `Enable Mastery Decay` [default `true`]\
Enable/disable the decay of weapon mastery when the user is offline.
- `Max Mastery Value` [default `100000`]\
Configure the maximum mastery the user can atain. (100000 is 100%)
- `Mastery Value/Combat Ticks` [default `5`]\
Configure the amount of mastery gained per combat ticks. (5 -> 0.005%)
- `Max Combat Ticks` [default `12`]\
Mastery will no longer increase after this many ticks is reached in combat. (1 tick = 5 seconds)
- `Mastery Multiplier` [default `1`]\
Multiply the gained mastery value by this amount.
- `VBlood Mastery Multiplier` [default `15`]\
Multiply Mastery gained from VBlood kill.
- `Decay Interval` [default `60`]\
Every amount of seconds the user is offline by the configured value will translate as 1 decay tick.
- `Decay Value` [default `1`]\
Mastery will decay by this amount for every decay tick. (1 -> 0.001%)

</details>

## Chat Commands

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
|`.powerup` |  `.pu`   | `<PlayerName> <add|remove> <max hp> <p.atk> <s.atk> <p.def> <s.def>` | NO APPLY   |  `.pu <PlayerName> <add|remove> <max hp> <p.atk> <s.atk> <p.def> <s.def>` | Buff specified player with the specified value. |  Yes                 |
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
