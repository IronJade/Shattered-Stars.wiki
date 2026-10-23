# FAQ

## About the project

### Do I need the game?

Yes. Shattered Stars contains no game data at all. You need images of your own *Star Ocean: The
Second Story* discs (the PlayStation version, North American release). Every map, model, sound
and line of text is read from those images while you play. Nothing is included with the
download, and nowhere offers the game data.

### Is this an emulator?

No. An emulator runs the original PlayStation program on a simulated console. Shattered Stars
is the game's code rewritten by hand in modern C++, running as a normal PC program. Only the
game's data comes from your discs; none of its original code runs. See
[How the Port Was Made](How-the-Port-Was-Made).

### Is it the same game?

Yes. Hit timing, damage, difficulty and pacing were measured against the original running in an
emulator, and they match. The differences are improvements that don't change how the game
plays: no slowdown, no loading waits, a window of any size, and fixes for bugs in the original.
See [Playing](Playing#whats-different-from-the-console) and
[Bugs Fixed and Quirks Kept](Bugs-Fixed-and-Quirks-Kept).

### Can I finish the game?

Yes. The whole game plays from New Game to the credits: both discs, every field map, every
battle and all 85 private endings.

### Is this related to *The Second Story R*?

No. Shattered Stars is a port of the original PlayStation game, not of the 2023 remake.

### Is it legal?

Shattered Stars contains no code, graphics, sound, text or other data from the game. Its own
code is released under the MIT licence. To play, you supply images made from discs you own;
the laws on making such copies differ between countries, so check the rules where you live.

This project is not affiliated with or endorsed by Square Enix, tri-Ace or Sony Interactive
Entertainment. *Star Ocean* is a trademark of Square Enix. PlayStation is a trademark of Sony
Interactive Entertainment.

### Who makes it?

Shattered Stars is maintained by IronJade. The source is on
[GitHub](https://github.com/IronJade/Shattered-Stars).

## Discs and saves

### Do PAL (European) or Japanese discs work?

Not today. Only the North American discs (SCUS-94421 and SCUS-94422) are supported. The setup
program recognises other releases of the game and tells you so.

### What disc image formats work?

`.cue` with `.bin`, `.iso` and `.img`. CHD, PBP, ECM, CSO, MDS and CCD images can't be read yet,
so convert them to `.cue` / `.bin` first. See
[Installing and Setup](Installing-and-Setup#your-disc-images).

### Do I need both discs to start?

No. Disc 2 is only needed when the story changes discs. If it isn't set up by then, the game
shows the original's "insert disc" screen and waits for you to choose it.

### Will my saves work?

Yes. Saves are byte-compatible with the original's memory card saves. A raw memory card from an
emulator (`.mcd` or `.mcr`) works as it is; a DexDrive save (`.gme`) can be converted in the
setup program. Saves made in Shattered Stars also load in the original game. See
[Playing](Playing#saves-and-memory-cards).

### Where are my saves?

In `memcard1.mcd`, in the settings folder: `%APPDATA%\ShatteredStars\` on Windows,
`~/.config/shattered-stars/` on Linux. Copy that file to back them up.

## Running it

### Which systems are supported?

64-bit Windows, and 64-bit Linux with glibc 2.36 or newer. Both need OpenGL 3.3. There is no
macOS build today.

### Does it work with a gamepad?

Yes. Any gamepad SDL recognises works, and acts as a DualShock: the left stick walks, and the
game's Vibration setting drives the rumble. Every button can be rebound in the setup program.

### Can I play in full screen?

Yes. Choose borderless or exclusive full screen in the setup program, or press F11 or Alt+Enter
while playing.

### Is there widescreen or higher-resolution rendering?

No. The picture is the original's, scaled to fit the window or screen while keeping its shape.
You can turn the PlayStation's colour dithering on or off.

### Where do I download it?

From the [Releases page](https://github.com/IronJade/Shattered-Stars/releases/latest): the Windows zip or the Linux tarball. You can also
[build it from source](Building-from-Source).

## Archipelago and mods

### Does it support Archipelago?

Yes, with the network client built into the game. See [Archipelago](Archipelago).

### Can I mod it?

Yes. Mods change chests, doors, items, shops and enemy stats as the game loads, without
touching your discs, and the setup program's Mods page installs and arranges them. See
[Installing and Managing Mods](Installing-and-Managing-Mods), or [Making a Mod](Making-a-Mod)
to make your own.

## Problems

### The game says my disc isn't right.

Make sure the image is *Star Ocean: The Second Story*, North American release, and that the
right disc is in the right box. The message under each disc on the setup program's Discs page
says what it found.

### My character walks by itself.

Raise the analog stick's dead zone on the setup program's Controls page.

### I found a bug.

Please report it. See [Contributing](Contributing#reporting-a-bug) for what to include.
