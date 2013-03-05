After installation now you can start to configure your bot.  
##Part1                         "Kolbot Manager"##

If you Run D2Bot.exe for the first time please examine all settings


###Buttons###
- **Start** - This will start a highlighted (selected) profile, you may select multiple profiles and it will start them       
- **Stop** - This will stop a highlighted (selected) profile, you may select multiple profiles and it will stop them    
- **Edit** - This will open a profile editor for already created profiles  
- **Add IRC** -   
- **Add** - This will open a a new profile for you to edit    
- **Delete** - This will delete a profile  
- **Show** - This will show all running profiles (windows)   
- **Hide** - This will hide all profiles (windows)    
- **Duplicate** - This will create a copy of a profile  
- **Save** - this will save the current run info on all the profiles  
**Note: all buttons are responsive to multiple profile selections, you do not have to select 1 at a time.**  

###Task Bar###
- **File: Start ALL** - this will start all profiles  
- **File: Stop ALL** - this will stop all profiles  
- **File: Save** - this will save the current run info on all profiles  
- **File: Exit** - close manager and all profiles    
- **File: System Tray** - Hide manager to tray   
- **Tools: Show All** - this will un-hide all d2's started form d2bot# (CTRL + Y)    
- **Tools: Hide All** - this will hide all currently visible d2's started from d2bot# (CTRL + H)        
- **Tools: Response Time**  - response time  between 10-30 seconds   
- **Tools: Load Delay** - delay between 100-1000 ms of each profile to load  
- **Tools: Start Hidden** - this will start d2 completely hidden, you won't even notice that you are botting!    
- **Tools: Debug Mode** - Default it should be disabled. It's for advanced users testing feature requests.    
  
    
![Manager](http://strony.aster.pl/filipek/KOLBOT/Manager.jpg)  
  
Now choose ADD button and fill all gaps.    
  
###Profile Editor###

- **Profile name** - name of your d2 window, essential for further settings  
- **Account** - put here your bot account  
- **Password** - put here password to your bot account  
- **Character** - the character you want to bot (case sensitive)   
- **Game info** - prefix for game, if you are a leecher it does not matter      
- **Password** - game password, if you are a leecher it does not matter    
- **Client Info** - mark as visible if u want to see window, Location is coordinates of your window  
- **Key List** - list of your keys  
- **Difficulty** - Hell, Nightmare, Norm, if you are a leecher it does not matter    
- **Realm** - you can choose Realm here: East, West, Europe, Asia  
- **Mode** - Single player or Battle.net   
- **Parameters** - For all profiles, you should use -w (unless you want to bot / load in full screen).   
-direct -txt  
-ns (no sounds)   
-lq  (low quality)  
-skiptobnet  
-L Loader only  
-ftj prevents from Fail to join    
example: -w -ns -lq  
**Note: do not use -title and do not use -cachefix**  
- **Diablo Path** - Choose any diablo 2 file, this can be game.exe game1.exe etc... you can use multiple game.exe's from the same d2 folder (incase you are using proxy)  
- **Entry Script** - This is your starter file, unless you are using something custom, choose D2BotLead or D2BotFollow, D2Botchannel, D2BotMap  
- **Key Name** - you can put d2key.mpq files here or raw keys  
- **RAM Reset** - KOLTON IT'S FOR YOU TO ADD   
- **Runs/Key** -  This is how many runs before d2 will load a new cdkey  
- **Enable Rd Blocker** - prevents from getting realm down  **( Disable for AUTOMULE !!!)**  
- **Enable Scheduler** - enables scheduler you can decide when to start stop your bot    
   
Now apply all your settings.  

###Main Window###
- **Profile** -  name of your profile (and window)   
- **Status** - time and name of currently running game, info about creating or joining game  
- **Runs** - number of runs already done  
- **Chickens** - number of chickens of your bot  
- **Deaths** -  number of deaths of your bot :(  
- **Crashes** -  number of crashes of D2BS  
- **Restarts** - number of restarts of your profile    
- **Key** - a key currently used by your bot       
- **Console** - all info u get there like time of finished game, experienced earned, ETA, chicken, death, high ping etc.      
- **Item Viewer** - all picked item you can see here  
- **Char Viewer** - you can check your characters items here from Automule or Mulelog    
- **Key Wizard** - you can manage all your keys assigned to each profile , check conflicts, keys in use, realm down etc.  

How to reorder your profiles? - Drag and drop them to where you want them to go!    
Right Click Profile - and check what you can choose. :0


  
##Part 2 "Running your bot for the first time"##
Now you just run your profile. Start your leader with D2BotLead.dbj as a entry script. Bot will login into your account and create game.

![Game](http://strony.aster.pl/filipek/KOLBOT/game.jpg)  

Now you just follow messages on the screen. You need to push "Home" and "Space" to create your bot configuration file.  
All configuration will be stored in \d2bs\kolbot\libs\config\nameofyourcharacter.characterclass.js  
**Note:It's strongly recommended to use Notepad++ to edit files.**

Now you must stop profile and edit your character config file.
[**Kolbot Character config**](https://github.com/kolton/d2bot-with-kolbot/wiki/Kolbot-Character-config)
     


 



   

 
     

    