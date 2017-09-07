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
 Click on button to add new profile

![Add Profile](https://i.imgur.com/8e196Pi.png)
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
etc
 12. select your keylist. if you dont do that bot load with key from instalation
 13. optional select scheduler
 14. set how many runs you want do per key. **most optimal and recommender value is 0 runs per key NOW**
 15. overwrite window location if you use Visible (18) option
 16. for advanced scripts function
 17. if you want use your schedule plan enable this
 18. option to make window visable 
 19. prevent disconnecting from realm **NOT WORKING ANYMORE**

## Menu
 ![Menu](https://i.imgur.com/1NvrWHy.png)
 1. Start all profiles **DONT RUN TOO MANY**
 2. Stop all profiles
 3. Show all running windows
 4. Hide all running windows
 5. Save your settings
 6. Exit
 7. Manager is hidden to tray

## Settings
 ![Settings](https://i.imgur.com/cAjYiT2.png)
 1. D2 Version - use 1.13d when u got version hack otherwise 1.14d 
    - To use version hack with 1.13d, you must use d2bs.dll from 1.13d and d2m.dll (neither are included in the master branch).
 2. For slower computers higher response time is better(better if you run many profiles)
 3. You set here delay between runing another profile
 4. Hide all running windows at start
 5. Show item header like acc name and character of mule
 6. To refresh character viewer
 7. Close all instances of Game.exe (Good if you crash sometimes)
 8. Developer mode

## Scheduler
 That is optional for long games and no needed to get your bots working

![Scheduler](https://i.imgur.com/074FHVB.png)
 1. Type in schedule name (MUST) or open from csv file
 2. Follow example from sshot to set timeframes.
  - format is HH:MM:SS and use 24h format
  - in this case any profile what use this schedule plan will:
   - start at 8:00AM and stop at 9:00AM
   - start at 10:00AM and stop at 11:23AM
   - start at 6:00PM and stop at 11:48PM

What it does ?
 - If you enable sheduler in profile config D2Bot will automaticly start bots if current local time is beetween Start Time and End Time