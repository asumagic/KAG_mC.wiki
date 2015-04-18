Now it's getting serious. Let's use the commands comming out with moarCommands!

## Legacy overhaul
Most of the (non-spawning related) commands from the original ChatCommands.as file has been overhauled, in the mean they're way more extensible and/or funnier to use.

#### killme
Nothing is really different from the original ChatCommands.as file. Though, instead of dealing you a 4hp damage (which often won't work into heavily modded servers), it will kill your blob instantly, i.e. you'll die. Which is... kinda logic, hm?

#### bot
It now features a super-useful name randomizer, which will spawn the bot with stupid names (i.e. Sandwich, John, Bottybot... Eh, thought you didn't like Henry). But it also allows you to set a custom name to the bot typing !bot [bot name]. (!bot moarCommandsrocks) (It doesn't allow multiple words yet).

#### printblobs
It's just !debug with a better listing.

#### spawnwater
Spawns water.

#### spawnfire
BURN BABE.

### coins
Gives coins to the player. By default, it's 100, but you can specify an amount using !coins [amount]. (!coins 297)

#### team
Just changes your team, as the original one. Syntax : !team [team]. (!team 3)

### moarCommands core
Those are the main moarCommands commands, allowing you to get a list of commands, infos, and more.

#### mc
Shows up a welcome menu, and shows you a few useful commands. Used to check if mC is healthy.

#### help
Shows up a help menu.

#### commands
Will print all the available commands into the chat.

## Spawning
A plugin allowing you to spawn blobs.  
It replaces the deprecated ![blobname] and also allows you doing some useful stuff.

#### s
Spawning a blob as normally is easy : !s [blobname].  
But it allows you using more features. Possible syntaxes :  
!s [blobname]  _(!s bomb)_  
!s [blobname] [team]  _(!s bomb -1)_  
!s [blobname] [team] [position_x] [position_y]  _(!s bomb -1 64 64)_  
!s [blobname] [team] [position_x] [position_y] <scripts to include> _(!s archer 64 256 FakeRolling Wooden keg)_  

## Various
A load of various commands.

#### tod
Allows you to set the time of day. There are two different syntaxes :  
!tod [time]h (!tod 3h)  
!tod [time] (!tod 0.1)