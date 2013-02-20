### Step-by-step guide to muling in kolbot

***

## AutoMule
1. Open and configure **AutoMule.js** found in **kolbot/libs** folder
![](https://raw.github.com/wiki/kolton/d2bot-with-kolbot/images/mule1.png)
Save the changes.
2. Open **D2Bot#** and click **Add Profile** icon ![](hhttps://raw.github.com/wiki/kolton/d2bot-with-kolbot/images/mule2.png)
3. Input _Profile Name_, _Diablo Path_ and use **D2BotMule.dbj** as _Entry Script_. Optionally add some CD Keys.
![](https://raw.github.com/wiki/kolton/d2bot-with-kolbot/images/mule3.png)  
Click OK. You're done.

**Notes:**  
You must have at least 2 CD Keys to use kolbot AutoMule.  
**Never use RD Blocker** on a mule profile, as it won't be able to switch accounts!  
The mule profile is **automatically started and stopped** so you don't need to do that yourself.      
You can test muling by running one of the _enabledProfiles_ and pressing **Numpad 5** when in game.


## Multiple mules and multiple realm muling
The Mules object can take multiple sub-entries which are separated by a comma.  
This makes it possible to use AutoMule on multiple realms or create custom muling rules (ie. which profile will use which mule).

Example config for muling on two realms:
![](https://raw.github.com/wiki/kolton/d2bot-with-kolbot/images/mule4.png)
The names of each sub-entry must be different ("Mule1" and "Mule2" in the example).  
Different sub-entries may use the the same mule profile.

## Torch Muling
TorchMule is used in conjunction with a profile running **OrgTorch** script to mule exclusively Hellfire Torch unique charms.  
Configuration is the same as with AutoMule, but you edit **TorchMules** sub-entries in AutoMule.js instead of Mules.  
It is not recommended to mix torch mule accounts with regular automule accounts. They may use the same mule profile.