# Club Owner: 2027

**Own a football club instead of managing it.** A mod for Football Manager 27.

Buy a club, or several. Hire and sack the manager, approve transfers, talk to sponsors, set ticket prices, build a new stadium, run for president, and sell again when the price is right.

**Version 0.1 is experimental.** Keep a copy of your save before you use it.

## What you need

| | Game version | Tested |
|---|---|---|
| **Windows, Steam** | 27.2.1 | Yes |
| **Windows, Epic** | 27.2.1 |Yes |
| **Windows, Game Pass** | 27.2.0 and newer | Yes |
| **Mac, Steam** (Apple chip: M1 or newer) | 27.2.1 | Not in FM on a real Mac yet |

On Mac, only the Steam version works. Intel Macs are not supported. The mod also works on other game versions. If one does not fit, the mod stays off and tells you so.

**Skins:** tested with CTRL, Heffem, Jonukas, Priisek (Sidebar) and WTS.

On Epic, Game Pass and Mac, use a save you do not mind losing, and please report what happens.

## Install

| | Download |
|---|---|
| **Windows** (Steam, Epic or Game Pass) | [**Installer for Windows**](https://github.com/lordkalmus/Club-Owner-2027-Releases/releases/latest/download/Club.Owner.2027.Installer.exe) |
| **Mac** (Apple chip, Steam) | [**Installer for Mac**](https://github.com/lordkalmus/Club-Owner-2027-Releases/releases/latest/download/Club.Owner.2027.Installer.Mac.zip) |

Close FM, open the installer, click **Install**. BepInEx is included; other mods stay.

In FM, load a career and click **Club Owner** in Portal. The first start takes a few minutes. Updates are automatic.

**Blocked the first time?** Windows: **More info → Run anyway**. Mac: **System Settings → Privacy & Security → Open Anyway**.

<details>
<summary>Install by hand on Windows</summary>

You also need [BepInEx 6, build 793 or newer](https://builds.bepinex.dev/projects/bepinex_be) (Unity IL2CPP, Windows x64). Do not replace a newer BepInEx with an older one.

1. Close FM.
2. Download `Club.Owner.2027.0.1.5.1.zip` from the [newest release](https://github.com/lordkalmus/Club-Owner-2027-Releases/releases/latest).
3. Unpack it into the folder that holds `fm.exe`, so that its `BepInEx` folder joins the one already there. On Game Pass that is inside `XboxGames\Football Manager 27\Content`.
4. Start FM, load a career, and click **Club Owner** in Portal, or press **Ctrl+Shift+O**.

</details>

<details>
<summary>Install by hand on a Mac</summary>

BepInEx is already in the Mac download. Update macOS first.

1. Close FM. In Steam, right-click Football Manager 27 → **Manage** → **Browse local files**.
2. Download `Club.Owner.2027.0.1.5.1.Mac.zip` from the [newest release](https://github.com/lordkalmus/Club-Owner-2027-Releases/releases/latest), unpack it, and put the folder `FM27-BepInEx` next to `fm.app`.
3. Open **Terminal**, paste this line and press Enter:

   ```
   cd "$HOME/Library/Application Support/Steam/steamapps/common/Football Manager 27/FM27-BepInEx" && chmod +x run_fm27_bepinex.sh && xattr -dr com.apple.quarantine .
   ```
4. In Steam, right-click Football Manager 27 → **Properties** → **General** → **Launch Options**, and paste this line with your own user name in place of `YOURNAME`:

   ```
   "/Users/YOURNAME/Library/Application Support/Steam/steamapps/common/Football Manager 27/FM27-BepInEx/run_fm27_bepinex.sh" %command%
   ```
5. Start FM from Steam. The first start takes a few minutes. Then load a career and press **Control+Shift+O**, or click **Club Owner** in Portal.

**You already use codexx01's BepInEx?** Keep your folder. Copy only `BepInEx/plugins/ClubOwner2027` and `BepInEx/patchers/ClubOwner2027.Updater.dll` into it.

To play without mods, clear the Launch Options.

</details>

## What you can do

- Buy a club, a part of one, or one together with a consortium; own several, linked in FM, with academy players moving up to your main club
- Run for president of a club owned by its members
- Hire and sack managers and staff, with FM’s own wages and compensation
- Buy, sell and loan players; approve or reject what your manager wants
- Offer contracts with bonuses and clauses
- Search all players by attributes, statistics, value and contract
- Let your Director of Football look for players to buy and sell, from your shortlist and within your limits
- Sell 11 sponsorship rights to real brands
- Set the season's goals and the board's objectives, league title and cups included
- Change your club's name, colours, city and stadium name
- Attend your club's matches
- Invest, take dividends, borrow, set budgets
- Upgrade your club from Amateur to Professional
- See all money in the currency you select in FM
- Set ticket prices, add seats, or build a new stadium
- See your stadium and changing room in 3D
- Own the women's team too
- Decide 193 events, or hand jobs to your staff and go on holiday

In 24 languages. The translations were made with AI: corrections are welcome.

## Updates

The mod looks for a new version on this page when FM starts, and installs it at the next start. Only versions signed by the author are accepted, and the old one is kept. System → Settings turns this off.

## Problems

Press **Ctrl+Shift+R** where you see the problem, or use System → Settings → **Report a Problem**.

The mod asks once whether it may send **crash reports** to the author. A report holds the logs, the mod's settings, the list of your mods and, after a crash, what Windows or macOS recorded about it. It never holds your saves, and your Windows name, PC name, Steam ID and e-mail addresses are taken out. Without your yes, nothing is sent by itself.

**FM does not start on your Mac?** Open an [issue](https://github.com/lordkalmus/Club-Owner-2027-Releases/issues) and add `launch.log`, `fm27_doorstop.log` and `BepInEx/LogOutput.log` from the folder `FM27-BepInEx`. They can hold your Mac user name; take it out first if you do not want it to be public.

## Remove

On Windows, open the installer again and click **Remove**. By hand: close FM and delete these from FM's `BepInEx` folder:

- `plugins\ClubOwner2027`
- `patchers\ClubOwner2027.Updater.dll`
- `ClubOwnerUpdates`

On a Mac that folder is `FM27-BepInEx/BepInEx`. To remove everything there, clear the Launch Options and delete `FM27-BepInEx`.

## Thanks

The Mac loader is by **codexx01** : [FM27 BepInEx for macOS](https://sortitoutsi.net/content/78080/fm27-bepinex-6-il2cpp-for-macos-apple-silicon-latest-macos-no-game-files-modified). It builds on **sptndc**'s work for FM26. [BepInEx](https://github.com/BepInEx/BepInEx) (LGPL-2.1) and the other parts of the loader belong to their authors and keep their own licences; the loader's source is in its folder.

## Rights

Copyright (c) 2026 lordkalmus. All rights reserved, except for the Mac loader named above. You may install and play it. Please do not upload it elsewhere, and do not copy, rebuild or port it, by hand or with AI tools, without written permission.

Not made or supported by Sports Interactive or SEGA. Football Manager is their trademark.
