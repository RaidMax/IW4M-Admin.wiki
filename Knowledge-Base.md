### This page encapsulates a set of questions and answers in no particular order that users of IW4MAdmin may find useful.

***

### What is "http://0.0.0.0:1624" and should I modify it?
`0.0.0.0` is a string symbol used to represent a set of IP Addresses.  
This is **not** a real IP Address. I.E. you cannot go to http://0.0.0.0 and expect something to show up.   
`1624` is a [port](https://en.wikipedia.org/wiki/Port_(computer_networking)). This is the default IW4MAdmin port, but can be changed.  
In computing, a network socket is an "endpoint" (typically represented by an `IP Address` and `Port` combination).  
`http://0.0.0.0:1624` represents all [bindable sockets](https://www.cs.dartmouth.edu/~campbell/cs50/socketprogramming.html) (using the specified port) on a given machine.  
A single machine may have multiple NIC (network interface cards) that have multiple assigned IP Addresses.  
As such `http://0.0.0.0:1624` will attempt to bind to each NIC and each IP Address on port `1624` by default.  
This is also covered in the [IW4MAdmin Setup](https://youtu.be/xpxEO4Qi0cQ?t=917) video.  
**Unless you are experienced with networking or running IW4MAdmin behind a reverse proxy, it is recommended to leave this value as is.**

***

### How do I access the webfront from a different machine?
All you need to do is allow TCP port 1624 (or whatever port you've set on `WebfrontBindUrl`) through your firewall (if applicable).   
Then navigate to `http://<machine_ip_here>:<bound_port_here>` where the machine IP is either then WAN (external) or LAN (local) IP address.

***

### What format should I use for `WebfrontPrimaryColor` and `WebfrontSecondaryColor`?
These options support [hex color codes](https://htmlcolorcodes.com/) and [web color names](https://www.w3schools.com/colors/colors_names.asp)  

**Examples** 
- `"#ff00ff"`
- `"DeepSkyBlue"`

***

### What is JSON/How do I change my configuration?
JSON is a text format that allows structured data storage in a plain-text format.  
IW4MAdmin uses this format to store configuration data.  
Because the format is very specific, it is recommended to run any configuration changes through a [JSON validator/formatter](https://jsonformatter.curiousconcept.com/) before starting IW4MAdmin.  
If you receive a message like below when starting IW4MAdmin, it is likely you made a change that resulted in an invalid JSON format
![image](https://user-images.githubusercontent.com/6732771/161816490-1f7c8e32-d7a9-4a27-9d29-41210c4648be.png)
This error message displays the file as well as the line number the format error occurred on.  
**This will need to be addressed before IW4MAdmin can start.** 

***

### I'm running an IW4x server and I see duplicated messages from IW4MAdmin, why?
This is an IW4x bug that causes out of band packets to be dropped or processed multiple times.  
There is an open PR to resolve this https://github.com/XLabsProject/iw4x-client/pull/29, but until that is merged there is no work around short of compiling IW4x yourself.


*** 

### How do I know what was changed in each update? / Should I update every time a new release is published?
Although there is no explicit change log due to the nature of [rolling releases](https://en.wikipedia.org/wiki/Rolling_release), the [Github Releases](https://github.com/RaidMax/IW4M-Admin/releases) includes a commit changes section which outline the high level changes for a given release.  
View the [versions definition](https://github.com/RaidMax/IW4M-Admin/wiki#versions) to see which release cadence works best for you.

***

### My Plutonium IW5 servers are showing as `Private Match` in the webfront after some time. How do I fix?
IW4MAdmin reads the hostname (server name) from the `sv_hostname` DVar and also when it's printed in the game log.  
Plutonium has a system the server key controls the hostname.    
IW4MAdmin cannot access that information as it's stored on their system.  
**You need to set the `sv_hostname` DVar in the server configuration to match the server name specified in the Plutonium key management interface.**  
Alternatively, you can use the [CustomHostname](https://github.com/RaidMax/IW4M-Admin/wiki/Configuration#server-configuration-1) configuration option to manually set the hostname for the server.

***
### I get the error `Unable to add player [Name=name, NetworkId=ID, IP=--, ClientSlot=#]`
This means you have multiple servers logging to the same physical file.   
Because there is no way to identify server-unique log lines when they're all logging to the same file, IW4MAdmin processes the log for every server.   You must set _unique_ values in your game server config for the `g_log` dvar.  
e.g. server 1: `set g_log "dom_mp.log"`, server 2: `set g_log "ffa_mp.log"`
