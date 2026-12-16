# Install Cyborg Rising

**Art Deco Kino · Classic Zombies · December 16, 2026 · Windows / Plutonium T5 Zombies**

[Back to the README](README.md) · [Release and downloads](https://github.com/Sottic/Cyborg-Rising---For-Black-Ops-1-/releases/tag/kino-classic-2026.12.16)

## 1. Get ready

- Use your own PC installation of **Call of Duty: Black Ops** and [set up Plutonium for T5](https://plutonium.pw/docs/install/#t5-black-ops-1). Launch a normal Zombies game once. Close the game and launcher before copying files.
- Allow about **2 GB of free space** for the ZIP and extraction, plus space for any backup. The installed mod takes about 616 MiB across 37 files.
- If you already use Fusion, move the entire existing `Zombies-Fusion` folder somewhere safe **outside** the `mods` folder. Keep it until you have tried this build. Merging two versions can leave old scripts or textures active.

## 2. Download and extract

1. Open the [Classic release](https://github.com/Sottic/Cyborg-Rising---For-Black-Ops-1-/releases/tag/kino-classic-2026.12.16). Under **Assets**, choose **Cyborg-Rising-BO1-Kino-2026.12.16.zip**. The GitHub-generated Source code downloads leave out the playable files.
2. Right-click the downloaded ZIP, choose **Extract All** and open the extracted folder. You should see `Zombies-Fusion`, `README.md`, `INSTALL.md` and `FILES.sha256`.
3. Paste the following path into the File Explorer address bar and press Enter.

   ```text
   %LOCALAPPDATA%\Plutonium\storage\t5
   ```

4. Open **mods**, creating it if needed. Copy just the **Zombies-Fusion** folder into it. Leave the folder name and the contents of `scripts\sp` intact.

The result should look like this, with both fastfiles directly inside the mod folder.

```text
%LOCALAPPDATA%\Plutonium\storage\t5\mods\
└── Zombies-Fusion\
    ├── mod.json
    ├── mod.ff
    ├── zombie_foyer.ff
    ├── Fusion.iwd
    ├── codol_kino_rounds.iwd
    ├── codol_kino_spawn_images.iwd
    ├── … 22 more .iwd files
    └── scripts\
        └── sp\
            └── 9 .gsc files
```

**Quick check** — Paste `%LOCALAPPDATA%\Plutonium\storage\t5\mods\Zombies-Fusion` into Explorer. If you see another folder named `Zombies-Fusion` inside it, move the inner one up a level. Keep every IWD archive intact. No files belong in the Steam game directory or in the global scripts folder.

## 3. Start Art Deco Kino

1. Open Plutonium and start **Black Ops Zombies** (T5). Start with a solo game. Co-op and dedicated servers are unverified for this release.
2. From **Mods**, select **Zombies Fusion** and launch it. Let the main menu reload. Some menus show the folder name `Zombies-Fusion`.
3. Open the [in-game console](https://plutonium.pw/docs/opening-console/) with the key just below **Esc** on most keyboards. Type the command below and press Enter.

   ```text
   map zombie_foyer
   ```

4. Once you spawn, look for the stained-glass sun, the green health bar and **Enemies left**. With the mod loaded, use the same console command whenever you want to start a fresh game.

The [Plutonium T5 mod guide](https://plutonium.pw/docs/modding/loading-mods/#t5) describes the Mods menu and custom map command. The original Kino map ID is `zombie_theater`. This release uses **`zombie_foyer`**.

## First run

Open **Settings → Game → Fusion Options** to set the starting round or change Perk Pops, Rampage Inducer, Free Perk Drops and Bonus Points Drops. Choose **OK** to close the menu.

Rebuild a window and check that the counter falls when a Cyborg dies. Find the power switch at the stage. After switching on, start the teleporter link at the stage, confirm it at the pad in the foyer and return to the stage to travel. Pack-a-Punch is in the projection room. The visit is timed.

## If something goes wrong

| Symptom | First check |
| --- | --- |
| GitHub shows 404 | Check that you are signed in with an account that can open the repository. |
| No mod folder after extraction | Check the ZIP name in step 2. A repository snapshot only contains the guides. |
| Mod missing from the menu | Confirm `mods\Zombies-Fusion\mod.ff` exists. Check for a second folder layer and restart T5 Zombies. |
| Original Kino appears | Load the mod first, then use `map zombie_foyer` from the console. |
| Map missing or scripts fail | Check that `zombie_foyer.ff` sits next to `mod.ff`. Start from a clean extraction and check for other custom scripts loading globally. |
| Missing textures or generic HUD | Check for **25 IWDs** and **9 GSC files**. Keep the IWDs and both fastfiles from the same release together. |
| Brief pause with a Cortex voice line | The horde can stop and look at you during a call. If an enemy stays stuck, record the location, route and round. |

## Optional file check

Download the matching `.zip.sha256` file from the release. In the folder containing the ZIP, run this read-only command in PowerShell.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\Cyborg-Rising-BO1-Kino-2026.12.16.zip').Hash
```

Compare the 64 characters with the first value in the checksum file. Uppercase and lowercase are equivalent. If they differ, download the ZIP again before installing. The included `FILES.sha256` lists the individual mod files relative to the extracted folder.

## Update or remove

Close the game and launcher. Move `Zombies-Fusion` out of the T5 `mods` directory. To update, copy in the new folder as a unit. To go back, restore the previous folder from your backup. To return to stock Zombies, start T5 without loading Fusion. Your base game and player profiles stay in place.
