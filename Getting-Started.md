## Download
Latest binary builds are always available at:
- [GitHub](https://github.com/RaidMax/IW4M-Admin/releases)
- [RaidMax](https://raidmax.org/IW4MAdmin)  

## Setup
**IW4MAdmin** requires minimal effort to get up and running.  
See the [FAQ](https://github.com/RaidMax/IW4M-Admin/wiki/FAQ) for walkthrough videos .

## Prerequisites
* [.NET Core 3.1.x Runtime](https://www.microsoft.com/net/download)
   * [Direct Download (Windows)](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-aspnetcore-3.1.6-windows-hosting-bundle-installer)
   * [Package Installation (Linux)](https://docs.microsoft.com/en-us/dotnet/core/install/linux-package-manager-ubuntu-1910)

## Installing
1. Install .NET Core Runtime
2. Extract `IW4MAdmin-<version>.zip`  

## Launching
Windows
1. Run `StartIW4MAdmin.cmd`
2. Configure **IW4MAdmin**

Linux
1. Execute `chmod +x StartIW4MAdmin.sh`  
2. Run `./StartIW4MAdmin.sh`
3. Configure **IW4MAdmin**

**If you run into an issue or error, take a look at the [FAQ](https://github.com/RaidMax/IW4M-Admin/wiki/FAQ) for common issues and the [Knowledge Base](https://github.com/RaidMax/IW4M-Admin/wiki/Knowledge-Base) for extra insights.**

## First Steps
1. Go ingame and type via the **ingame chat** `!owner` to claim ownership (full admin permissions) of the server
2. Login to the webfront by accessing http://<machine_ip_here>:1624 and clicking on the key icon
    * You will need to retrieve your login credentials by typing `!rt` ingame

### Updating
**Manually**  
1. Download the latest version of **IW4MAdmin**
2. Extract the newer version of **IW4MAdmin** into pre-existing **IW4MAdmin** folder and overwrite existing files

    _Your configuration and database will be saved_

**OR**  
Use the provided `UpdateIW4MAdmin` script to download and install automatically

| Argument Windows (Linux) | Description                                               |
|--------------------------|-----------------------------------------------------------|
| -Silent (s)              | Do not prompt for any user input                          |
| -Clean (c)               | Clean unneeded files listed in `_delete.txt` after update |
| -Verified (v)            | Only update releases in the verified stream               |
| -Directory (d)           | Directory to install to                                   |

## Help
Feel free to join the **IW4MAdmin** [Discord](https://discord.gg/ZZFK5p3)   
Take a look at the [FAQ](https://github.com/RaidMax/IW4M-Admin/wiki/FAQ) for common issues and the [Knowledge Base](https://github.com/RaidMax/IW4M-Admin/wiki/Knowledge-Base) for extra insights.  
If you come across an issue, bug, or feature request please post an [issue](https://github.com/RaidMax/IW4M-Admin/issues)
