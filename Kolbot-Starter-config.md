### There are currently 4 starters for you to choose from: D2BotLead, D2BotFollow, D2BotChannel, D2BotMap

### D2BotLead (this is the main starter file!):

### D2BotLead is the starter that you use to create games. It can announce games in channels when used for public runs.


        var StarterConfig = {
        MinGameTime: 120, // Minimum game length in seconds. If a game is ended too soon, the rest of the time is waited in the lobby
        PingQuitDelay: 30, // Time in seconds to wait in lobby after quitting due to high ping
	CreateGameDelay: 10, // Seconds to wait before creating a new game
	ResetCount: 999, // Reset game count back to 1 every X games.
	CharacterDifference: 99, // Character level difference. Set to false to disable character difference.
	ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel
	// ChannelConfig can override these options for individual profiles.
	JoinChannel: "", // Default channel. Can be an array of channels - ["channel 1", "channel 2"]
	FirstJoinMessage: "", // Default join message. Can be an array of messages
	AnnounceGames: false, // Default value
	AfterGameMessage: "", // Default message after a finished game. Can be an array of messages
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
        };  
        var ChannelConfig = {
        /* Override default values for JoinChannel, FirstJoinMessage, AnnounceGames and AfterGameMessage per profile
	It's possible to override any number of these options (you don't have to put all of them)

	**** DO NOT EDIT ANYTHING INSIDE THIS COMMENT BLOCK ***

	Format:

	"Profile Name": {
	JoinChannel: "channel name", -OR- ["channel 1", "channel 2"],
	FirstJoinMessage: "first message", -OR- ["join msg 1", "join msg 2"],
	AnnounceGames: true,
	AfterGameMessage: "message after a finished run" -OR- ["msg 1", msg 2"]
	}

	Multiple entries are separated by a comma

	Examples:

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
	*/
	// Add your lines here  
        };

D2BotFollow (join games made by another profile on the same computer):

D2BotFollow is used to join games between players on the same computer


        var StarterConfig = {
	JoinChannel: "", // Name of the channel to join
	FirstJoinMessage: "", // Message to say when first joining a channel, usually ".login"
	ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel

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
        };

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
        };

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


D2BotChannel (join games from friend list or channel announcements):

D2BotChannel is used to join games from both channel announcements and friend list announcements
games are in the following format: 


Games: ["game1-", "game2-", "game3-"], // List of games to look for. Example: Games: ["some baal-", "chaos run-"],

each game name in the array has its corresponding password in the passwords array, use "" for no password


Passwords: ["game1pw", "game2pw", "game3pw"], // List of game passwords. Each array in Games array should have a matching element in Passwords. Use "" for blank pw.


JoinDelay is in seconds, it's the time to wait between receiving the message and clicking the join button

FriendListQuery determines whether to check your friend list and how often to check it


        var StarterConfig = {
	JoinChannel: "", // Name of the channel to join
	FirstJoinMessage: "", // Message to say when first joining a channel, usually ".login"
	ChatActionsDelay: 2, // Seconds to wait in lobby before entering a channel

	// D2BotChannel settings
	Games: [""], // List of games to look for. Example: Games: ["some baal-", "chaos run-"],
	Passwords: [""], // List of game passwords. Each array in Games array should have a matching element in Passwords. Use "" for blank pw.
	JoinDelay: 5, // Seconds to wait between announcement and clicking join
	FriendListQuery: 0, // Seconds between "/f l" retries. 0 = disable

	SwitchKeyDelay: 0, // Seconds to wait before switching a used/banned key or after realm down

	CrashDelay: 60, // Seconds to wait after a d2 window crash
	RealmDownDelay: 10, // Minutes to wait after getting Realm Down message
	UnableToConnectDelay: 5, // Minutes to wait after Unable To Connect message
	CDKeyInUseDelay: 5, // Minutes to wait before connecting again if CD-Key is in use. SwitchKeys overrides this!
	ConnectingTimeout: 20, // Seconds to wait before cancelling the 'Connecting...' screen
	PleaseWaitTimeout: 10, // Seconds to wait before cancelling the 'Please Wait...' screen
	WaitInLineTimeout: 60, // Seconds to wait before cancelling the 'Waiting in Line...' screen
	GameDoesNotExistTimeout: 5 // Seconds to wait before cancelling the 'Game does not exist.' screen
        };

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

D2BotMap several tools to help the player - potion use, chicken, Diablo clone stop, map reveal