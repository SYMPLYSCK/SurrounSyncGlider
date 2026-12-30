# SurrounSync Hang Glider

![A hang glider](launcher/banner.png)

The Hang Glider from SurrounSync, on its own, for single player.

## Install

With the SurrounDead Mod Launcher (https://github.com/Fabinext/SurrounDead-ModLauncher): pick SurrounSync Hang Glider
and click Install.

By hand: unzip SurrounSyncGlider-<version>.zip into the game's install folder, the one that holds SurrounDead.exe
(Steam: Library > SurrounDead > Manage > Browse local files). If Windows asks to replace UE4SS files you already
have, you can keep yours.

Updating by hand from a version before 1.4.0: delete SurrounDead\Content\Paks\LogicMods\SurrounSyncGlider.pak first
(the pak has a folder of its own now). Keep it if SurrounSync is installed.

It needs UE4SS, which is in the zip.

## Use

Make a Hang Glider at the crafting workbench (12 cloth, 3 rope, 4 metal rods). Carrying it, jump off an edge with 5 m
or more of drop, or jump while running down a hill, and it opens by itself. A jump on flat ground stays a jump. Walked
off an edge without jumping? Press Jump in the air and it opens. Look down to dive, up to flare. Jump again, land, swim or die
and it closes. Why it didn't open is in SurrounDead\Binaries\Win64\SurrounSyncGlider_log.txt.

## With SurrounSync

SurrounSync already has the glider, in co-op too. With SurrounSync installed and on, this mod stays off by itself.

## Remove

With the launcher: Uninstall. By hand: delete the folders SurrounDead\Binaries\Win64\ue4ss\Mods\SurrounSyncGlider and
SurrounDead\Content\Paks\LogicMods\SurrounSyncGlider.

## New in 1.4.0

- For SurrounDead build 27708476
- One jump off an edge or down a hill opens the glider, no second press in the air
- The Hang Glider and its recipe load without BPModLoaderMod
- Says which file is missing when the glider can't open
- Its model has a folder of its own: removing SurrounSync or this mod no longer takes the other one's glider
- Can be installed with the SurrounDead Mod Launcher
