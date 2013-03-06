There are currently 4 starters for you to choose from: **D2BotLead, D2BotFollow, D2BotChannel, D2BotMap**  
1. **D2BotLead** is the starter that you use to create games. It can announce games in channels when used for public runs. You have to set **D2BotLead** for your profile as a entry script. Now edit starter with notepad++.First part of starer is self-explanatory.  
`MinGameTime: 60, // Minimum game length in seconds. If a game is ended too soon, the rest of the time is waited in the lobby`    
`PingQuitDelay: 30, // Time in seconds to wait in lobby after quitting due to high ping`    
`CreateGameDelay: 2, // Seconds to wait before creating a new game`  
`ResetCount: 999, // Reset game count back to 1 every X games.`    
`CharacterDifference: 99, // Character level difference. Set to false to disable character difference.`    
`ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel`  

Second part is also very easy to understand.  
`SwitchKeyDelay: 0, // Seconds to wait before switching a used/banned key or after realm down`  
`CrashDelay: 8, // Seconds to wait after a d2 window crash`  
`FTJDelay: 60, // Seconds to wait after failing to create a game`  
`RealmDownDelay: 3, // Minutes to wait after getting Realm Down message`  
`UnableToConnectDelay: 5, // Minutes to wait after Unable To Connect message`  
`CDKeyInUseDelay: 5, // Minutes to wait before connecting again if CD-Key is in use.`
`ConnectingTimeout: 20, // Seconds to wait before cancelling the 'Connecting...' screen`  
`PleaseWaitTimeout: 10, // Seconds to wait before cancelling the 'Please Wait...' screen`  
`WaitInLineTimeout: 60, // Seconds to wait before cancelling the 'Waiting in Line...' screen`  
`GameDoesNotExistTimeout: 30 // Seconds to wait before cancelling the 'Game does not exist.' screen`  


     




       