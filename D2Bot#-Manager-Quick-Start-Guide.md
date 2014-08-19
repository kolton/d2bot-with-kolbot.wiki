## D2Bot# Manager Quick Start Guide

**Main D2Bot# Screen**  
Click the add profile button:

![IMG1](http://i.imgur.com/UtEG1gM.png)  

**Profile Configuration Screen**  
![IMG2](http://i.imgur.com/yeIpgp1.png)  

1. Enter a profile name. Should be 4-14 characters long.  
**Don't put any special characters like * < > etc. or the bot won't load.**  
**Diablo II window title will be renamed to profile name.**  

2. Enter Account Name.  

3. Enter Account Password.  

4. Enter Character Name.  

5. Enter Game Name. Numbers will be added at the end automatically.  

6. Enter Game Password. Leave Blank to make public games.  

7. Check to show the game window upon loading. Uncheck to load minimized.  

8. Check and set screen coordinates where to display the game window.  
**Required Visible to be checked.**  

9. Enter a Key List Name to create a new CD-Key List.  
**You must enter a name in order for the list to be saved.**  
Leave blank if you only want to use installed CD-Key.  

10. CD-Keys.    
**When using .mpq files:**  
The .mpq file must be in Diablo 2 installation folder.  
Do not put anything in Classic/Expansion fields.    
**When using raw CD-Key input:**  
The Key Name must not contain ".mpq".  
Put Classic CD-Key in the Classic field and LoD CD-Key in the Expansion field.  
The CD-Keys in Classic/Expansion fields must not have any dashes or spaces.  
Supports both 16-digit and 26-digit CD-Keys, but you can not mix 16-digit Classic with 26-digit Expansion and vice versa.  

11. Set Game Difficulty.

12. Set Game Realm.

13. Set Game Mode - Single Player or Battle.net.

14. Enter Command-Line Parameters.
Supported parameters:  
-w = Windowed mode  
-ns = No Sound  
-lq = Low Graphics Quality  
-direct -txt = Load custom Diablo 2 mods from Data folder in Diablo 2 folder.  
**-L = Loader mode. This prevents scripts from running.**  
**-ftj = Lowers the time before Failed to Join message is displayed.**  
**Don't use -skiptobnet parameter because it interferes with CD-Key loading**

15. Set a Diablo 2 Path to Game.exe  
Different executable names like Game2.exe are accepted.

16. Set an Entry Script (also known as Starter)  
D2BotLead.dbj is used to make games.  
D2BotFollow.dbj is used to join other profiles' games on the same computer.  
D2BotChannel.dbj is used to join friend list and channel announcements.  
D2BotMuleLog.dbj is used to run the Mule Logger.  
D2BotMule.dbj is used on the Mule profile.  
D2BotBlank.dbj is used to manually login and make/join games. In-game scripts will still load once you enter a game.

17. Check to enable RD-Blocker  
Prevents getting kicked from lobby when you get a Realm Down.  
This works by preventing disconnection from the MCP server.  
Because the connection to MCP is always alive, it's not possible to change accounts.  
Do not use on mule profile.  
Reference link: http://www.blizzhackers.cc/viewtopic.php?t=455452

## Notes
You can make any number of profiles.  
You can use the same CD-Key list on different profiles or make one for each.  
Installation CD-Key is ignored when using Key List. You will have to add that CD-Key to the list.