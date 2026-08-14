# Spyro: A Hero's Tail Archipelago Mod - Technical Specification

This wiki serves as a reference for developers of this archipelago, or simply those curious about how it works.

## Overview

This mod implements several features and patches to allow an external archipelago client to monitor and make changes to the game's state and enable/disable certain features.

A struct with several settings and variables is set up in two places in memory, the **patch** area and the **gamestate** area. The initial settings for the archipelago save is written to the **patch** struct first. Once a new file is started, the settings are copied over from **patch** to **gamestate** by the game, after which the **gamestate** struct is used by the game while the save is being played, and the **patch** area is no longer used for anything. The **gamestate** area values persist in the save file on the memory card.

The addresses for every setting in both areas are printed to Dolphin's log window when the game boots. Make sure you have "OSReport HLE" enabled in the log configuration.
