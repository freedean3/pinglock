# PingLock

*Called WestLock before version 1.3.0.*

A free Windows app that stops Fortnite from connecting to North American server regions you don't want, so you're more likely to play on the close ones.

**[Download the latest version](../../releases/latest)**

> **Early test version.** PingLock is not made by, connected to or approved by Epic Games. We haven't confirmed that Epic allows it. Use it at your own risk, and don't use it in tournaments.

## What it does

- You pick the regions to allow: California, Oregon, Texas, Iowa, Ohio, Virginia or Mexico.
- It adds temporary Windows Firewall rules that block Fortnite's game traffic to the rest.
- It tests the rules and shows **Locked & Verified** only if they work.
- It shows your ping to each region and which servers your recent matches used.
- It removes its rules when you click Stop or close the app.

It doesn't change Fortnite's files, start with Windows, or affect other games on its default settings.

## What it can't do

- **It can't force Epic to pick a server.** If Epic picks a region you blocked, the match fails to connect and you queue again.
- **It can't control your party.** It works best solo. If your friends don't have it, turn the lock off before you queue.
- **It can't lower your ping** to a server. It only helps you avoid the far ones.
- It only covers North America.

## Install

You need Windows 11 (64-bit) and admin rights.

1. Download `PingLock-Setup-1.3.0.exe` from the [Releases page](../../releases/latest). Don't use copies from anywhere else.
2. Open it. Windows may say "Windows protected your PC" because the installer isn't signed. If you're happy to continue, choose **More info**, then **Run anyway**.
3. Approve the admin prompt.

If your antivirus blocks it, don't turn your antivirus off. Report it instead.

To check your download, run this in PowerShell and compare the result with the code on the Releases page:

```powershell
(Get-FileHash "$HOME\Downloads\PingLock-Setup-1.3.0.exe").Hash
```

## Use

1. Close Fortnite and any ping booster or VPN.
2. Open PingLock. It starts on **NorCal Only**, so if you don't live near California, choose **Custom Selection** and tick your lowest-ping regions.
3. Click **Start Server Lock** and wait for **Locked & Verified**.
4. Open Fortnite. The order matters, because Fortnite checks its ping when it starts.
5. Keep PingLock open while you play.

## Privacy

PingLock has no accounts, ads or tracking. It reads Fortnite's log file on your PC to show your match servers, and doesn't send it anywhere. It connects to Epic's ping servers to measure ping, to addresses on Amazon and Google to test the lock, and to Amazon and Google to download their public lists of server addresses.

## License

Free for personal use. Please share the link to this page, not the file. You may not re-upload, sell or claim PingLock as your own. See [LICENSE.txt](LICENSE.txt).

## Uninstall

Go to Windows **Settings > Apps > Installed apps > PingLock > Uninstall**.

Fortnite is a trademark of Epic Games, Inc.
