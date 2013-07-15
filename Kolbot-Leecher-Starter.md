#### Using Kolbot we have two different starters for characters to join already created games. Before you start editing leecher starter, be sure to configurate properly D2BotLead.  
- **D2BotFollow**  
- **D2BotChannel**  


1. **D2BotFollow**, is used to join games between players on the **same computer**. You have to add this file as a starter to your profile which is a leecher. In these example we have two leechers profiles  
![LEADER](http://strony.aster.pl/filipek/KOLBOT/Starter.jpg)  

Now you have to open and edit **D2BotFollow** file with **notepad++**. We will start with basic settings.  In this example we will set channel to "KOLBOT" exactly the same like for **D2BotLead** and a message "I'm a leecher". Now channel for leecher and leader is the same.  

![Leecher](http://img849.imageshack.us/img849/7619/vxzw.jpg)

Lines 2,3,4 are easy to setup.  

`JoinChannel: "KOLBOT", // Name of the channel to join`  
`FirstJoinMessage: "I'm leecher", // Message to say when first joining a channel, usually ".login"`  
`ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel`  

Now from line 6 to 16 is some less important part and you shouldn't have to change here anything.  

`JoinRetryDelay: 15, // Time in seconds to wait before next join attempt
SwitchKeyDelay: 0, // Seconds to wait before switching a used/banned key or after realm down

CrashDelay: 0, // Seconds to wait after a d2 window crash
RealmDownDelay: 3, // Minutes to wait after getting Realm Down message
UnableToConnectDelay: 5, // Minutes to wait after Unable To Connect message
CDKeyInUseDelay: 5, // Minutes to wait before connecting again if CD-Key is in use. SwitchKeys overrides this!
ConnectingTimeout: 20, // Seconds to wait before cancelling the 'Connecting...' screen
PleaseWaitTimeout: 30, // Seconds to wait before cancelling the 'Please Wait...' screen
WaitInLineTimeout: 60, // Seconds to wait before cancelling the 'Waiting in Line...' screen
GameDoesNotExistTimeout: 30 // Seconds to wait before cancelling the 'Game does not exist.' screen`  

Now goes the most important part. Here we set which profile of leecher follows leaders profile. In this example our leader is profile named **LeaderKolton** and we have two profiles of leechers **LeecherDentist** and **ANYLeecher**.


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
If u have several leechers joining only one leader you can make it simplier like that:

var JoinSettings = {
"LeaderKolton": ["all"]   
!!! !!! !!! BE careful Profile names are CaSe SeNsItIvE !!! !!! !!!

Now your basic settings are done and your Followers will join your Leader. You can start your bot. Here are some additional setting for more experienced users.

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
2. D2BotChannel, is used to join games from both channel announcements and friend list announcements. That means that you can use this starter when want to join games that are runned on other computer. In this example we will join channel "KOLBOT" and our first message will be "I'm from other dimension".

var StarterConfig = {  
JoinChannel: "KOLBOT", // Name of the channel to join  
FirstJoinMessage: "I'm from other dimension", // Message to say when first joining a channel, usually ".login"  
ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel  
Now we have to set what games we are seeking, for example "Kolbot Baal-". If games have password we need to supply it if not please leave it blank. To use friend list you need to set a delay between retries in seconds, to disable it set to "0".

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