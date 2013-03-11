This awesome script turns your bot into a puppet. As a puppet master :) you can force it to do any job.
Settings are very easy. You play as a leader for example as a starter you use D2BotMap. Now you have to setup leecher or leechers. Edit config file and find **leeching section**, define your leader (for example -  SirDestroyer) and enable script.  

    Config.Leader = "SirDestroyer"; // Leader's ingame character name. Leave blank to try auto-detection (works in AutoBaal, Wakka, MFHelper) 

    Scripts.Follower = true; // Script that follows a manually played leader around like a merc. For a list of commands, see Follower.js  


For Followers use D2BotFollow starter to join games. Wehn your ledaer ceates game all followers will join it immediately and wait for your commands. Here is a list:  
1.
    ####Main Commands####
  
- **1** - take leader's tp from town / move to leader's town  
- **2** - take leader's tp to town  
- **3** - town manager  
- **c** - get corpse  
- **p** - pick items    
- **s** - toggle stop  
- **<charname> s** - toggle stop <charname>

2. 
   ####Attack:####
 
- **a** - attack toggle for all  
- **<charname> a** - attack toggle for <charname>  
- **aon** - attack on for all  
- **<charname> aon** - attack on for <charname>  
- **aoff** - attack off for all  
- **<charname> aoff** - attack off for <charname>  

3. 
    Teleport: ** characters without teleport skill will ignore tele command **  

- **tele** - toggle teleport for all  
- **<charname> tele** - toggle teleport for <charname>  
- **tele on** - teleport on for all  
- **<charname> tele on** -  teleport on for <charname>  
- **tele off** - teleport off for all  
- **<charname> tele off** - teleport off for <charname>  

4. 
    Skills: *** refer to skills.txt ***
- **all skill <skillid>** - change skill for all. refer to skills.txt  
- **<charname> skill <skillid>** - change skill for <charname>  
- **<class> skill <skillid>** - change skill for all characters of certain class *** any part of class name will do *** for example: "sorc skill 36", "zon skill 0", "din skill 106"  

5. 
    Auras: *** refer to skills.txt ***  

- **all aura <skillid>** - change aura for all paladins  
- **<charname> aura <skillid>** - change aura for <charname>  

6. 
    Town:  

- **a2-5** - move to appropriate act (after quest) !NOTE: Disable 'no sound' or game will crash!  
- **talk <npc name>** - talk to a npc in town  

7. 
    Misc.  

- **cow** - enter red cow portal  
- **wp** - all players activate a nearby wp  
- **<charname> wp** - <charname> activates a nearby wp  
- **bo** - barbarian precast  
- **<charname> tp** - make a TP. Needs a TP tome if not using custom libs.  
- **move** - move in a random direction (use if you're stuck by followers)  
- **reload** - reload script. Use only in case of emergency, or after editing character config.  
- **quit** - exit game  
