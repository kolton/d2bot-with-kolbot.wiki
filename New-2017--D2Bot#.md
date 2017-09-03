##  Before start
* Before you start please be sure you run D2Bot.exe in Administrator mode (and Windows 7 Compatibility mode if you are Windows 8/8.1 user)
* Be sure you have installed:
 - Microsoft Visual C++ 2008 Redistributable
 - Microsoft Visual C++ 2010 Redistributable
 - Microsoft .NET Framework 4.5 (or higher)

## start your bot
Run your bot with double click on D2Bot.exe icon


##1st start
that is your bot manager.
![](https://i.imgur.com/GzuCxRV.png)
 1. Start selected profile
 2. Stop selected profile
 3. Show D2 window
 4. Hide D2 window
 5. Add profile
 6. Delete profile 
 7. Edit profile
 8. Clone profile
 9. Add IRC Profile (IRC Bot)
 10. D2 Key Manager
 11. Scheduler
 12. Save current config
 13. About manager and update
 14. Console output
 15. Char Viewer - list of items on mule accounts
 16. Key Wizard - show detailed info about keys

## Adding D2 CDKeys
 Click on  Keys icon.![KEYS](https://i.imgur.com/shphys0.png)

![Key Manager](https://i.imgur.com/jh7SJlB.png)

New D2Bot support one big list of your keys for every profile what you have (recommended)
- You can fast add your keylist in *.csv file format.Simply choose Add button,find your file in filename box (if you don't have key list in *.csv just add manualy)
- **To put keys manualy  click Add ,type your keylist name in filename box (if you skip this you won't be able to add keys  )**
 - add your keys to list 
  - for mpq files just type filename with extension. mpq files must be in diablo folder
  - for raw keys you must type unique name in first column, classic key in second and lod key in 3rd. 
 - click OK
![keymanager](https://i.imgur.com/wJxUbdn.png)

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