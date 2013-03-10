####There are currently 4 starters for you to choose from:####
1. **D2BotLead** is the starter that you use to create games. It can announce games in channels when used for public runs. You have to set **D2BotLead** for your profile as a entry script. Now edit starter with notepad++. First part of starer is self-explanatory. Default settings are sufficient, no need to change anything here.    

        var StarterConfig = {
        MinGameTime: 120, // Minimum game length in seconds. If a game is ended too soon, the rest of the time is waited in the lobby
        PingQuitDelay: 30, // Time in seconds to wait in lobby after quitting due to high ping
        CreateGameDelay: 10, // Seconds to wait before creating a new game
        ResetCount: 999, // Reset game count back to 1 every X games.
        CharacterDifference: 99, // Character level difference. Set to false to disable character difference.
        ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel
 

Second part is very crucial and the most important. In this example we will set our channel to **"KOLBOT"** and our first message would be **"HELLO"** and our leader will announce his games and his last message after game is done will be **"One more game and I'm done"**.   
  
    // ChannelConfig can override these options for individual profiles.  
    JoinChannel: "KOLBOT", // Default channel. Can be an array of channels - ["channel 1", "channel 2"]
    FirstJoinMessage: "HELLO", // Default join message. Can be an array of messages  
    AnnounceGames: true, // Default value  
    AfterGameMessage: "One more game and I'm done", // Default message after a finished game. Can be an array of messages  

After these settings your starter for leader is already working. You can start your profile!  
Here are some additional settings worth of seeing.  

    SwitchKeyDelay: 0, // Seconds to wait before switching a used/banned key or after realm down  
    CrashDelay: 10, // Seconds to wait after a d2 window crash  
    FTJDelay: 60, // Seconds to wait after failing to create a game  
    RealmDownDelay: 3, // Minutes to wait after getting Realm Down message  
    UnableToConnectDelay: 5, // Minutes to wait after Unable To Connect message  
    CDKeyInUseDelay: 5, // Minutes to wait before connecting again if CD-Key is in use.  
    ConnectingTimeout: 20, // Seconds to wait before cancelling the 'Connecting...' screen  
    PleaseWaitTimeout: 10, // Seconds to wait before cancelling the 'Please Wait...' screen  
    WaitInLineTimeout: 60, // Seconds to wait before cancelling the 'Waiting in Line...' screen  
    GameDoesNotExistTimeout: 30 // Seconds to wait before cancelling the 'Game does not exist.' screen  

Here starts part for more advanced users when few profiles that are creating games join other channels and have seperate settings. You can also make a copy of **D2BotLead** and change only basic settings and add as  starter for other profile. **It's not obligatory!**    

                 "Profile 1": {      
			JoinChannel: "my channel",   
			FirstJoinMessage: ".login",  
			AnnounceGames: true,    
			AfterGameMessage: "follow my runs or die"  
		},  
		"Profile 2": {  
			JoinChannel: ["channel 1", "channel 2"],  
			FirstJoinMessage: [".login", "^login"],  
			AfterGameMessage: ["follow my runs or die", "seriously, you'll die"]  
		}  
	

***

2.
    **D2BotFollow,** is used to join games between players on the **same computer**. You have to add this file as a starter to your profile which is a **leecher**. Now you have to edit this file with notepad++. In this example we will set channel to **"KOLBOT"** exactly the same like for **D2BotLead** and a message **"I'm a leecher"**. Now channel for leecher and leader are the same.  
  
	`JoinChannel: "KOLBOT", // Name of the channel to join`  
        `FirstJoinMessage: "I'm leecher", // Message to say when first joining a channel, usually ".login"`
        `ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel`  

Now is some part less important and you shouldn't have to change here anything.  

	JoinRetryDelay: 15, // Time in seconds to wait before next join attempt
	SwitchKeyDelay: 0, // Seconds to wait before switching a used/banned key or after realm down

	CrashDelay: 0, // Seconds to wait after a d2 window crash
	RealmDownDelay: 3, // Minutes to wait after getting Realm Down message
	UnableToConnectDelay: 5, // Minutes to wait after Unable To Connect message
	CDKeyInUseDelay: 5, // Minutes to wait before connecting again if CD-Key is in use. SwitchKeys overrides this!
	ConnectingTimeout: 20, // Seconds to wait before cancelling the 'Connecting...' screen
	PleaseWaitTimeout: 30, // Seconds to wait before cancelling the 'Please Wait...' screen
	WaitInLineTimeout: 60, // Seconds to wait before cancelling the 'Waiting in Line...' screen
	GameDoesNotExistTimeout: 30 // Seconds to wait before cancelling the 'Game does not exist.' screen

Now goes the most important part. Here we set which profile of leecher follows leaders profile. In this example our leader is profile named **LeaderKolton** and we have two profiles of leechers **LeecherDentist** and **ANYLeecher**.  
![LEADER](http://strony.aster.pl/filipek/KOLBOT/Starter.jpg)  

Find these lines and focus on "Leader": ["Leecher"] at the bottom. Follow the guide we must change now Leader/leechers names of our profiles.  

        /* Join game settings
	Format: "leader's profile": ["leecher 1 profile", "leecher 2 profile", ...]
	If you want everyone to join the same leader, use "leader's profile": ["all"]
	NOTE: Use PROFILE names (profile matches window title), NOT character/account names
	leader:leecher groups need to be divided by a comma
	example:
		var JoinSettings = {
			"lead1": ["follow1", "follow2"],
			"lead2": ["follow3", "follow4"]
		};
    */

    var JoinSettings = {
	"Leader": ["Leecher"]   

According to our exampe it should be like this:  
 
    var JoinSettings = {
	"LeaderKolton": ["LeecherDentist", "ANYLeecher"]   


If u have several leechers joining only **one** leader you can make it simplier like that:

    var JoinSettings = {
	"LeaderKolton": ["all"]   
 
###!!!   !!!    !!!      BE careful Profile names are CaSe SeNsItIvE   !!!   !!!   !!! ###

Now your basic settings are done and your Followers will join your Leader. You can start your bot.
Here are some additional setting for more experienced users.  

    // Advanced config - you don't have to edit this unless you need some of the features provided
    var AdvancedConfig = {
	/* Features: Override join delay for each profile

	* Format *:
		"Profile Name": {JoinDelay: number_of_seconds}

	* Example * (don't edit this - it's just an example):
		"MyProfile1": {JoinDelay: 3},
		"MyProfile2": {JoinDelay: 6}
	*/

	// Put your lines under this one. Multiple entries are separated by commas. No comma after the last one.
    };


***

3.
    **D2BotChannel,** is used to join games from both channel announcements and friend list announcements. That means that you can use this starter when want to join games that are runned on other computer. 
In this example we will join channel **"KOLBOT"** and our first message will be **"I'm from other dimension"**.  

  
    var StarterConfig = {  
    JoinChannel: "KOLBOT", // Name of the channel to join  
    FirstJoinMessage: "I'm from other dimension", // Message to say when first joining a channel, usually ".login"  
    ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel  


Now we have to set what games we are seeking, for example **"Kolbot Baal-"**. If games have password we need to supply it if not please leave it blank. To use friend list you need to set a delay between retries in seconds, to disable it set to "0". 
    

    // D2BotChannel settings
	Games: ["Kolbot-Baal-"], // List of games to look for. Example: Games: ["some baal-", "chaos run-"],
	Passwords: [""], // List of game passwords. Each array in Games array should have a matching element in Passwords. Use "" for blank pw.
	JoinDelay: 5, // Seconds to wait between announcement and clicking join
	FriendListQuery: 0, // Seconds between "/f l" retries. 0 = disable

	SwitchKeyDelay: 0, // Seconds to wait before switching a used/banned key or after realm down 

Then we have some settings that you don't have to change at all. Your D2BotChannel starter already works.  
  

    CrashDelay: 60, // Seconds to wait after a d2 window crash
	RealmDownDelay: 10, // Minutes to wait after getting Realm Down message
	UnableToConnectDelay: 5, // Minutes to wait after Unable To Connect message
	CDKeyInUseDelay: 5, // Minutes to wait before connecting again if CD-Key is in use. SwitchKeys overrides this!
	ConnectingTimeout: 20, // Seconds to wait before cancelling the 'Connecting...' screen
	PleaseWaitTimeout: 10, // Seconds to wait before cancelling the 'Please Wait...' screen
	WaitInLineTimeout: 60, // Seconds to wait before cancelling the 'Waiting in Line...' screen
	GameDoesNotExistTimeout: 5 // Seconds to wait before cancelling the 'Game does not exist.' screen 

And now is part for advanced users.  

    // Advanced config - you don't have to edit this unless you need some of the features provided
    var AdvancedConfig = {
	/* Features: Override channel for each profile, Override join delay for each profile

	* Format *:
		"Profile Name": {JoinDelay: number_of_seconds}
	or
		"Profile Name": {JoinChannel: "channel name"}
	or
		"Profile Name": {JoinChannel: "channel name", JoinDelay: number_of_seconds}

	* Example * (don't edit this - it's just an example):

		"MyProfile1": {JoinDelay: 3},
		"MyProfile2": {JoinChannel: "some channel"},
		"MyProfile3": {JoinChannel: "some other channel", JoinDelay: 11}

	*/

	// Put your lines under this one. Multiple entries are separated by commas. No comma after the last one.

	"Test": {JoinChannel: "op nnqry", JoinDelay: 3}
    };

***

4.
    **D2BotMap.** is a starter for manual play, you don't have to set anything.You have to manually login to account and create or join game. It gives you some improvements like:  

- reveals map  
- loads chicken/potion/fastmod from character config  
- shows ping  
- shows game time  
- shows vectors  
- displays IP
- with numpad key 0 - goes to next area  
- with numpad key 1 - goes to previous area  
- with numpad key 2 - goes to wp and grab it (if possible)    
- with numpad key 3 - goes to boss from quest (if possible)  
- with numpad key 7 - disables monsters  
- with numpad key 8 - disables vectors  

**To see all properly change resolution to 800x600 in game settings!!**
 


![D2BotMap.jpg](http://strony.aster.pl/filipek/KOLBOT/D2BotMap.jpg)   
     




       