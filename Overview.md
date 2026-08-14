This mod implements several features and patches to allow an external archipelago client to monitor and make changes to the game's state and enable/disable certain features.

It also disables behavior such as collectables increasing a tally on the HUD, so the client has full control over which collectables are given to the player.

## Logging

The client has to know about many addresses to properly interface with the mod, and these addresses are sometimes subject to change for new mod versions. For convenience, these addresses are printed to Dolphin's log window when the game boots. Make sure you have "OSReport HLE" enabled in the log configuration.

## Version Number

The first address printed in the log is the address for the 32-bit version number for the mod. The version number is increased whenever an update would break compatibility with the client, like if an address changes.

The client should check the version number at this address to make sure it's compatible.

## The Patch/Gamestate System

A struct with several settings and variables is set up in two places in memory, the **patch** area and the **gamestate** area. The initial settings for the archipelago save is written to the **patch** struct first. Once a new file is started, the settings are copied over from **patch** to **gamestate** by the game, after which the **gamestate** struct is used by the game while the save is being played, and the **patch** area is no longer used for anything. The **gamestate** area values persist in the save file on the memory card.

Certain settings should *only* be set up in the **patch** area, and are not touched in the **gamestate** area while the save is being played.

## Game Terminology

### Hashcodes

Many things in the game are referenced by a hashcode. A hashcode is a 32-bit number which acts as a kind of serial number for a certain asset or whatever else needs to be uniquely identified.

The official hashcodes for Spyro: A Hero's Tail can be found here: <https://github.com/eurotools/hashcodes/blob/main/spyro/albert/hashcodes.h>

As seen in `hashcodes.h`, each hashcode has a label associated with each value. Hashcodes are split into "namespaces", which means the upper bytes determine what "kind" of hashcode it is. For example, hashcodes with a value that starts with `0x01` are file hashcodes (the labels that start with `HT_File`). The lower bytes are an incremental ID for each individual hashcode.

For example, the hashcode `HT_Script_Jump` has the value `0x0400000d`. It is in the namespace `0x04` (Script), and has the ID `0xd`.

### Entity

A 3D model.

### Objective

A persistent flag on the save file that tracks progress. Each objective is idenfitied by a hashcode in the namespace `0x44`.
