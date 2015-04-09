Steps to install moarCommands are pretty basic. Follow this :

1. Download the mod as a zip.

2. Extract it in your /Mods/ folder.

3. Open the mods.cfg file. Create a new line and write on "moarCommands".

4. Run your party/server!

### Q/A
Q : moarCommands is not working - Nothing has changed when I'm running the game/server and no command works.

R1 : Make sure you've followed the upper steps correctly. Warning, mods.cfg names may be case sensitive!

R2 : Make sure the moarCommands folder in /Mods/ is called so, else rename it.

R3 : You're maybe using a custom gamemode which does not include ChatCommands.as. Include it into your custom gamemode.cfg file and retry.

R4 : You're maybe using another mod that also replaces ChatCommands.as, and so mC may be broken. Disable it or tweak it to use moarCommands (Which is not really hard)

R5 : moarCommands may not be designed to run on your current build. Ask AsuMagic, Fernegulus or other experienced modders on forum or on IRC to get support.

***

Q : Anyone can use commands!?

R1 : moarCommands does not support seclevs yet. Please wait for a further version!

***

Q : Should I write my commands to work with moarCommands?

R1 : If you don't mind about rewriting the half of your code, definitively. At this point, it will be more about adding features to the library than hardly modifying it. Else, wait for a further version.

***

Q : Should I write my various mods to work with moarCommands?

R1 : Yes :). There might be some changes in the API later, but the behavior should not be hardly changed - Or just mostly optimized.