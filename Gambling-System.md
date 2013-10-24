### Step-by-step guide to Gambling System in kolbot  
Allows lower level characters to get a steady income of gold to gamble LLD/VLLD items
		Not recommended for rings/amulets because of their high price (unless you want 3 gold finders to supply one gambler)

***

## Gambling System
1. Open and configure **Gambling.js** found in **kolbot/libs** folder
![]()
Setting up:

		* goldFinders = PROFILE NAMES that will enter games and drop gold (profile names match window titles)
			example: goldFinders: ["GF 1", "GF 2"], // don't remove the comma

		* gamblers = PROFILE NAMES that gamble and pick up gold dropped by gold finders
			example: gamblers: ["Gamble 1", "Gamble 2"], // don't remove the comma

		* gambleGames = games that gold finders will join, don't use numbers. NOTE: d2 always makes first letter of game name uppercase
			example: gambleGames: ["Gamble1-", "Gamble2-"], // don't remove the comma

		* minGold = min amount to keep when dropping gold
			example: minGold: 150000, // don't remove the comma
			
		Once set up properly, the gold finders will run their own games and join gamblers' games when they're out of gold.
	*/

	goldFinders: [""], // don't remove the comma
	gamblers: [""], // don't remove the comma
	gambleGames: [""], // don't remove the comma

	minGold: 200000, // don't remove the comma



Save the changes.
2. Open **D2Bot#** and click **Add Profile** icon ![]()
3. Input _Profile Name_, _Diablo Path_ and use **D2BotLead.dbj** as _Entry Script_. Optionally add some CD Keys.
![]()  
Click OK. You're done.

		