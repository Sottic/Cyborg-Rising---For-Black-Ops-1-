# Install Cyborg Rising v1.2

**Black Ops Zombies · Plutonium T5 on Windows · Solo**

Cyborg Theatre and Outpost both run from **Zombies Fusion**. The two maps share the same weapons, scripts and settings. No separate Rise download is needed.

## Get the game files

Use your PC copy of Black Ops with Plutonium T5. Download [Cyborg-Rising-BO1-v1.2.zip](https://github.com/Sottic/Cyborg-Rising---For-Black-Ops-1-/releases/download/v1.2/Cyborg-Rising-BO1-v1.2.zip). The optional .sha256 file lets you verify your download. The GitHub source archives only contain documentation.

## Install or upgrade

1. Close Black Ops and Plutonium. Open File Explorer and paste `%LOCALAPPDATA%\Plutonium\storage\t5\mods` into the address bar. Create the `mods` folder if needed.
2. If you have an existing `Zombies-Fusion` folder, move the entire folder to a backup location outside `mods`. Merging folders can leave old scripts active, including three test files from v1.1.1.
3. Extract the release ZIP into a temporary folder. Copy only its **Zombies-Fusion** folder into `mods`. Keep the folder name. Leave Plutonium’s global scripts alone.
4. Check that the following files sit directly in `mods\Zombies-Fusion`. If you see two nested folders named Zombies-Fusion, move the inner folder up a level.

```text
Zombies-Fusion/
    mod.arena
    mod.json
    mod.ff
    zombie_foyer.ff
    zombie_oprise.ff
    32 .iwd archives
    scripts/sp/          11 .gsc files
    video/zombie_foyer_load.bik
```

The installed mod uses about 806 MiB across 49 files. Allow extra space for the ZIP, extraction and any backup.

## Play

Start **Black Ops Zombies** in Plutonium. Open **Mods**, select **Zombies Fusion**, let the menu reload, then open **Zombies → Solo**.

| Map | Console shortcut with Fusion loaded |
| --- | --- |
| Cyborg Theatre, the Art Deco version of Kino | `map zombie_foyer` |
| Outpost | `map zombie_oprise` |
| Original Kino der Toten with its usual Fusion rules | `map zombie_theater` |

Outpost has a comic loading screen. Cyborg Theatre has a movie. You can switch Perk Pops on or off in **Settings → Game → Fusion Options**. Private matches and dedicated servers remain unverified.

## Troubleshooting

If a map is missing, check the folder structure and confirm all three fastfiles came from the same release. If a load fails, include the map name, release version and a screenshot of the first error in your [bug report](https://github.com/Sottic/Cyborg-Rising---For-Black-Ops-1-/issues). Remove any private information from screenshots.

To roll back, close the game and launcher, move this version out of `mods`, and return your backup as `Zombies-Fusion`.
