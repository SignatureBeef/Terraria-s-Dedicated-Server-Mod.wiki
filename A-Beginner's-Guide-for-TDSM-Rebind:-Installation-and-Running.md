## Step 1: Obtaining Server Files
The first thing you will need to do is get the required files.
### TDSM
You can find the TDSM download on the [Download Page](https://github.com/DeathCradle/Terraria-s-Dedicated-Server-Mod/releases). Click the green button to get the actual files you'll need, you _do not_ need the source.
### Official
You also need the official dedicated server. TDSM-Rebind patches it to allow the modified behavior. You can find it in your Terraria game directory, or you can [Download It](https://github.com/DeathCradle/Terraria-s-Dedicated-Server-Mod/tree/master/Official). All you really need is the **TerrariaServer.exe** file, although the **serverconfig.txt** file can be used as a template for configuring your server. _See [Server Configuration](https://github.com/DeathCradle/Terraria-s-Dedicated-Server-Mod/wiki/A-Beginner%27s-Guide-for-TDSM-Rebind:-Server-Configuration) for more information on that._
___
## Step 2: Patch The Official Server
`This step being removed in the next release (Build: 002) and is not required in the current pre-release for b2.`  
In this step the official server will be patched to allow the modified functionality, to make TDSM.
### 2a) Place all downloaded files together.
The TDSM files you download and the official server files should all be placed together in the same directory. You will need to extract the files from the TDSM archive you downloaded.
### 2b) Patch It
Patching is as simple as running any application, and it's completely automated. After patching is complete, you may remove the file **tdsm-patcher.exe** because it will no longer be needed.
#### Windows
Double click the **tdsm-patcher.exe** file, or in the command prompt type  **tdsm-patcher.exe** and press enter.
#### Linux
>Requirement: Mono is required to run the patcher on Linux. If you don't have it or don't want it, you can do it in Windows (add -removeupnp to the command line arguments). If you want to get mono, see the [[Mono|A Beginner's Guide for TDSM Rebind: Mono]] page. You will need it to run the server on linux anyway.

Run the **tdsm-patcher.exe** with mono. You can do it in a terminal emulator like so: **mono  tdsm-patcher.exe**
___
## Step 3: Run It
At the end of the patching process, you are presented with the option to run the server. You can do that, or choose not to and run it yourself. Of course later, you will not patch it again, so you will need to know how to run it.
#### Windows
You may run it by double click on the **tdsm.exe** file, or from the command line with **tdsm.exe**.
#### Linux
>Requirement: Mono is required to run the server on Linux. Please see the [[Mono|A Beginner's Guide for TDSM Rebind: Mono]] page.

In a terminal emulator, navigate to the TDSM directory and type: **mono tdsm.exe**
### Server Config File
If you want to run it without interactively setting up all it's settings each time it starts, you will need to setup a server config file. See [Server Configuration](https://github.com/DeathCradle/Terraria-s-Dedicated-Server-Mod/wiki/A-Beginner%27s-Guide-for-TDSM-Rebind:-Server-Configuration) for information of making a new server config file and using it.