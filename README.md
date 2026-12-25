![ELauncher](banner.png)

# ELauncher

ELauncher starts your game exactly the way you set it up: it runs the right program with your chosen
startup options, checks that the files the game needs are in place, shows a splash screen while the
game loads, and can keep track of how long you've played. It's a single small program with nothing
extra to install, and it works on Windows and on Linux (through Steam's Proton or Wine).

## What it does

- **Shows a splash screen** for about 3 seconds while your game starts: your artwork and logo, a
  fade-in and a loading bar. Animated GIF and animated PNG images play too.
- **Starts your game** with the settings you choose, and checks that the files it needs are in place.
- **Counts your playtime** and shows it on the splash screen, for example "127.3 hours played", in
  the language of your system (14 languages, English for the rest).
- **Gets mods working on Linux:** it lets games load ASI mods under Proton and Wine without any
  extra launch options.

## Setting it up

Put `ELauncher.exe` in the game's folder, next to a folder named `ELauncher`. Everything the launcher
uses goes in that folder:

| File | What it's for |
| --- | --- |
| `StartupTarget.txt` | The game to start, e.g. `MyGame.exe` **(required)** |
| `StartupArguments.txt` | Extra options to pass to the game |
| `StartupDependencies.txt` | Files that must be present, one per line. If one is missing, the launcher says so instead of starting a broken game |
| `SplashScreen.mfx` | Your splash screen image (800 × 450) |
| `Logo.mfx` | Your logo (400 × 130, shown at half size in the bottom-left corner) |
| `Icon.ico` | Your window icon for the taskbar and Alt+Tab (the built-in one is used if it's missing or invalid) |
| `RegistryPath.txt` | Turns on playtime counting (see below) |
| `StartupDllOverrides.txt` | Turns on mod loading on Linux (see below) |

Only `StartupTarget.txt` is required; leave out anything you don't need. Images can be PNG, JPG, GIF or
animated PNG, and they're resized smoothly if they're bigger or smaller than suggested.

## Playing on Linux

If the game uses mods, create `StartupDllOverrides.txt` with the DLL that loads them, for example `dsound=n,b`
for an ASI loader named `dsound.dll`. Without it, Wine uses its own version of that DLL and the mods don't load.
Then:

1. In Steam, choose **Add a Non-Steam Game** and pick the launcher, not the game itself.
2. In its **Properties > Compatibility**, force a Proton version.
3. Leave the launch options empty and press Play.

The file has the same format as `WINEDLLOVERRIDES`, one override per line or separated by `;`. Anything that isn't
a valid override is skipped. It applies to the program in `StartupTarget.txt`, so that has to be the one that loads
the mods. Overrides are saved in the Proton / Wine prefix, so deleting the file doesn't undo them; to turn one off
again, set it to `b`, for example `dsound=b`.

## Playtime

To count playtime, create `RegistryPath.txt` with a name for the counter, for example
`SOFTWARE\ELauncher\MyGame`. The launcher then stays quietly in the background while you play and
saves your time every few seconds, so even a crash loses almost nothing. Time while your PC is asleep
isn't counted.
