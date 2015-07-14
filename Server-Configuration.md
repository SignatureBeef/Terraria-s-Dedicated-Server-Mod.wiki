The server can be pre-configured with certain settings such as port, world file to use, and password so that you do not need to specify them at run time or interactively with the server. You can however specify them on the command line instead. I won't go into a whole lot of detail on this subject here, because it's mostly done for us already on the official [Terraria Wiki](http://terraria.gamepedia.com/Server). So refer to that page to actually configure your server. Here, you will learn about how to run the server with the configuration file, and it's mainly here to note any differences or additions to the config file from the official one.

You can download the [officieal Terraria server config file](https://github.com/DeathCradle/Terraria-s-Dedicated-Server-Mod/blob/master/Official/serverconfig.txt).  
Or download the [TDSM config file](https://github.com/DeathCradle/Terraria-s-Dedicated-Server-Mod/blob/master/Binaries/server.config) with all the additional TDSM options added.

## Run With Config File
### Windows
There are a a few options. You may use a shortcut, use the command line, or use a batch script. The main thing you should remember is to launch the server like this.
`tdsm.exe -config <config file>`
Replace `<config file>` with the name of an actual file, for example: `tdsm.exe -config server.config`
### Linux
>Requirement: Mono is required to run the server on Linux. Please see the [[Mono|A Beginner's Guide for TDSM Rebind: Mono]] page.

On linux, it's basically the same as on windows. You only need to add **mono** to the beginning, before tdsm.exe. For example: `mono tdsm.exe -config <config file>`

## Additional TDSM Only Properties
* **usewhitelist**=false [**true**,**false**]  
Enable the whitelist. The whitelist is stored in whitelist.txt

* **vanilla-linux**=false [**true**,**false**]  
true to enforce the core to only run as a vanilla server under linux

* **heartbeat**=true [**true**,**false**] [1](#notes)  
Allows communication to the TDSM heartbeat server.

* **server-list**=true [**true**,**false**] [2](#notes)  
true to show on the server list. **heartbeat** must be set to **true** or this does nothing.

* **server-list-name**=TDSM Server [**Text String**]  
Name on server list.

* **server-list-desc**=Server description here.\nNew line here. [**Text String**]  
Description to use on the server list.

* **rcon-bind-address**=127.0.0.1:7023 [**IP:PORT**]  
Address for the Remote Console server to bind to.

* **rcon-hash-nonce**= [**Random Text String**]  
Remote console random hashing key, set to something completely random. This is used to hash your user/passwords so if you change it will invalidate all logins.

* **web-server-bind-address**=127.0.0.1:8448 [**IP:PORT**]  
The address that the web server should listen on, to disable simply comment the line out. If you change the port please ensure you change the META TAG tdsm:port in /WebInterface/Files/index.html

* **web-server-serve-files**=true [**true**,**false**]  
Set to false if you wish to use another application to serve HTML files (such as nginx or apache).

* **web-server-provider**=TDSM Rebind Server Host [**Text String**]  
The provider/your server name shown to the web user.

* **send-queue-quota**=1024 [**Integer (recommended between 1024 and 4096)**]  
Max client queue memory size. The limit of how much data is queued to be sent to a single client.

* **overlimit-slots**=1 [**Integer from 0 to maxplayers**]  
Allows bypassing of the slot queue mechanism when the server reaches the player limit. Note: This is typically implemented by a plugins. For example when used in conjunction with restrict it allows operators to bypass the queue.

* **server-list-domain**=tdsm.org [**domain.tld**]  
NOTE: _Only in pre-release or upcoming build 003 release._  
Instead of displaying the IP, opt to display your own domain.

### Notes
**1:** Default data sent when heartbeat is enabled: Api version, core version, platform, unique identifier (hashed), npc and item definition version, and how many unique players have connected (only the sum of)  
**2:** Default data sent when server-list is enabled: Port, max players, server name, server description