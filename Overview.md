This mod implements several features and patches to allow an external archipelago client to monitor and make changes to the game's state and enable/disable certain features.

It also disables behavior such as collectables increasing a tally on the HUD, so the client has full control over which collectables are given to the player.

## Logging

The client has to know about many addresses to properly interface with the mod, and these addresses are sometimes subject to change for new mod versions. For convenience, these addresses are printed to Dolphin's log window when the game boots. Make sure you have "OSReport HLE" enabled in the log configuration.

## Version Number

The first addresses printed in the log are the addresses for the two 16-bit version numbers for the mod, major and minor.

The major version number is increased whenever an update would break compatibility with the client, like if an address changes. The minor version is increased when an update improves the mod, but doesn't break compatibility with the client.

The client should check the major version number to make sure it's compatible with the mod being used.

## The Patch/Gamestate System

A struct with several [settings](settings) and variables is set up in two places in memory, the **patch** area and the **gamestate** area. The initial settings for the archipelago save is written to the **patch** struct first. Once a new file is started, the settings are copied over from **patch** to **gamestate** by the game, after which the **gamestate** struct is used by the game while the save is being played, and the **patch** area is no longer used for anything. The **gamestate** area values persist in the save file on the memory card.

Certain settings should *only* be set up in the **patch** area, and are not touched in the **gamestate** area while the save is being played.

## Game Terminology

### Hashcodes

Many things in the game are referenced by a hashcode. A hashcode is a 32-bit number which acts as a kind of serial number for a certain asset or whatever else needs to be uniquely identified.

The official hashcodes for Spyro: A Hero's Tail can be found here: <https://github.com/eurotools/hashcodes/blob/main/spyro/albert/hashcodes.h>

As seen in `hashcodes.h`, each hashcode has a label associated with its value. Hashcodes are split into "namespaces", which means the upper bytes determine what "kind" of hashcode it is. For example, hashcodes with a value that starts with `0x01` are file hashcodes (the labels that start with `HT_File`). The lower bytes are an incremental ID for each individual hashcode.

For example, the hashcode `HT_Script_Jump` has the value `0x0400000d`. It is in the namespace `0x04` (Script), and has the ID `0xd`.

### Entity

A 3D model.

### Objective

A persistent flag on the save file that tracks progress, stored in a large [bitfield](game-globals#objectives-array). Each objective is idenfitied by a hashcode in the namespace `0x44`.

## Map Icons

Icons are displayed on the minimap like a sort of built-in poptracker. The client needs UniversalTracker to show which locations are reachable, so map icons are only enabled when `ut_enabled` is `true`.

The appearance of the icons are checkboxes, which change based on the location's corresponding bits in the [location bitfield](settings#location_bitfield). An icon is green when it is reachable (in logic), and red if not. They are checked if they are collected, and unchecked if not.

Notes:

- Icons for fireworks will only be shown if [`fireworks_are_randomized`](settings#fireworks_are_randomized) is `true`.
- Certain icons have been nudged a bit compared to their actual in-game location, in the cases where icons were overlapping too much, or were placed outside the viewable area on the minimap.
- Bosses are locations too, but the boss arenas don't have minimaps. Therefore, the checkbox is placed on the boss barrier in the main level the entrance is in.
- Ball gadget stages don't have minimaps, so a checkbox is placed on the stations that lead to them. The checkbox is green if all locations inside the ball gadget level are reachable, and the checkbox is checked if all locations inside are collected.

## Scanmode (debug)

For the purposes of testing, or if a player finds themselves stuck somewhere, the game's dormant "Scanmode" feature is toggleable in this mod.

Scanmode is this game's version of "noclip", letting you fly freely around the game world and through collision.

To toggle the feature, pause the game and hold both triggers down for 1 second, and you'll hear a "click" sound. While holding the triggers, press B to turn Scanmode on/off. When turned on, you can press Z to enter/exit Scanmode while playing.
