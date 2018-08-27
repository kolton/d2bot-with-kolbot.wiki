Here is a link to [dropper](https://github.com/kolton/d2bot-with-kolbot/tree/limedrop-alpha)
It's normal Kolbot folder with Lime Drop as addon.
1. Create mulelogger profile and run it to add all your items to manager and Lime Dropper.Add D2BotMuleLog.dbj as a starter.Remember to edit Mulelogger.js in \libs  to add mule accounts.!!!
Ive added GameMaker profile just to create games for dropper.
**REMEMBER that DROPPER can't create games.It just joins existing ones!**
2. Add profile for Dropping items(GameAction in this example)![](https://i.imgur.com/yuIawpL.png)
It should use D2BotGameAction.dbj as a starter ![](https://i.imgur.com/uuSBTFF.png) 
3. Now edit server.json (its in DATA folder, same with profiles and keys)
Now you set profile name that will drop items(GameAction is default)
![](https://i.imgur.com/u88DVWE.png)
You can also edit users: their names ,pass and possibility to drop "flag":1 or  just see items "flag":0
By default we have user "public" which has same password and flag 0 so can see items but cant drop.
We also have user "test" with same pass as name and with flag 1 so can drop.
For searching our items base and dropping we use web browser 
by default its set to localhost:8080 so we can loggin as a test with same pass and use dropper !
![](https://i.imgur.com/yUL2KMW.png)
4. Enjoy

  
 
   

