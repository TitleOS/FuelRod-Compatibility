# FuelRod Compatibility

Here are the Xbox 360 and original Xbox games people have tried with FuelRod, and how far each one gets. FuelRod
runs them through Microsoft's backward-compatibility emulator, on an Xbox One devkit or a Windows PC. You make the
packages with the tools in [DurangoNuclearReactor](https://github.com/TitleOS/DurangoNuclearReactor).

A game can run well on one platform and badly on the other, so each platform gets its own row. So far, 360 games
have more graphics problems on Windows than on the Xbox One.

360 games on Windows need the `xma` launch option for most of their sound. `make_game.py --pc` adds it.

On Windows, textures, models, shaders and lighting may take a few seconds to load in fully, in every game. Once they do,
it's solid.

## Games

Titles were personally tested on my Ryzen 5 5600G's iGPU with 8GB of shared memory configured in my UEFI. Your results may vary depending on your hardware.
If they do, please file a report following the steps below under **Reporting a game**.

| Game | Title ID | Platform | Status | Notes |
|---|---|---|---|---|
| Marvel: Ultimate Alliance 2 | 4156082F | Xbox One | Playable | Videos, menus, 3D cutscenes and the start of the first level. Saves with a 360 profile (`--profile`), also after a restart. I played only the first minutes |
| Marvel: Ultimate Alliance 2 | 4156082F | Windows | Playable | The first level with the right colours and no lag. Saves and loads with a 360 profile and asks for no sign-in. Sound works too |
| Iron Man | 534507F2 | Xbox One | Playable | With title update 1 (`--include_tu`). Menus, the opening scene and the first level all draw right. I played only the start |
| Iron Man | 534507F2 | Windows | Playable | With title update 1. Gameplay, graphics, menu music, sound effects and voice lines all work. On the first run, the floor can be missing its textures and look transparent for a few seconds. It then loads in and everything is fine, probably because the shader cache is still being built. It also runs with Enrichment (`--enhanced_xam`), and its pop-ups show |
| Minecraft: Xbox 360 Edition | 584111F7 | Windows | Playable | With the title update. The main menu, the tutorial world and the item pictures all draw right. It runs as the trial version. I played only the start |
| Spider-Man: Edge of Time | 415608B2 | Xbox One | Playable, with problems | The graphics have no glitches, but the frame rate drops in spikes, most of all in bigger scenes. I tried it only on an original Xbox One; a One X or Series console may run it better, and nobody has tested one yet |
| Spider-Man: Edge of Time | 415608B2 | Windows | Playable, with problems | The first level and two of the 2099 levels play okay, with the right lighting, fog, shadows and textures, and no lag. Sound works too. The emulator ignores the loop points of sounds, so some looping sounds can stop after one play. I haven't played past those levels |
| X-Men Origins: Wolverine | 41560816 | Windows | Playable | The intro videos, the main menu and the first jungle level, with the right lighting and sound. I played only the start |
| Star Wars: Battlefront III (development build r70217) | | Xbox One | Reaches the menu | Needs `xbdm.xex` as a plugin. Title screen and menus at 30 fps, with controller input. I haven't played a match |
| XeXMenu (homebrew) | FFFF0055 | Xbox One | Playable | Menu, skin, controller, file browser and settings. Its FTP server starts, but a PC can't reach it |
| XeXMenu (homebrew) | FFFF0055 | Windows | Playable | Menu, skin, controller, file browser and settings. The 360's Sign In prompt comes first: A signs in and B closes it. Plugins load (`--plugin`), and their pop-ups show |
| 360 dashboard 2.0.1888.0 ("Blades") | FFFE07D1 | Xbox One | Reaches the menu | `--blades`. All blades with their text, the sign-in panel and Create Profile work. I haven't opened anything from the blades |
| 360 dashboard 2.0.1888.0 ("Blades") | FFFE07D1 | Windows | Reaches the menu | `--blades --pc`. The blades and Create Profile work, with sound |
| Star Trek: Shattered Universe | 544D0010 | Xbox One, original Xbox | Playable | Menus, a save to the hard disk and the first mission. `--widescreen` works |
| Star Trek: Shattered Universe | 544D0010 | Windows, original Xbox | Playable | Runs from `--og` with `--package FuelRod-Sideload-OG-PC`. I only tried it briefly |
| Black | | Xbox One, original Xbox | Reaches the title screen | |
| The Simpsons Hit & Run | 56550015 | Xbox One, original Xbox | Playable | Needs `--texture-check`. Without it, the menus show stale textures |
| The Simpsons Hit & Run | 56550015 | Windows, original Xbox | Playable, with problems | Plays and saves, with sound. Its Bink videos show a white square |
| Original Xbox dashboard | FFFE0000 | Xbox One, original Xbox | Reaches the menu | Its menus work |
| Original Xbox dashboard | FFFE0000 | Windows, original Xbox | Reaches the menu | `--og` with `--package FuelRod-Sideload-OG-PC`. Start the package's `Start.cmd`, which copies the dashboard's drive C: to the emulated hard disk. Memory, Music and Settings all work, and the selected item draws right |
| Star Wars: Battlefront II (original Xbox) | 4C41001A | Windows, original Xbox | Reaches the menu | On my own translation of the XBE, with Microsoft's list of routed hardware reads |

The report form offers every status here except the title screen one.

| Status | Meaning |
|---|---|
| Does not start | The game shows nothing |
| Crashes or hangs before the menu | It gets somewhere, then stops before its main menu |
| Reaches the title screen | The title screen shows, and nobody has gone further yet |
| Reaches the menu | The main menu works, but nobody has got into the game yet |
| Playable, with problems | You can play it, but something is wrong, such as the graphics or the saves |
| Playable | It plays as on a 360 or an original Xbox, as far as anyone has gone |

## Reporting a game

When you try a game, look through the [issues](https://github.com/TitleOS/FuelRod-Compatibility/issues) for it,
by its name or title ID. If nobody has written it up yet, open one with the
[Game report](https://github.com/TitleOS/FuelRod-Compatibility/issues/new?template=game-report.yml) form. That
matters most when the game doesn't start or crashes partway. The form asks for the command you ran and the log, and
I find the fault from those. If someone has already reported the game, add what you saw to their
issue instead of starting a new one.

A report that a game works from start to finish helps me just as much. I can only test a few games myself, and the
issues are how I know which ones run. I add each report to the table above.

Please don't attach game files, `xbdm`, keys or your 360 profile. The profile holds your XUID and gamertag.
