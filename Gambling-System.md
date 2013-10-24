### Step-by-step guide to Gambling System in kolbot  
Allows lower level characters to get a steady income of gold to gamble LLD/VLLD items
		Not recommended for rings/amulets because of their high price (unless you want 3 gold finders to supply one gambler).It's possible to have multiple teams of gamblers/gold finders. Individual entries are separated by commas.  


***

## Gambling System
1. Open and configure **Gambling.js** found in **kolbot/libs** folder
![Gambling](http://strony.aster.pl/filipek/KOLBOT/gambling.jpg)  
Setting up:

"Gamble Team 1": { // Put a unique team name here.

* goldFinders = PROFILE NAMES that will enter games and drop gold (profile names match window titles)
			example: goldFinders: ["GF 1", "GF 2"], // don't remove the comma

* gamblers = PROFILE NAMES that gamble and pick up gold dropped by gold finders
			example: gamblers: ["Gamble 1", "Gamble 2"], // don't remove the comma

* gambleGames = games that gold finders will join, don't use numbers. NOTE: d2 always makes first letter of game name uppercase
			example: gambleGames: ["Gamble1-", "Gamble2-"], // don't remove the comma

* goldTrigger: 2500000, // Minimum amount of gold before giving it to gamblers.

* goldReserve: 200000 // Amount of gold to keep after dropping.
			
Once set up properly, the gold finders will run their own games and join gamblers' games when they're out of gold.
	

"GOLD": {
			goldFinders: ["dr1","dr2","dr3","dr4","dr5","dr6","dr7","dr8","dr9"],
			gamblers: ["drGambler"],
			gambleGames: ["nogamblenofun-"],

			goldTrigger: 2000000,
			goldReserve: 100000
		}
	




Save the changes.
2. Open **D2Bot#** and click **Add Profile** icon ![]()
3. Input _Profile Name_, _Diablo Path_ and use **D2BotLead.dbj** as _Entry Script_. Optionally add some CD Keys.
![]()  
Click OK. You're done.

		