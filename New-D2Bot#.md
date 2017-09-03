##  Before start
* Before you start please be sure you run D2Bot.exe in Administrator mode (and Windows 7 Compatibility mode if you are Windows 8/8.1 user)
* Be sure you have installed:
 - Microsoft Visual C++ 2008 Redistributable
 - Microsoft Visual C++ 2010 Redistributable
 - Microsoft .NET Framework 4.5 (or higher)

## start your bot
Run your bot with double click on D2Bot.exe icon
![](http://i.imgur.com/XrC6eVs.png)

##1st start
that is your bot manager.
![](https://i.imgur.com/C1dllN0.png)
 1. Start selected profile
 2. Stop selected profile
 3. Add new profile
 4. Delete selected profile
 5. Edit selected profile
 6. Add IRC profile (irc bot)
 7. Scheduler menu
 8. Keys menu
 9. Show Diablo2 icon
 10. Hide Diablo2 icon
 11. Duplicate profile (add extra number to new one)
 12. Save current config
 13. About menu
 14. List of your profiles
 15. Console output
 16. Item Viewer - list of items found in game
 17. Char Viewer - list of items on mule accounts
 18. Key Wizard - show detailed info about keys

## Add CDKeys
 Click on Yellow Key icon.

![Key Manager](http://i.imgur.com/dGE7wfG.png)

New D2Bot support one big list of your keys for every profile what you have (recommended)
 - **Type you keylist name in RED FRAME (if you skip this your keys wont save)**
 - add your keys to list (dont mix Raw16 keys with Raw26 keys!)
  - for mpq files just type filename with extension. mpq files must be in diablo folder
  - for raw keys you must type unique name in first column. classic key in second and lod key in 3rd. 
 - click OK

## Add profiles
 Click on yellow starred folder to add new profile

![Add Profile](http://i.imgur.com/IIREqRH.png)
 1. profile name (use something simple. try avoid long names. dont use names like "bot1 2")
 2. login
 3. password
 4. character (case sensitive)
 5. gamename and password (you can leave password empty for public games)
 6. difficulty
 7. realm
 8. mode: Single playr or Battle.net
 9. parameters.
  - **-F** does not load unnecessary libraries
  - **-w** windows mode (this option is must. D2BS dont work in ful screen mode)
  - **-lq** lowquality (use it for low quality gfx)
  - **-ns** disable sound in game
  - **-L** loader mode. use it if you want start more Diablo w/o running any script
 10. path to game.exe (or any copy of game.exe if you use proxys)
 11. entry point - select one from **kolbot** folder
  - **D2BotLead.dbj** start as leader/singe mf char
  - **D2BotFollow.dbj** start as follower. join defined leader. Must be set inside file.
  - **D2BotMap.dbj** manual play with maphack
 12. select your keylist. if you dont do that bot load with key from instalation
 13. optional select scheduler
 14. set how many runs you want do per key. **most optimal and recommender value is 19 runs per key**
 15. overwrite window location if you use Visible (18) option
 16. NOT IMPLEMENTED FUNCTION
 17. if you want use your schedule plan enable this
 18. if enabled window dont hide automaticly with "start hidden" option
 19. prevent disconnecting from realm

## Tools Menu
 ![](http://i.imgur.com/U20n5E9.png)
 1. Show all hidden Diablo2 windows
 2. Hide all Diablo2 windows
 3. If you have slow PC you can increase response time to avoid crashes
 4. Delay for loading scripts. Usefull for slow PC.
 5. Automaticly hide all starting profiles (Visible from profile config overwrite that)
 6. Show mule account and mule name on item image in Char Viewer
 7. If you moved old mule files and you dont see them in manager use that to reload.
 8. Kill all game.exe. Very usefull if you have issues with keys used by your self
 9. If you dont know what it is dont use it.

## Scheduler
 That is optional and no needed to get your bots working

![Scheduler](http://i.imgur.com/3MkOoP5.png)
 1. Type in schedule name (MUST)
 2. Follow example from sshot to set timeframes.
  - format is HH:MM:SS and use 24h format
  - in this case any profile what use this schedule plan will:
   - start at 8:00AM and stop at 9:00AM
   - start at 10:00AM and stop at 11:23AM
   - start at 6:00PM and stop at 11:48PM

What that do ?
 - If you enable sheduler in profile config D2Bot will automaticly start bots if current local time is beetween Start Time and End Time