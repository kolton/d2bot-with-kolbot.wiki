# Limedrop Guide by Doc on Discord
### [About Limedrop](#about-limedrop)
### [Set-up](#set-up)
### [Usage](#using-limedrop)

-----

### (#About-Limedrop)
##### What is it?
Limedrop is a  **dropper**; it is a program that will manage joining games and dropping specific items.

##### How do I install it?
Limedrop is an addon to the existing D2BS application. The branch [limedrop-utf8](https://github.com/kolton/d2bot-with-kolbot/tree/limedrop-utf8) contains the regular D2BS with Kolbot, and also Limedrop.

##### How does it work?
There are two parts to Limedrop. One part is the API, and one part is a web page that calls the API. By default, only the API comes with the limedrop-utf8 version of D2BS.

When the web page requests an item, Limedrop will launch the configured profile, join the game configured, and drop the item(s) selected.

##### Self-hosting
For the web page you can download it [here](https://github.com/noah-/limedrop) and copy it to the "limedrop" folder of your D2BS folder.

If you're using Git to clone D2BS with Kolbot it will ask you if you want to automatically download the sub-repository.

##### Externally Hosted
You can also use the externally hosted version here: [http://www.limedrop.org](http://www.limedrop.ord)

The benefit of this version is that it is always up-to-date

**Note:** If you want to access Limedrop externally you will need to open router ports. This is not recommended at this time because Limedrop is still in the Alpha stage.

#### Will Limedrop steal my information?
No. The web page part of Limedrop only makes calls to the API running on your D2BS. Your account passwords are not stored directly in the web page. Also, it's open source so if you don't trust it you can always take a look at the code yourself!

#### Can it run side-by-side with my existing bots?
Yes. If you want to quickly try Limedrop you can copy it to a separate folder and configure it

#### Can I use my existing mule logs with Limedrop?
No. You will have to re-scan your existing mules in order to add them to the Limedrop Inventory


### (#Set-up)
1. Download the Limedrop version of D2BS from [here](https://github.com/kolton/d2bot-with-kolbot/archive/limedrop-utf8.zip) or clone from: _https://github.com/kolton/d2bot-with-kolbot.git_

1. Extract to a folder:
![Extracted Files](/images/Limedrop_Extract.png)

1. Follow the usual D2BS setup of adding in your keys

1. Create a new profile, we will use GameAction for an example
	* Make sure you set your own game name to avoid conflicts with other people
		* ![Add Profile](/images/Limedrop_AddProfile.png)
    * Make sure you use the D2BotGameAction.dbj as the Entry Script

1. Edit the server.config file: 
	* ![Server Config File](/images/Limedrop_ServerConfigFile.png)
	* ![Server Config Edit](images/Limedrop_ServerConfigEdit.png)
	* This default config says to:
		* Use the D2BS profile called "GameAction"
		* Create a user with the name "public", password "public" who **is not** able to drop items
		* Create a user with the name "test", password "test" who **is** able to drop items
		* The path to the web page files are in the "\limedrop" folder underneath the D2BS directory
		* The IP we will respond on is "localhost" (also known as 127.0.0.1)
			* If you want to access from another computer, you will need to use your real local IP like 192.168.1.100
        * The Port we will listen on is 8080

### (#Using-Limedrop)
To start Limedrop, just open D2BS.exe . You DO NOT have to launch the profile manually.
Limedrop will launch the profile on its own when it needs to do something.

#### Logging In
* To login, either go to your self-hosted web page, or to [http://www.limedrop.org](http://www.limedrop.org)
* At the upper right, click the profile icon to log in:
	* ![Login](/images/Limedrop_Login.png)
	* Enter your server address (including port) according to your server config
	* Enter your username
	* Enter your password
	* **Click Login**
		* Right now you have to manually click Login. You cannot just press enter.
        
##### Muling Options
* You can create a profile using the standard MuleLogger profile
	* All mules logged this way will appear in the Limedrop web page

* You can use the Web Interface to manually add a whole profile, or a single character:
	* ![AddAccount1](/images/Limedrop_AddAccount1.png)
	* ![AddAccount2](/images/Limedrop_AddAccount2.png)

  A - Select the realm for the account

	B - Diablo Account

	C - Diablo Account password

	D - Type specific character names, or leave it empty to log all

	E - Click "Add Row" if you want to add more than one account at a time

	F - Limedrop account password

	G - Click to begin logging accounts

**Note:** It is safe to log the same account by "adding" it through this interface. It will just update the files.

**Note:** Currently you _can not_ use Numpad 5 to manually log a character with Limedrop

#### Searching
to do...