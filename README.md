
# Black Reaper’s Core Neonwake

**Game-connected edition · Windows x64 · Steam Global 3.4.0 · America · English**

> **Bring your own compatible client and both connection files.** You need `LocalProtocol.json.gz` and `Shield.json.gz`. Neither file is included.
>
> **If you have only the standard Steam installation, stop here.** We found no custom server address field in the stock launcher or game. Choosing **America** changes the region. It does not connect you to Neonwake. Starting the server and pressing **Play** in Steam will not, by itself, connect the two.
>
> This development package contains the **server only**. It does not install the game, modify Steam, patch the client or redirect its traffic. It does not include a connector, account, private keys or a ready-made connection profile. We verified a fresh player on one PC with an existing compatible connection. Setup on a clean second PC remains unverified.

**[Download Neonwake 0.2.0-dev for Windows x64](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/releases/download/v0.2.0-dev/Neonwake-0.2.0-dev-Windows-x64.zip)** · [Release notes](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Neonwake/releases/tag/v0.2.0-dev) · [SHA-256 checksum](SHA256SUMS.txt)

> The Windows ZIP contains the server and source. It includes no game launcher or .exe file and requires no antivirus exclusions. Verify the ZIP against SHA256SUMS.txt before extraction. If security software flags a file, stop and report the filename, detection name and release version. Keep connection files and account data private.

Choose the **Windows x64 ZIP** under Assets. It includes the compiled server and C# source. GitHub’s automatic source archives contain the repository documentation. This page includes the latest in-game test results and login instructions, added after the tested ZIP was built.

## What you must supply yourself

You need **both** of the following before the server can accept your game.

1. **A compatible client setup on this PC.** It must support this exact Global 3.4.0 protocol and allow a local server through an authorized configuration. Follow that client’s own documentation to select the local server. Neonwake has no button that makes a standard Steam client compatible.
2. **The matching server-side configuration for that setup.** The provider or maintainer of your compatible setup must supply both files below. Keep them in the same private folder on your PC. Leave them compressed and keep the exact names. They are separate from the normal Steam game files.

| Required filename | What it is for |
| --- | --- |
| `LocalProtocol.json.gz` | Connection settings and private server material that must match your compatible client. Keep this file private. |
| `Shield.json.gz` | The corresponding local startup configuration for the same build. |

If you do not have both files, or your client cannot select a local server, **you cannot play with this package yet**. Creating blank files, renaming files from the game, installing .NET again or downloading our older browser preview will not solve that. Never share account files, Steam credentials, a saved login, connection files or private keys in an issue or on Discord.

### Connection settings for a compatible client

| Setting | Value |
| --- | --- |
| Server location | The same Windows PC as the game |
| HTTP dispatch base address | `http://127.0.0.1:12402` |
| Game connection | `127.0.0.1` on TCP port `20502` |
| Game reference | Steam Global `OSPRODWin3.4.0` · data `21286084` · America · English |

Use these values only in a compatible client’s documented server settings. The HTTP address is for game requests. Opening it in Chrome will not display a shop, launcher or sign-in page. Do not enter your official account credentials into Neonwake. Both services listen on this PC only. Leave your router and firewall settings alone.

## About Neonwake

Our team is proud of Neonwake, our private server project for Zenless Zone Zero. We built the gameplay backend and save system from the ground up in C# on .NET 10. A big part of that work was making the game remember what you did. If you favorite an agent, claim a reward, or choose one of two exclusive bundles, that choice needs to be there the next time you play.

The team used Zinni for protocol and world references and ZenlessData for supplemental game data. The existing local installation uses separate client integration software. Neonwake is an independent community project.

## What you need

| Requirement | What to check |
| --- | --- |
| PC | 64-bit Windows with a writable local user folder. |
| Game | Your own Steam Global installation, version 3.4.0, America, English, data revision D21286084. The server checks five catalogs. A newer patch with the same display version can still differ. |
| Runtimes | [Microsoft .NET Runtime 10 x64 and ASP.NET Core Runtime 10 x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Our test used 10.0.3. If both are installed, skip the runtime installation. |
| Local connection | The compatible client setup and two private configuration files listed above. |
| Storage | Keep the complete local player folder together. It holds the starting player, private local account data and your saves. The game installation is separate. |

The server itself needs no browser dashboard, paid account, payment method, public IP, port forwarding, Docker, separate database, Visual Studio, Zig or .NET SDK to run a compiled build. Steam and the game have their own requirements. We have not verified starting the game without internet access.

## Set up and start the server

1. In Steam, find the game in your Library and open its installed files. Locate the folder containing `ZenlessZoneZero.exe`. Check that `version_info` reads `OSPRODWin3.4.0`.
2. In PowerShell, run `dotnet --list-runtimes`. Look for both `Microsoft.NETCore.App 10.0.x` and `Microsoft.AspNetCore.App 10.0.x`. Install any missing x64 runtime from Microsoft.
3. Choose **Extract All** on `Neonwake-0.2.0-dev-Windows-x64.zip`. Use a folder outside the game installation. You should see **Check-Neonwake.cmd**, **Start-Neonwake.cmd**, **Neonwake.Connected.dll** and the other server files together. Run them from the extracted folder. The standalone 0.1.0 browser ZIP is a different project build.
4. Double-click **Check-Neonwake.cmd**. If the server cannot find the default Steam installation, paste the folder containing `ZenlessZoneZero.exe`, then press Enter. Paste the folder containing your two connection files when asked. Use the **folder path**, without a filename. A quoted path is fine. Leaving the prompt blank stops setup.
5. Look for **5/5 catalog hashes** followed by **PASS server preflight only**. This verifies the installed catalogs and checks that the server can load your configuration. It cannot tell whether the client will connect. Close the check window when prompted.
6. Double-click **Start-Neonwake.cmd**. Supply the same folders. You can keep the two configuration files in a private `Connection` subfolder alongside the command files to skip that prompt. Never redistribute that folder. Choose **1** for Progress, **2** for Earn or **3** for Max. Pressing Enter selects Progress.
7. Leave the server window open. **Local server ready** means the server is listening. The game will not start automatically. Start your independently configured client using its own instructions. Select the local connection and America if applicable. If the normal official sign-in appears unexpectedly, stop and check your client setup.
8. On our private test setup the first automatic login failed on both launches. Once you have confirmed your local connection is active, select **Log In** once and wait for the loading message to disappear. Then select **Press to Play**. Stop if you are prompted for official credentials.
9. Watch for **INFO HANDSHAKE** with **result=accepted**. That means the server accepted a game connection. Wait for the city to load before counting the game as playable. To test persistence, favorite an agent, close the game normally, press **Ctrl+C** in the server window, then repeat steps 6 through 8 with the same mode. Confirm the favorite is still there.

There is no need to send us a password, account file, token, player folder or save. A new installation should create its own local identity. Official account progress is separate.

## Choose a local mode

The three modes share a starting roster and keep separate save journals. Each starts with **64 agents, 106 W-Engines, 500 Drive Discs, Inter-Knot level 60 and world level 5**. Fresh refers to a new local save. You won’t start at the official opening tutorial.

| Mode | Starting state and intended use |
| --- | --- |
| **Progress** | Default for tracking gameplay, missions, inventory and supported achievement progress. The new test player started with 30 earned achievements. |
| **Earn** | A second independent journal for earning achievements. The new test player also started with 30. |
| **Max** | A sandbox with all 864 achievement entries already credited. No retroactive payout. |

Close the game and server before switching modes. A favorite saved in Progress should leave Earn and Max unchanged.

## What works and what still needs testing

| Area | Evidence and limits |
| --- | --- |
| New player and saves | On December 18, 2026, a fresh Progress player entered Random Play twice using the 0.2.0-dev server and our existing client connection. Robin’s favorite star survived a full game and server restart. The save checksum matched after both exits. Earn and Max have separate automated checks only. |
| City and menus | The team’s existing integrated setup reached Random Play, the native shop, Notices and training. That setup includes local components the public build lacks. |
| Shop and rewards | Server tests covered simulated exchanges, exclusive Starlit offers, stock, reset timing, Filmgoer choices and duplicate claims. There is no real checkout. Private media configuration is excluded, so video playback is unverified here. |
| Achievements | Automated gameplay scenarios exercised 628 of 864 achievement IDs across different outcomes. Rule tests used simulated inputs for the remainder. Earning all 864 through gameplay remains unverified. |
| Campaign and combat | Selected story routes, HDD jobs, squads and battle results have server tests. A complete campaign, every battle and natural progression from level 1 remain unverified. |
| Events and guides | The main Events panel was empty on the integrated build. The Handbook, Upgrade Guides and Limited Event pages remain incomplete. |
| Daily activities | Errands and Tactics have partial coverage. Higher milestones and training clears still need live checks. City Fund free-track selections have test coverage. Task XP and premium progression remain incomplete. |
| Social and exchange features | Five Inter-Knot posts and read state have backend support. Full eligibility, replies and some exchange prices and limits are missing. No public multiplayer, cloud saves or official account transfer. |

## Saves and recovery

The development build uses `%LOCALAPPDATA%\Neonwake\Global-3.4\Player` by default. Test data uses a separate folder. Stop the game and server, then copy the entire **Player** folder to a new backup location. Keep each backup together and private. If validation fails, keep the affected folder and recover from a known complete backup in a separate location.

| Message | What to do |
| --- | --- |
| Game not found | Check the folder containing the game executable. A Steam library can be on another drive. |
| Catalog mismatch | Check the client version, data revision and English resources. Stop if they differ from the tested version. |
| Cannot lock this profile | Close any running copy and check that the data folder is writable. |
| No folder selected | You pressed Enter without a path. Supply the requested folder when you have it. |
| Missing or invalid local development inputs | Confirm both exact filenames are in the selected folder. A wrong or incomplete pair requires help from the provider of your client setup. |
| The server is ready but no handshake appears | The game has not connected. Confirm the client supports local dispatch and is configured for this machine. Changing regions alone cannot do this. |
| A handshake succeeds but the city never loads | Report the client version, revision, mode and last visible step. This is an in-game issue, even when the server check passed. |
| Port already in use | Close the other local server normally before retrying. Do not run Stable, Test and this build at the same time. |

When reporting a problem, include the game version, server build, mode, exact step, expected result and what happened. Leave out account files, private paths, credentials and raw saves.

## For developers

The Windows archive includes the corresponding C# source in `Source`. To build it, install the .NET 10 SDK, open PowerShell inside `Source` and run `dotnet build Neonwake.Connected.csproj -c Release`. The first build restores BCrypt.Net-Next 4.0.3 and System.IO.Hashing 10.0.3 from NuGet. Compiling the server does not create the two private configuration files. See [credits](THIRD-PARTY.md) and [license](LICENSE).
