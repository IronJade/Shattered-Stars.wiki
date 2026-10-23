# Modding

Shattered Stars can change parts of the game as it loads, without touching your disc images.
This page is an overview of what exists today. A full mod manager is being built, and step-by-step
guides will follow once it is ready.

## Patch files

Today's mods are **patch files**: small text files, ending in `.patch`, that change game data
as the game loads it. They can change:

| What | Examples |
|---|---|
| Chests | What a chest gives: a different item, or an amount of Fol |
| Doors | Where a door or map exit leads |
| Items | An item's price, attack, defence, effect, type or sell value |
| Shops | What a shop sells: replace, remove or add an item |
| Enemies | An enemy type's HP, MP, EXP, Fol, speed, drops and drop chances, attack, defence and other stats |

**Your discs are never modified.** Each change is made in memory as the data loads.

**Each change is checked first.** Every line of a patch carries the value the disc is expected
to hold, as well as the new value. The change is made only if the original value is still
there. A patch written for different data is skipped (and noted in the game's log) instead of
corrupting anything.

## Using patch files

1. Put the `.patch` files in the **mods** folder. By default this is `mods` beside `config.ini`
   (`%APPDATA%\ShatteredStars\mods\` on Windows, `~/.config/shattered-stars/mods/` on Linux).
   The setup program's **Mods** page shows the folder, lets you choose another one, and tells
   you how many patch files it found.
2. Start the game. The files are applied in name order.

To play without mods, empty the folder or point the setup program at an empty one. You can also
start the game with `--mods DIR` to use another folder for one run.

## Writing patch files

The `tools/so2_mod.py` script in the source repository reads your own disc image and writes
patch lines for you, filling in the original values from the disc. It needs Python 3.

```sh
tools/so2_mod.py list    DISC.cue MAP                # a map's chests and doors
tools/so2_mod.py chest   DISC.cue MAP FLAG --item ID # make a chest give item ID (or --fol N)
tools/so2_mod.py door    DISC.cue MAP INDEX --to MAP2 --x X --z Z
tools/so2_mod.py items   DISC.cue ITEM               # show an item's fields
tools/so2_mod.py item    DISC.cue ITEM FIELD VALUE   # e.g. item 0x15 price 4321
tools/so2_mod.py shops   DISC.cue                    # every shop's stock
tools/so2_mod.py shop    DISC.cue SHOP INDEX ITEM    # INDEX "add" appends, ITEM 0 removes
tools/so2_mod.py enemies DISC.cue [TYPE]             # enemy stats
tools/so2_mod.py enemy   DISC.cue TYPE FIELD VALUE   # e.g. enemy 4 hp 9999
```

Add `-o FILE` to append the lines to a patch file. A few limits: a chest that holds an item can
only be changed to another item, while a chest that holds Fol can take either; and only doors of
the simple, fixed kind can be retargeted.

### The patch format

One change per line. Numbers can be decimal or `0x` hexadecimal, and `#` starts a comment.

| Line | Changes |
|---|---|
| `script MAP WORD EXPECTED VALUE` | One word of map MAP's event script (this is how chests and doors are changed) |
| `item ITEM FIELD EXPECTED VALUE` | Item ITEM's record, everywhere the game uses it: menus, shops, battles and the field |
| `shop SHOP INDEX EXPECTED VALUE` | Entry INDEX of shop SHOP's stock |
| `enemy TYPE FIELD EXPECTED VALUE` | The stats of every enemy of type TYPE, when a battle loads |

Item fields: `price`, `atk`, `def`, `amount`, `effect`, `type`, `sell`.
Enemy fields: `hp`, `mp`, `exp`, `fol`, `speed`, `drop1`, `drop2`, `atk`, `def`, `int`,
`level`, `eva`, `acc`, `guts`, `drop1_odds`, `drop2_odds`.
Either can also be a byte offset into the record, written `OFFSET[:SIZE]`.

For example, `item 0x15 price EXPECTED 4321` sets item 0x15's price to 4321, where EXPECTED is
the price your disc holds. Let `so2_mod.py` write the lines, so the expected value is always the
one on your disc.

The technical reference for the format is
[engine/src/game/field/mods.h](https://github.com/IronJade/Shattered-Stars/blob/main/engine/src/game/field/mods.h).

## Coming next: the mod manager

A full mod manager is being built. It is planned to bring:

- mod packages, rather than loose patch files;
- turning each mod on or off;
- a load order you control;
- warnings when two mods change the same thing;
- a list of verified mods.

Its design is still in progress, so this page doesn't describe it yet. Guides for making a mod,
installing and managing mods, and submitting a mod to the verified list will be added here when
it is ready.

## Archipelago and mods

An [Archipelago](Archipelago) seed uses the same mechanism: the seed's own patch lines are added
to your world edits while you play it.
