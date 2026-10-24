# Archipelago

Shattered Stars can play *Star Ocean: The Second Story* as part of an
[Archipelago](https://archipelago.gg) multiworld. The network client is built into the game,
so there is no separate client program to run.

> [!IMPORTANT]
> **Open world needs `so2.apworld` 0.1.1** (released with Shattered Stars 0.02.00). With 0.1.0
> (the 0.01.00 release), about 4 in 10 seeds with `world_mode: open_world` can't be finished: a
> ship's landing pass could be placed where only that ship reaches, and a key the story needs
> later could be placed on Hoffmann Ruins or Eluria Colony, which only the story's ships reach.
> In almost every open-world seed, a key could also be left behind for good when the ship sails
> to El.
> If your multiworld has an open-world Star Ocean slot generated with 0.1.0, **generate it
> again with 0.1.1**. The default story mode was never affected: 0.1.1 makes story-mode seeds
> exactly as 0.1.0 did. See [What changed in 0.1.1](#what-changed-in-011).

## What is Archipelago?

Archipelago is a multiworld randomizer. Several players, each playing their own game (and not
necessarily the same game), have the items of all their games shuffled together. A chest in
your Star Ocean game might hold another player's item from a completely different game, and
the item you need might be sitting in someone else's world. When anyone finds an item that
belongs to another player, it is sent to them over the network. Every seed is checked when it
is made, so it can always be finished.

Some terms used below:

| Term | Meaning |
|---|---|
| **World** | One game's part of the multiworld. "This world" means Star Ocean: The Second Story |
| **Location** or **check** | A place that gives an item: a chest, a gift, a boss, and so on |
| **Seed** | One generated multiworld. Each Star Ocean player gets a seed file (`.apso2`) for Shattered Stars |
| **Slot** | Your place in the multiworld, identified by your slot name |
| **YAML** | The text file with your options, read by the generator |
| **`.apworld`** | The plugin that teaches Archipelago about this game |
| **Progression item** | An item that the logic may require to reach other locations |
| **Filler** | An item nobody needs to finish, such as a recovery item or a little Fol |

## What you need

- **Shattered Stars**, set up with your own disc images of the North American, European, French
  or German release (see [Installing and Setup](Installing-and-Setup)). One seed works with any
  of them, so the players of a multiworld can each use their own release.
- **Archipelago 0.6.8 or newer**, from [archipelago.gg](https://archipelago.gg).
- **This world's `.apworld` file** (`so2.apworld`) and its options template
  (downloaded as `Star.Ocean.The.Second.Story.yaml`), attached to each
  [release](https://github.com/IronJade/Shattered-Stars/releases/latest) beside the game's packages. They can also be built from source
  ([Building from Source](Building-from-Source#the-apworld)).

This is a custom world: it works with any Archipelago install but is not yet part of
Archipelago itself, so the archipelago.gg website doesn't list it.

## What gets randomized

**Always:** every chest (311) and every gift site (101) holds an item from the multiworld
instead of its original contents. A gift site is anything that hands you an item or Fol outside
a chest: a scene, a Private Action, a prize table.

**The story's key items are never shuffled.** They are story flags rather than objects, so the
story always carries on, whatever you find.

**Optionally**, four more kinds of locations:

| Kind | Count | Option |
|---|---|---|
| Defeating a boss | 41 (13 of them in the Cave of Trials) | `boss_checks` (on by default) |
| A party member joining you | 18 | `character_items` |
| The first time an enemy type drops anything in a random encounter | 89 | `drops_as_checks: first_drop` |
| Buying a shop slot for the first time | up to 550 (98 sell something no other shop does) | `shuffle_shops: specials` or `full` |

Shop slots never hold progression items: prices can run into the tens of thousands of Fol, so
nothing the story needs is ever behind a purchase.

78 chests and 3 gifts are in the Cave of Trials, which only takes part with `cave_of_trials`.

## The goal

The goal is always **defeating Indalecio**, the final boss, in Fienal. There are two versions of
the fight (the second, harder one follows an earlier scene with Filia), and winning either
completes your game. The `goal` option has only this one choice today.

With `cave_of_trials` on, the Cave of Trials becomes extra, very hard optional content after
the late-game save point, with its own chests, gifts and bosses. It doesn't change the goal.

## Items

- **Equipment and consumables.** Most items are ordinary game items. Weapons, armour and a few
  other strong item ranges count as *useful*; everything else is filler. The filler item is
  **Blueberry**.
- **Fol.** Many gift sites and some chests give bundles of Fol. These are filler.
- **Characters**, with `character_items` on. See [Party members](#party-members).
- **Traps**, with `traps` above 0%. That share of the filler becomes traps:

  | Trap | Effect |
  |---|---|
  | Ambush Trap | Your next free step on a map with random encounters starts a battle |
  | Fol Loss Trap | You lose 10% of your Fol |
  | Poison Trap | Poisons your active party |
  | Paralysis Trap | Paralyzes one active party member |
  | Stone Trap | Turns one active party member to stone |

- **Area keys**, with `world_mode: open_world`. 35 keys, each named after an area ("Salva
  Pass", "Fienal Pass" and so on), unlock that area's entrances on the world map. They are
  progression items.

## Missable locations

Some locations can be missed for good. The `missable_locations` option decides what happens to
them:

| Kind of location | `exclude` (default) | `include` | `remove` |
|---|---|---|---|
| Closed off by the story moving on (a scene in a chapter window, a town that changes too much to revisit) | Holds only filler | An ordinary location; don't be late | Left out of the world |
| Depends on a choice that rules out another location (an optional member's scene, a Private Action, a side quest, a fight you may lose, a join site, or a Claude-only or Rena-only location when `protagonist` is `any`) | Holds only filler | Holds only filler | Left out, except join sites |

Choice-dependent locations always hold filler, because two of them can rule each other out.
Join sites are never removed, because they are how members join with `character_items` on.

## Party members

With `character_items` on, **Celine, Bowman, Precis, Ashton, Opera, Ernest, Chisato, Leon and
Dias** become items instead of joining at their story scene. The scene where they would join for
good becomes a location with its own shuffled item. A member joins once their item has arrived
and there is room in the party.

- Leon can join as an item only in Claude's game, and Dias only in Rena's. In the other game,
  or with `protagonist: any`, neither is offered as an item.
- Some members compete for one party slot: you get one of Bowman or Precis (Precis rules
  Bowman out), and one of Ashton or Opera with Ernest (Ashton rules Opera out; Ernest only comes
  with Opera).
- Celine and Chisato always join when `character_items` is on.
- Claude or Rena, Noel, and the current protagonist's own story members join through the story
  as usual. They are never shuffled.

## Expel

Expel is never permanently lost:

- In `open_world`, the old man in Fun City's arena can take you back to Expel at any time
  (`expel_teleporter`, on by default). Fun City lies on a different island of Energy Nede from
  Central City, so you reach him once the Synard flies.
- In story mode, the same character reopens it, as Virtual Expel, once you have saved at the
  game's last save point.

With `expel_progression` off, no other player's progression items are placed in Expel. This
world's own area keys that the Expel story needs can still be there, since the story collects
them before Expel closes behind you.

## Options

| Option | Choices | What it does |
|---|---|---|
| `goal` | `final_boss` | Defeat Indalecio (the only choice today) |
| `world_mode` | `story` (default), `open_world` | `open_world`: the 35 area keys lock the world map's entrances until you find them |
| `expel_teleporter` | on (default), off | Open world only: once the Synard flies, Fun City's arena takes you back to Expel. Off: Expel reopens only at the late-game save point, and until then holds only non-progression items and this world's own area keys |
| `shuffle_shops` | `off` (default), `specials`, `full` | Turns shop slots into locations. `specials`: the 98 slots that sell something unique to their shop. `full`: every slot of every shop a script opens. Never progression |
| `protagonist` | `any` (default), `claude`, `rena` | `claude` or `rena` starts that story and leaves the other one's locations out. With `any`, both exist, but a location that belongs to only one story holds filler |
| `missable_locations` | `exclude` (default), `include`, `remove` | See [Missable locations](#missable-locations) |
| `expel_progression` | on (default), off | Off: keep other players' progression items out of Expel |
| `cave_of_trials` | off (default), on | Adds the Cave of Trials, a very hard post-game dungeon, with its chests, gifts and bosses |
| `boss_checks` | on (default), off | Defeating a boss (story, side quest or Cave of Trials) is a location. Indalecio is the goal, never a location |
| `character_items` | off (default), on | Party members join through items. See [Party members](#party-members) |
| `drops_as_checks` | `off` (default), `first_drop` | The first time each enemy type drops anything in a random encounter, that drop is a location |
| `traps` | 0 to 100 (default 0) | The percentage of this world's filler replaced by traps |
| `exp_multiplier`, `fol_multiplier` | 1 to 10 (default 1) | Multiplies the EXP or Fol a battle awards |
| `encounter_rate` | 0 to 200% (default 100) | How often random encounters happen. 0 turns them off |
| `death_link` | off (default), on | See [DeathLink](#deathlink) |

With every option at its default, the game plays like the original apart from the shuffled
chests, gifts and boss checks.

## DeathLink

With `death_link` on, your game is linked to every other DeathLink game in the multiworld. A
death in any of them knocks out your party, and a Game Over in your game sends a death to
everyone else.

**A DeathLink is sent only on a real Game Over**, and never for a death that a received
DeathLink caused.

**A received DeathLink waits for a safe moment.** In free play it knocks out your party at
once. In a menu, a scene or a vehicle ride it waits until you're back in control. In a battle,
the party falls and the Game Over follows. It is dropped during the ending and the credits, and
when you are on the title screen or loading a game.

### The fights you can't win

Five story fights don't end like ordinary battles. They are handled like this:

| Fight | Kind | DeathLink | Boss check |
|---|---|---|---|
| Dias at the Lacour Tournament of Arms | The story lets you lose | Losing sends nothing. A DeathLink received during the fight waits until you're back in free play | Counts when the fight ends, win or lose |
| Shin on the ship to El | The story lets you lose | The same | Counts when the fight ends, win or lose |
| Marsilio's first fight in Fienal | The story lets you lose | The same | Counts when the fight ends, win or lose |
| Shin at the Lacour Front Line | Timed: survive until time runs out | Normal: a wipe is a real Game Over and sends a DeathLink, and a received one knocks out your party | Counts when you survive until time runs out |
| Berle in Eluria Tower | Timed: survive until time runs out | Normal, as above | Counts when you survive until time runs out |

Running away from a fight never counts as a boss check. The goal needs a real victory over
Indalecio.

## Installing the .apworld

1. Download `so2.apworld` and `Star.Ocean.The.Second.Story.yaml` from the
   [latest release](https://github.com/IronJade/Shattered-Stars/releases/latest).
2. Copy `so2.apworld` into the **`custom_worlds`** folder of your Archipelago installation. If
   an older `so2.apworld` is there, replace it.
3. Make sure there is only one copy of the world: not one in `custom_worlds` and another
   (or an unpacked `so2` folder) in `worlds`. Archipelago refuses to load the same game twice.

### What changed in 0.1.1

Version 0.1.1 of the world (with Shattered Stars 0.02.00) changes open world only. Story mode,
the item pool, and the location names and ids are the same as in 0.1.0.

- **Two ship landings were missing from the logic.** The Lacour continent is reached only by
  the Herlie ship, which lands at Port Hilton (the Hilton Pass opens it), and Hoffmann Ruins
  only by the Hilton ship, which lands on its beach (the Map 231 Pass). 0.1.0 could put the
  Hilton Pass in Lacour Castle, or the Map 231 Pass in Hoffmann Ruins: places you can't reach
  without those very keys. 0.1.1 asks for the landing's key in every area reached by ship.
- **The teleporter doesn't reach Expel's islands.** Fun City's old man takes you back to
  Expel, where you can walk the Cross continent and take the Herlie ferry to the Lacour
  continent, but not reach Hoffmann Ruins or the El continent, which only the story's ships
  reach. 0.1.0 counted Hoffmann Ruins' 26 chests and Eluria Colony's 2 gifts as reachable again,
  so they could hold another player's progression, or a key needed after the disc change that
  was lost for good if you hadn't picked it up. In 0.1.1 they hold only the Expel story's own
  keys, which you collect before Expel closes.
- **The ship to El waits for the El passes.** After the battle at the Lacour Front Line, the
  meeting at the Front Line starts a chain of scenes that ends at sea: once you are on El, the
  Cross and Lacour continents and Hoffmann Ruins stay out of reach until much later. 0.1.0 could
  leave the El Beach, Eluria or Eluria Tower Pass back there. Now the logic puts those passes
  where you can still get them before you sail, and the game doesn't start that meeting until
  you hold all three: walking into it shows "El Beach Pass needed to sail" for each one you're
  missing, and you can go and fetch them first.
- **The teleporter needs the Synard.** 0.1.0 counted on Fun City's teleporter from your first
  walk on Energy Nede. With `expel_teleporter` and `expel_progression` both on (the defaults),
  other players' progression can sit in Expel until the Synard flies, so the ship to El also
  waits for the North City, Noel's House and Red Crystal Passes, which the story needs before
  then.
- **No walking out of Central City or Noel's House too early.** The story brings you into both
  without going through their entrance. Until the story is done there, their exit asks for that
  area's pass ("Central City Pass needed to leave"), so you can't lock yourself out on an island
  you can't leave yet.

The fix was proven with the world's tests, Archipelago's general tests, a 96-seed batch with
no error (with 0.1.0, 44 of its 114 open-world slots had an unreachable key, and 110 had an El
pass you could sail away from), the late-game, teleporter and voyage proofs, and end-to-end
games in Shattered Stars against a local server, on the North American, European and French
discs.

## Making your YAML

**With a form (easiest).** With `so2.apworld` installed, open the Archipelago Launcher and
choose **Options Creator**. Pick *Star Ocean: The Second Story*, set each option with buttons
and sliders (every option shows its description), and export the YAML. If the world is
later accepted into Archipelago itself, archipelago.gg will also offer a Player Options
page for it in the browser.

**By hand.** Start from the template, `Star Ocean The Second Story.yaml`, and set the options you want. The
game's name contains a colon, so it must be quoted, as the template already does. A short
example:

```yaml
name: YourName
game: 'Star Ocean: The Second Story'
requires:
  version: 0.6.8
'Star Ocean: The Second Story':
  world_mode: open_world
  boss_checks: 'true'
  character_items: 'true'
  shuffle_shops: specials
  traps: 10
  death_link: 'false'
```

Put the finished YAML wherever your group collects player files, for example the `Players`
folder of your Archipelago installation.

## Generating

Generate the multiworld as you would for any Archipelago game, using Archipelago's own
generator on a computer that has the `.apworld` installed. The result is a zip file. Inside it,
each Star Ocean player has a seed file ending in **`.apso2`**: that is the file Shattered Stars
reads. Give each player their own.

## Hosting or joining

Host the generated zip the way your group normally does: locally with Archipelago's own server,
or on a hosting site that accepts uploaded games. To join, you need from the host:

- the server address, for example `archipelago.gg:38281`;
- your slot name;
- the room's password, if it has one;
- your `.apso2` seed file.

## Connecting

Open the setup program and go to its **Archipelago** page:

<p align="center">
  <img src="https://raw.githubusercontent.com/IronJade/Shattered-Stars/main/docs/images/setup-archipelago.png" alt="The setup program's Archipelago page with a seed file loaded and a server address, slot name and password filled in" width="640">
</p>

1. **Seed:** press **Browse...** and choose your `.apso2` file. Setup checks it at once and shows
   the seed and slot it was made for, or says what is wrong with the file.
2. **Address:** enter the room's server address, such as `archipelago.gg:38281`. A `ws://` or
   `wss://` address works too; use whatever the host gives you.
3. **Slot name:** the box hints at the slot name stored in your seed. Enter your slot name.
4. **Password**, if the room has one. Tick **Show** to check what you typed.

Press **Save & Play**. The game connects when it starts and plays as usual. There is no
separate client window. Checks found while the game can't reach the server are sent later.

## Playing offline

You can also play a seed on your own, with no server: choose the seed on the **Archipelago**
page and leave the **Address** empty. Your locations are shuffled and checked, items from your
own world are given to you, and your checks are kept in your save, to be sent if you later play
with a server.

For a one-off run without changing your settings, start the game with
`--ap-seed FILE` instead. A server, slot and password already saved by setup still apply.

## While you play

- A chest or gift whose item belongs to someone else still plays its original scene, but the
  message names the real item and its owner: "Sent Hookshot to Alice." Your own items read as
  usual, for example "Got Blueberries."
- Items from other players arrive the next time you are free to walk around, with a banner such
  as "Received Revival Card from Alice."

  <img src="https://raw.githubusercontent.com/IronJade/Shattered-Stars/main/docs/images/ap-item-received.png" alt="A banner reading 'Received Blueberries from Bob' over the village of Arlia" width="560">

- Each save's Archipelago progress is kept in a small file beside the memory card (for example
  `memcard1.slot03.ap.json`), so the card itself stays compatible with the console.
- On the French and German discs, these messages use the game's own font. A symbol it doesn't
  have, in a player's or an item's name, shows as a similar character or a space.

## Troubleshooting

| Problem | What to do |
|---|---|
| "Did not load ... as its game ... is already loaded." | The world is installed twice. Keep one copy only, in `custom_worlds` |
| Setup won't accept your disc image | The North American, European, French and German discs work, both from the same release; Japanese discs don't yet. See [Installing and Setup](Installing-and-Setup#your-disc-images) |
| An open-world seed can't be finished | It was probably generated with `so2.apworld` 0.1.0. Install 0.1.1 and generate again (see [What changed in 0.1.1](#what-changed-in-011)) |
| The connection is refused | Check the slot name and password against what the host gave you. The game reports the server's refusal rather than failing silently |
| Setup says the seed file isn't valid | It isn't an `.apso2` seed, or it is damaged. Get a fresh copy from the generated zip |
| You don't receive items | Items arrive in free play, not during scenes, menus or battles |

## For developers

The seed format, the client's design and the world's logic are documented in the repository:
[docs/ap/seed_format.md](https://github.com/IronJade/Shattered-Stars/blob/main/docs/ap/seed_format.md),
[docs/ap/apworld.md](https://github.com/IronJade/Shattered-Stars/blob/main/docs/ap/apworld.md)
and the world's source in
[apworld/so2](https://github.com/IronJade/Shattered-Stars/tree/main/apworld/so2). Entrance
shuffle is designed but not built yet.
