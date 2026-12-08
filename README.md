## EasyInstall

![EasyInstall main window](https://i.ibb.co/9kM2dWB4/Screenshot-2026-05-12-164150.png)

A post-install toolbox for Windows 11, made for IT technicians who keep setting up and maintaining freshly formatted machines. It installs many programs at once and bundles common maintenance tools in one window.

## How to use ❓
**Open PowerShell and run** (Windows 11 only): 🚀
```
irm https://raw.githubusercontent.com/Kxinha/Easyinstall/main/Easyinstall.ps1 | iex
```
You can also download the script from [Releases](https://github.com/Kxinha/Easyinstall/releases) and run it locally.

### Which programs does it install? ❓
- 7-Zip
- VLC
- MSI Afterburner
- RTSS RivaTuner
- Opera GX
- Google Chrome
- Discord
- Telegram
- PowerShell 7+

### Game launchers too? ❓
Yes (friends asked for it) ❤️
- Steam
- HoYoPlay
- Riot Client
- Epic Games

### Which tools does it include? ❓
- IPv6 test (checks that both the machine and the network have working IPv6)
- [VS AIO](https://github.com/abbodi1406/vcredist) (all Visual C++ runtimes)
- [Microsoft Activation Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts)
- [Winhance](https://github.com/memstechtips/Winhance)
- NTP time sync (preset to NIC.br, Brazil)
- Enable TRIM
- Disable Recall
- Disable hibernation / power saving
- [Chris Titus Tech WinUtil](https://github.com/ChrisTitusTech/winutil)
- Shortcuts to native Windows tools
- GPU drivers
- DDU clean-up for NVIDIA
- Disable gaming features (fixes issues in VRChat)
- Remove AI features and bloatware from Windows 11 (experimental: check afterwards that everything was removed)

### Compatibility

- Written in PowerShell 5.1
- Windows 11 only. The previous version (1.5) also works on Windows 10.
