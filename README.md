# Black Reaper’s Core Neonwake

**Windows x64 setup guide for Neonwake 0.2.0-dev**  
Zenless Zone Zero • Steam Global 3.4.0 • America • English • Data revision D21286084

Neonwake runs a local game server on the same Windows PC as your game. It keeps your progress in a separate local save. This guide walks through your first launch, how to tell when the game connects, and how to check that your progress survived a restart.

> [!IMPORTANT]
> **Check your client before downloading.** You need your own game installation and a compatible client setup that already supports selecting a local server. The standard Steam launcher has no Neonwake server selector. The two configuration files below go on the server side. They cannot add that option to Steam. If you only have the regular Steam installation, you can check the server files, but you will need a compatible client before you can play.

[Downloads](#2-download-three-files) · [First launch](#7-start-the-server) · [Play again](#playing-again) · [Fix a problem](#troubleshooting) · [Back up a save](#back-up-your-save)

## 1. Check your PC and find the game

1. Press **Windows + I** to open Settings. Select **System**, then **About**. Under **System type**, check for a 64-bit operating system and an x64-based processor.
2. Open **Steam** and go to **Library**. Right-click **Zenless Zone Zero** and choose **Manage** → **Browse local files**. You can also use **Properties** → **Installed Files** → **Browse**.
3. In the File Explorer window that opens, find `ZenlessZoneZero.exe`. If it is inside another folder, open that folder.
4. Turn on file extensions so you can see the ends of filenames. In Windows 11, select **View** → **Show** → **File name extensions**. In Windows 10, open the **View** tab and check **File name extensions**.
5. Look for `version_info`. Open it with Notepad and check for `OSPRODWin3.4.0`. Close it without saving. The server will check the installed game data in step 6. A game update can change that data even when the version number looks the same.
6. In the folder containing `ZenlessZoneZero.exe`, press **Alt + D**, then **Ctrl + C**. Paste the path into a blank Notepad window with **Ctrl + V**. Keep this path for later. We’ll call it the **game folder**.

**Ready to continue?** You should have a path that opens a folder containing the game executable. A desktop shortcut or a path ending in `.exe` won’t work as the folder path.

## 2. Download three files

Click each filename in the table once. The ZIP comes from the [Windows release](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/releases/tag/v0.2.0-dev) under **Assets**. The other two links point to the matching files in the repository. If GitHub opens a file page, click **Download raw file** near the upper right.

| Download | What to do with it |
| --- | --- |
| [Neonwake-0.2.0-dev-Windows-x64.zip](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/releases/download/v0.2.0-dev/Neonwake-0.2.0-dev-Windows-x64.zip) | Extract this archive in step 5. It contains the compiled server and C# source. |
| [LocalProtocol.json.gz](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/raw/0535a50dc16da0c29af29eb49704995e6751e3bf/LocalProtocol.json.gz) | Keep compressed. This supplies the local protocol settings for the specified build. |
| [Shield.json.gz](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/raw/0535a50dc16da0c29af29eb49704995e6751e3bf/Shield.json.gz) | Keep compressed. This supplies the matching startup settings. |

**Already downloaded an earlier pair?** Move the old files to a separate folder first. Use both corrected files together. A browser may add `(1)` to a duplicate filename. Check the full names before starting the server.

GitHub also lists two automatic **Source code** downloads. For this walkthrough choose the Windows ZIP above. The compiled build runs without Visual Studio, Docker or the .NET SDK.

## 3. Check your downloads

This check compares each download with its expected digital fingerprint, called a SHA-256 hash. It helps catch incomplete downloads and older copies.

1. Open the folder containing all three downloads in File Explorer. If you’re unsure where the browser saved them, press **Ctrl + J** in the browser and select the folder icon next to the download.
2. Click the File Explorer address bar, type `powershell`, and press **Enter**. A command window should open in that folder.
3. Copy the following line, paste it into PowerShell, and press **Enter**.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Neonwake-0.2.0-dev-Windows-x64.zip','.\LocalProtocol.json.gz','.\Shield.json.gz' | Format-List Path,Hash
```

4. Compare each **Hash** with the corresponding value below. Uppercase and lowercase letters are equivalent. If any character differs, stop and download that file again. If a path is missing, check the filename and the folder you opened.

| File | SHA-256 |
| --- | --- |
| Windows ZIP | `3e0439c8c05da8a5cb28ae853f06203a328dd72b682746161cc1730f59d7cf99` |
| LocalProtocol.json.gz | `a0b791706aebc305ed5b250b6d260ce583d631fe4550226459c6f7fbc85fa528` |
| Shield.json.gz | `293a09648d3806964adc263105ce43662f70b47b756ceca2f55db8b85a3c9e39` |

Keep Windows security protections on. If security software flags a download, stop. Record the filename, detection name and release version for a report.

## 4. Check or install Microsoft .NET 10

Neonwake uses two Microsoft components to run. You can check both in the same PowerShell window.

1. Type `dotnet --list-runtimes` and press **Enter**.
2. Look for a line beginning with `Microsoft.NETCore.App 10.0.` and another beginning with `Microsoft.AspNetCore.App 10.0.`. The last number may vary. If both are present for x64, continue to step 5.
3. If the command is unrecognized or a line is missing, open [Microsoft’s .NET 10 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). In the latest stable 10.0 release, find **Run apps**.
4. Under **.NET Runtime**, select the **Windows x64 installer** if you’re missing the first line. Under **ASP.NET Core Runtime**, select the **Windows x64 installer** if you’re missing the second. Use the **x64** link in the Windows **Installers** column for each.
5. Open each downloaded installer, follow the Microsoft prompts, and select **Close** when it finishes. Close PowerShell, open a fresh PowerShell window and run `dotnet --list-runtimes` again.

## 5. Put the files in the right place

1. Press **Windows + E** to open File Explorer. Open **Documents**, press **Ctrl + Shift + N** and name the new folder `Neonwake`. Keep it separate from the game folder.
2. Return to the downloads. Right-click `Neonwake-0.2.0-dev-Windows-x64.zip`, select **Extract All**, browse to the folder you just made and select **Extract**.
3. Open the extracted folders until you can see `Check-Neonwake.cmd`, `Start-Neonwake.cmd` and `Neonwake.Connected.dll` together. We’ll call this the **server folder**. Keep the rest of the extracted files in place.
4. Inside the **server folder**, create a folder named `Connection` if one isn’t already there. Open it.
5. In Downloads, hold **Ctrl** and select both `.gz` files. Press **Ctrl + C**. Return to **Connection** and press **Ctrl + V**. Leave both files compressed, even if Windows shows an archive icon.
6. Press **Alt + D**, then **Ctrl + C** in **Connection**. Paste this second path into Notepad on a new line. We’ll call it the **connection folder**.

Check these locations before continuing. For example, if the scripts are in `Documents\Neonwake`, one file should be at `Documents\Neonwake\Connection\Shield.json.gz` and the other at `Documents\Neonwake\Connection\LocalProtocol.json.gz`.

| Location | What you should see |
| --- | --- |
| Game folder | `ZenlessZoneZero.exe` |
| Server folder | Both `.cmd` files, `Neonwake.Connected.dll`, the `Connection` folder and the other extracted files |
| Inside `Connection` | `LocalProtocol.json.gz` and `Shield.json.gz` side by side |

**Check the folder depth.** If opening `Connection` shows another `Connection` folder, move both files up one level. The folder containing the two files should sit directly beside `Start-Neonwake.cmd`.

## 6. Run the setup check

1. Go back to the server folder. Double-click **Check-Neonwake.cmd**. A text window opens.
2. If it asks for the game folder, copy the first path from Notepad, paste it into the window and press **Enter**. If the game was detected automatically, move on.
3. If it asks for the connection folder, paste the second path and press **Enter**. Quotation marks around a folder path are fine. Give it the folder containing the files, leaving the filenames off the end. Pressing Enter at an empty folder prompt stops setup.
4. Look for **5/5 catalog hashes** and then **PASS server preflight only**. The first result means the five game data checks matched. The second means the server could load its inputs.
5. Close the check window when prompted. If a check failed, find the message in [Troubleshooting](#troubleshooting) before moving on.

## 7. Start the server

1. Double-click **Start-Neonwake.cmd** in the server folder. If asked, enter the same game and connection folders. The server can pick up the `Connection` subfolder automatically.
2. At the mode menu, choose a number and press **Enter**. For your first session, select **1** or press **Enter** at this menu for the default.
3. Wait for **Local server ready**. Keep the window open while you play. The game starts separately.

| Choice | Mode | What to expect |
| --- | --- | --- |
| 1 | Progress | Default local save for playing missions, managing inventory and tracking supported achievements. |
| 2 | Earn | A separate save for working on achievements without changing Progress. |
| 3 | Max | A sandbox with all 864 achievement entries already credited. No retroactive payout. |

Each mode has its own save journal. The documented starting roster includes 64 agents, 106 W-Engines and 500 Drive Discs at Inter-Knot level 60 and world level 5. A new local player starts past the opening tutorial.

## 8. Connect and enter the game

1. Leave the server running. Open your compatible client using its own documented launch instructions. Select its **local server** profile. If the client has no local server option, check its documentation before continuing.
2. If the client asks for server settings, use the values below. `127.0.0.1` means this computer. Both programs must run on this PC. Keep your router and firewall settings unchanged.

   | Client setting | Value |
   | --- | --- |
   | HTTP dispatch address | `http://127.0.0.1:12402` |
   | Game server address | `127.0.0.1` |
   | Game server TCP port | `20502` |
   | Region and language used in testing | America and English |

3. Start the game through that client. Selecting America alone only sets the region. The HTTP address above is for the game, so opening it in a browser won’t bring up a sign-in page.
4. If the local profile is active and automatic login fails, select **Log In** once. Wait for the loading message to disappear, then select **Press to Play**. This was the sequence used in the project’s two documented test launches.
5. Press **Alt + Tab** to look at the server window. Look for `INFO HANDSHAKE` with `result=accepted`. This means the server accepted a connection. Return to the game and wait for the city to load. The project’s Progress test reached **Random Play**.

> [!WARNING]
> Stop if you see an unexpected official sign-in or a request for your Steam or HoYoverse password. Keep real account credentials out of Neonwake. Your official progress stays separate.

## 9. Save, exit and check your progress

1. In **Progress**, favorite an agent and note which one you chose.
2. Exit the game normally and wait for it to close.
3. Click the server window, press **Ctrl + C** once and wait for the server to stop.
4. Start the server again, choose **Progress**, then reconnect through the same local client profile.
5. Open the agent list and check for the favorite star. If it’s still there, you’ve verified a save across a full restart.

## Playing again

Open **Start-Neonwake.cmd** → choose the same mode → wait for **Local server ready** → start your compatible client → connect and play. When finished, close the game first and stop the server with **Ctrl + C**. Close both programs before switching modes. Repeat the setup check after a game update or if you move the installation.

## Back up your save

1. Close the game and stop the server.
2. Press **Windows + R**, paste `%LOCALAPPDATA%\Neonwake\Global-3.4` and press **Enter**.
3. Copy the entire **Player** folder to a separate, dated backup folder. Keep all its contents together. It contains your local identity and saves.
4. If a save fails validation, keep a copy of the affected folder before attempting recovery. Use a complete known-good backup and avoid mixing individual files from different saves.

Keep the **Player** folder private. When reporting an issue, leave out account files, tokens, credentials, personal paths and raw saves.

## Troubleshooting

| What you see | What to try |
| --- | --- |
| The download ends in `(1).gz` or `.gz.gz` | Show file extensions. Move older copies out of the way, restore the exact names in step 2 and verify both hashes. |
| The command files are missing | Open the extracted Windows ZIP. Check for a nested folder containing both `.cmd` files. GitHub’s automatic source archives are different downloads. |
| Windows asks what app should open a file | Run the two `.cmd` files from the extracted folder. Leave the `.dll` and both `.gz` files alone. |
| `dotnet` is missing or a framework is missing | Follow step 4. Check both Windows x64 runtime entries in a newly opened PowerShell window. |
| `Game not found` | Browse local files through Steam again. Choose the folder that directly contains `ZenlessZoneZero.exe`, even if it is on another drive. |
| `No folder selected` | Restart the check and paste the requested folder path before pressing Enter. |
| `Missing or invalid local development inputs` | Open the connection folder. Confirm the two exact filenames and compare their hashes. If you extracted either file, download a fresh compressed copy. |
| `Catalog mismatch` or fewer than 5/5 checks | Confirm Global 3.4.0, data revision D21286084 and English resources. If the installed game has updated, wait for a compatible server build. |
| `Cannot lock this profile` or `Port already in use` | Close any other Neonwake session normally. Run one server at a time. For a profile lock, also check that your Windows account can write to the save folder. |
| Server ready, no accepted handshake | Check the client’s local profile and the addresses in step 8. A standard Steam launch alone won’t connect. |
| Handshake accepted, city never loads | Note the last screen and last server message. Report the version, revision, mode and exact step where loading stopped. |
| Progress looks different | Reopen the same mode under the same Windows account. Back up the Player folder before making changes. |

[Report an issue](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/issues) with the server version, game version, mode, step number, expected result and actual message. Remove personal information from screenshots.

## What has been tested

The project’s earlier tests used an existing compatible setup on one Windows PC. A fresh **Progress** player reached Random Play twice, and a favorite survived a restart. Those tests predate this configuration update. A fresh installation with this pair on another PC remains unverified.

This is a development build. Events, guides and City Fund tasks remain incomplete. Full campaign progression and offline startup are unverified. Public multiplayer, cloud saves, real purchases and official account transfers are unavailable.

## Source and credits

Neonwake is an independent community project written in C# for .NET 10. The Windows ZIP includes the corresponding source in `Source`. Developers can install the .NET 10 SDK, open PowerShell in that folder and run `dotnet build Neonwake.Connected.csproj -c Release`.

The project credits Zinni for protocol and world references and ZenlessData for supplemental game data. See the [license](LICENSE), [third-party credits](THIRD-PARTY.md) and [hashing notice](NOTICE-Hashing.txt).
