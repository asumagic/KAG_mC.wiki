In order to install moarCommands you simply need to follow the regular mod setup steps.

1. Download the mod on github if you want to get the latest version.  
2. Unpack the mod in your /Mods/ folder located in your KAG folder.  
3. Add your mod in mods.cfg (located at the root of the KAG folder).  
4. Run the server.

~~There is a current bug which requires you to type _/rcon reload_ in the console when starting your server (everytime). Localhost is not affected by the issue at the moment.~~ This was fixed in RW-0.3.1a

Note : This mod will conflict with other ChatCommands.as replacements!

By default no one will be able to use commands but people with the RCON level, i.e. players logging in using _/rcon /login_ or people that got RCON assigned.

If you want to grant your players more access to commands you will require to set up security levels (seclevs) if it wasn't done already.

Current security restrictions :

* _(Feature)_ mc_restrict_[blobname] - Prevents the seclev from spawning [blobname] using !s.  
* _(Feature)_ mc_all - Allows the seclev to use all moarCommands commands freely. Don't give this right to anyone.  
* _(Feature)_ mc_cmd_[command] - Allows the seclev to use [command]. Don't put the prefix ('!') behind!  

