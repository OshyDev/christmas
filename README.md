<div align="center">
  <img src="https://oshy.mtcore.dk/image.png" alt="OshyDev Christmas Event" width="850" />

  # OshyDev Christmas Event

  **A festive Minecraft event made with Skript**

  *Santa Claus is coming to the city!*
</div>

---

## About

OshyDev Christmas Event adds a seasonal event that server staff can start and stop in game. When it starts, players see a Christmas announcement, snow particles, a Santa encounter, a custom advancement, and a one-time gift roll. The script also places a small patch of temporary snow around the host.

The event was written for Minecraft servers running **Skript**. It uses English messages and the permission `oshychrist.allow`.

## Features

- Start and stop the event with commands.
- Show the event author and current status.
- Announce that Santa Claus is coming to the city.
- Display repeating snowflake particles near players in the event world.
- Add temporary snow around the player who starts the event.
- Show Santa Claus and reindeer as a flying display.
- Optionally create a player NPC using Citizens, FancyNpcs, or ZNPCsPlus.
- Give players the custom **You Met Santa Claus!** advancement.
- Give each player in the event world one Christmas gift when the event starts.

## Requirements

- A Java Minecraft server supported by your installed Skript version.
- [Skript](https://github.com/SkriptLang/Skript/releases).
- The datapack included in this repository, installed in the target world.
- Optional: one supported NPC plugin: Citizens, FancyNpcs, or ZNPCsPlus.
- Permission `oshychrist.allow` for players who manage the event.

The player starting the event also needs permission to create and remove NPCs in the selected NPC plugin. LuckPerms can grant the Skript permission, for example:

```text
/lp group admin permission set oshychrist.allow true
```

Adjust `admin` to the group you use.

## Installation

1. Copy `christmas.sk` into the server's `plugins/Skript/scripts/` folder.
2. Copy the `christmas_datapack` folder into the `datapacks` folder of the world where the event will run. For example:

   ```text
   <server>/<world>/datapacks/christmas_datapack/
   ```

3. Make sure `pack.mcmeta` is directly inside `christmas_datapack` and the advancement file is at:

   ```text
   christmas_datapack/data/oshychrist/advancement/met_santa.json
   ```

4. Run `/reload` or restart the server to load the datapack. Check the console for datapack format or advancement errors.
5. Run `/sk reload christmas` to load the Skript file.
6. Give trusted event staff the `oshychrist.allow` permission.

Minecraft datapack formats change between game versions. If the server reports that the pack format is unsupported, update the `pack_format` value in `christmas_datapack/pack.mcmeta` to the value for your Minecraft version.

## Commands

| Command | Description |
| --- | --- |
| `/christmas` | Shows the author, event status, and basic command help. |
| `/christmas start` | Starts the event in the command user's world and gives eligible players a gift. |
| `/christmas stop` | Stops the event, removes its temporary entities, and clears the snow it placed. |
| `/christmas npc` | Shows the supported NPC plugin choices. |
| `/christmas npc citizens` | Selects Citizens for the event's player NPC. |
| `/christmas npc fancynpcs` | Selects FancyNpcs for the event's player NPC. |
| `/christmas npc znpcs` | Selects ZNPCsPlus for the event's player NPC. |

Select the NPC plugin before starting the event. The selected plugin must be installed and enabled. The script uses the player skin name `Santa`; the Minecraft account must exist and have the desired Santa skin.

## Gift chances

Each player in the event world receives one gift roll when the event starts:

- **50%:** 8 coal.
- If the coal roll fails, there is a **1% chance on that remaining half** to receive 1 netherite ingot. This is a **0.5% overall chance**.
- Otherwise, the player receives one of these gifts: snowballs, golden apples, diamonds, or emeralds.

## Snow and event area

The script places snow on nearby grass, dirt, or podzol blocks around the event host. It also shows snowflake particles near players in the event world. The placed snow is limited to a small radius to reduce server load, and the script removes those snow blocks when the event stops.

Minecraft's real weather is biome-dependent. The script sets the world to a storm, which produces snowfall in cold biomes and rain in warm biomes. Snowflake particles are a visual event effect; they do not turn every biome into a snowy biome.

## Santa display and NPC plugins

The built-in flying display uses an armor stand and horse entities named as Santa and his reindeer. The optional Citizens, FancyNpcs, or ZNPCsPlus selection creates a separate player NPC using the `Santa` skin. NPC plugins have different creation, skin, movement, and removal commands, so behavior can vary by plugin version and permissions. The player NPC is not the same entity as the flying display.

## Custom advancement

The included advancement is titled **You Met Santa Claus!** and uses a golden apple icon. It is granted to players in the event world the first time the event starts for them. Players who join while the event is active can also receive it.

If the advancement does not appear, check that the datapack was installed in the correct world's `datapacks` folder and that `/reload` completed without errors. You can inspect loaded datapacks with `/datapack list`.

## Troubleshooting

### `/christmas` is unknown

Confirm `christmas.sk` is in `plugins/Skript/scripts/`, then run `/sk reload christmas` and check the console for syntax errors.

### The NPC is not created or has no skin

Confirm the selected NPC plugin is installed and enabled. The player running `/christmas start` needs that plugin's NPC creation and skin permissions. Verify that a Minecraft player named `Santa` exists and has the intended skin. NPC command syntax can change between plugin versions.

### The weather is rain instead of snow

Move the event to a cold or snowy biome. Vanilla Minecraft selects rain or snow based on the biome; a storm alone cannot make warm biomes snow.

### Snow is not placed

The script places snow only above grass, dirt, or podzol where the space above is air. It does not cover every block in the world.

### Skript reports an error

Check the first Skript error line in the console; the rest of a Java stack trace often only shows where the error propagated. Include your Minecraft version, Skript version, enabled NPC plugin and its version, and the complete first error message when asking for help.

## Credits

Created with care by **OshyDev**.

- X/Twitter: `@oshydev`
- Roblox: `@oshydev`
- Discord: `oshymc`

<div align="center">
  <img src="https://oshy.mtcore.dk/image.png" alt="OshyDev" width="500" />

  **Thanks for using the OshyDev Christmas Event!**
</div>
