# Dragon Warrior 2 Randomizer

A randomizer for Dragon Warrior II (NES). This repo picks up where [gameboy9's original Dragon Warrior 2 Randomizer](https://github.com/gameboy9/DW2Randomizer) left off: same randomizer and same flags, now maintained here, with fixes and a few new options.

- **Web app:** https://sillydabbit.github.io/dw2randomizer/
- **Windows app:** download the exe from [Releases](https://github.com/sillydabbit/dw2randomizer/releases).

Both need your own Dragon Warrior II (U) ROM. For the same ROM, seed and flags, the web app and the Windows app produce byte-identical ROMs, so checksums line up between racers on the same version.

Every seed has a new checksum in 2.13.0, so racers all need to be on the same version. With the same seed and flags, maps, shops and treasures are the same as in 2.12.0, except that a few seeds now sell a Jailor's Key they were missing. See the [release notes](https://github.com/sillydabbit/dw2randomizer/releases) for details.

## Features
- Adjust enemy attributes to DW2 Remix values. **
- Reduce gold and experience requirements to reduce grinding.
- Randomize the world map
- Easy Search Spots (`s`): rings off the large map's three search spots, each with a bridge leading in, like the small map's.
- Rename the prince and princess to whatever you want.
- Randomize XP/GP gains.
- Randomize equipment powers, as well as who can equip those items.
- Randomize monster stats and zones.
- Outside Rhone, Atlas only ever shows up one at a time. No Early Minibosses (`b`) keeps him out of those areas completely.
- Randomize spell learning and spell powers.  (i.e. Firebal could hit all enemies for 80 damage each)
- Randomize hero statistics
- Randomize shops and treasures (but certain items are guaranteed to be found before they are required)
- Guaranteed Gear (`c`): with randomized shops, Water Flying Clothes, the Falcon Sword and the Shield of Strength are always for sale somewhere.
- Rare Gear Refills (`k`): chests and search spots with the Armor of Gaia, Thunder Sword or Erdrick's sword, armor or shield refill when you come back, even if you already carry one.
- Four Levels Of Randomization (with an option to not randomize at all)
- Pick any seed from 0 to 2,147,483,647 (over 2 billion), so racers can play the same seed.
- Super speedy battles!
- Mysterious Hat options: choose how much the hat cuts spell MP costs in battle and, separately, outside battle (Off, 25%, 50% or 75%; the original game is 25% in battle and Off outside).
- Menu wrap: pressing up on the top choice of a menu jumps to the bottom one, and down on the bottom jumps to the top.
- Bonk sound (`n`): plays a bump when you walk into something.
- Lottery Tickets no longer come free with a purchase or from monsters. Chests and item shops can still have them.
- Prologue automatically skipped.  The game now starts, albeit a bit awkwardly, with the soldier limping into Midenhall's Throne Room.
- All party members are revived with full HP and, with all three characters, MP on a party wipe(AKA ColdAsACod), regardless of save location. (this normally takes effect at the Rhone Shrine)

** If this is done, Army Ant's XP/GP will increase to 6XP/7GP so they are more in line with other enemies in its class.  Also, Metal Babbles' and Metal Slimes' attributes will change so they have a very high chance of running, in line with other Dragon Warrior games.

## Building
Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download) on Windows. Visual Studio is optional.

The randomizer itself lives in `DW2Randomizer.Core`, a UI-free library shared by the Windows app and the web app. Both produce identical ROMs for the same seed and flags.

### Windows app
```
cd DW2Randomizer
dotnet build -c Release
```

The executable is written to `DW2Randomizer/bin/Release/net452/DW2Randomizer.exe`. It is a single file: the Windows app compiles the `DW2Randomizer.Core` source in directly, so there is no DLL to ship next to it. The app still targets .NET Framework 4.5.2, so existing seeds and flags produce the same ROMs.

### Web app
```
dotnet run --project DW2Randomizer.Web
```

This is a Blazor WebAssembly app. The ROM is read and patched entirely in the browser; nothing is uploaded. `dotnet publish DW2Randomizer.Web -c Release` produces a static site in `bin/Release/net8.0/publish/wwwroot`. Every push to `master` deploys it to GitHub Pages.

## Wishlist
- Figure out a way to adjust the interface so magic can be randomized effectively without UI confusion.
- More map sizes (192x192 and 64x64) alongside the 128x128 small map, to shorten completion time further.
- Add an option to shrink dungeons, also to shorten completion time.  All the tiles are 2x2; they can be 1x1 instead.  The lighthouse is a big obstacle though...
- Randomize dungeons (whoa!)

## Special Thanks
- gameboy9, for creating this randomizer.
- juef, for the 2.10.6a checksum fix.

From gameboy9's original thanks:
- Mcgrew, for his [Dragon Warrior 1 Randomizer](https://github.com/mcgrew/dwrandomizer), the inspiration for this randomizer.  Twitch:  http://www.twitch.tv/mcgrew
- joe73ffdq, for his help in finding ROM addresses to make this possible.
- Vaxherd for providing echoing flute fixes and speed text hacks.
- Highspirits, for being the first to give this a try... and the free advertising.  :)  Twitch:  http://www.twitch.tv/highspirits
- Evilash25, for also testing out the randomizer and finding some bugs that needed squashing.  Twitch:  http://www.twitch.tv/evilash25
