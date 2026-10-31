Here are addresses for globals in the game (separate from the custom Archipelago [settings](settings)).

These can also be found in the [auto-generated python file](<https://github.com/BrinchEbsen/AHT_Archipelago/blob/master/tools/addresses.py>).

## Objectives Array

Type: U32 array of length 16

Address (NTSC): `0x80465c88`<br>
Address (PAL): `0x80466760`

The array of flags for [objectives](overview#objective) (a list of relevant ones found [here](objectives)).

Example algorithm in C to get the state of an objective from a specific hashcode `hash`:

```C
int index = (hash & 0xFFFF) - 1;

int u32_index = index / 32;
int bit_index = index % 32;

u32 value = objectives_array[u32_index];

bool objective_set = (value & (1 << bit_index)) != 0;
```

## Ability Flags

Type U32

Address (NTSC): `0x80465b88`<br>
Address (PAL): `0x80466660`

A set of flags for whether the player has certain abilities or items.

| Bit mask   | Flag description                                                              |
|------------|-------------------------------------------------------------------------------|
| `0x1`      | Double jump + horn dive                                                       |
| `0x4`      | Hit point upgrade                                                             |
| `0x10`     | Pole spin                                                                     |
| `0x20`     | Ice breath                                                                    |
| `0x40`     | Electric breath                                                               |
| `0x80`     | Water breath                                                                  |
| `0x200`    | Double gem                                                                    |
| `0x1000`   | Supercharge                                                                   |
| `0x2000`   | Invincibility                                                                 |
| `0x4000`   | First lock pick purchased - When 0, all items other than lock pick are locked |
| `0x8000`   | Wing shield                                                                   |
| `0x10000`  | Wall kick                                                                     |
| `0x20000`  | Horn dive shockwave upgrade                                                   |
| `0x40000`  | Butterfly jar                                                                 |
| `0x80000`  | Fire breath (custom)                                                          |
| `0x100000` | Glide (custom)                                                                |
| `0x200000` | Charge (custom)                                                               |
| `0x400000` | Swim underwater (custom)                                                      |

Notes:

- The items labelled "custom" are non-vanilla flags implemented into the mod.
- The client doesn't need to touch the double gem flag. When the shop is randomized, double gem can simply be turned on infinitely by enabling the gamestate setting [`infinite_double_gem`](settings#infinite_double_gem).
- The effects of the "first lock pick purchased" flag are only enforced by the "AvailableFlags" in the [shop item struct](settings#xls_shop_items). In the vanilla game, every item other than the lock pick has this flag set, such that they require you to have purchased a lock pick before being bought. Simply leave this flag as 0 in the custom shop items to let the player purchase them anytime.

## Current Breath

Type: S32

Address (NTSC): `0x80465b60`<br>
Address (PAL): `0x80466760`

The currently selected breath. This should not be altered while the player is able to use a breath attack, as it can lead to buggy behavior.

- Fire = 1
- Water = 2
- Ice = 4
- Electric = 8

## Gem Count

Type: S32

Address (NTSC): `0x80465b68`<br>
Address (PAL): `0x80466640`

The player's current amount of gems.

## Total Gem Count

Type: S32

Address (NTSC): `0x80465b6c`<br>
Address (PAL): `0x80466644`

The total amount of gems collected on the save file, not counting any gems spent on the shop.

*Note that this was actually mostly unused and broken in the vanilla game, it has been tweaked in the mod to actually reflect the total gem count on the save file.*

## Lock Pick Count

Type S8

Address (NTSC): `0x80465b70`<br>
Address (PAL): `0x80466648`

The amount of lock picks in the player's inventory.

## Light Gem Count

Type: S8

Address (NTSC): `0x80465bb6`<br>
Address (PAL): `0x8046668e`

The global amount of Light Gems collected on the save file.

## Dark Gem Count

Type: S8

Address (NTSC): `0x80465bb7`<br>
Address (PAL): `0x8046668f`

The global amount of Dark Gems collected on the save file.

## Dragon Egg Count

Type: S8

Address (NTSC): `0x80465bb8`<br>
Address (PAL): `0x80466690`

The global amount of Dragon Eggs collected on the save file.

## Fire Bombs

Type: S8

Address (NTSC): `0x80465b74`<br>
Address (PAL): `0x8046664c`

The amount of fire bombs in the player's inventory.

## Ice Missiles

Type: S8

Address (NTSC): `0x80465b78`<br>
Address (PAL): `0x80466650`

The amount of ice missiles in the player's inventory.

## Water Bombs

Type: S8

Address (NTSC): `0x80465b7c`<br>
Address (PAL): `0x80466654`

The amount of water bombs in the player's inventory.

## Electric Missiles

Type: S8

Address (NTSC): `0x80465b80`<br>
Address (PAL): `0x80466658`

The amount of electric missiles in the player's inventory.

## GameLoop State

Type: S32

Address (NTSC): `0x8046f344`<br>
Address (PAL): `0x8046fe1c`

The state of the game's "GameLoop" process. The GameLoop is the general process for running the game logic while playing in a save file. If this value is 3 (Running), the player is playing in a savefile.

## GameLoop Paused State

Type: U8 with bitmask `0x80`

Address (NTSC): `0x8046f378`<br>
Address (PAL): `0x8046fe50`

A flag of the game's "GameLoop" process, which is non-zero when the game is in a paused state (for example, if the pause menu has been opened).
