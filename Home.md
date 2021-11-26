## Self-Hosting Installation
The following are the steps to take to set this bot up yourself:

### Part 1: Repo Setup
1) Download the repository and save it wherever you want on your local machine. 
    - In the console, download the necessary dependencies with ```gradle build```.
2) In the ```primary``` package (with the other Java files), create a new ```Config.java``` file with the following code:
```
package primary;

public class Config {
    static final String DISCORDBOTTOKEN =    // Bot's Discord token
    static final String REDDITBOTID =        // Reddit ID of the bot's owner
    static final String REDDITBOTSECRET =    // Bot's Reddit token
    static final String REDDITUSERUSERNAME = // Reddit username of the bot's owner
    static final String REDDITUSERPASSWORD = // Reddit password of the bot's owner
    static final String MONGOURI =           // Link that connects Bot to MongoDB database
}
```
Following the proceeding steps will get you the values you need.

### Part 2: Discord API
1) Go to the [Discord Developer Console](https://discord.com/developers/applications) and click "New application".
2) On the left sidebar, select "Bot".
3) Click "Add Bot"
4) In the "Bot" section, press "Click to Reveal Token" and copy the listed token. That token corresponds to ```"DISCORDBOTTOKEN"``` in ```Config.java```.
5) On the left sidebar, select "OAuth2".
6) Under "Scopes", check off "bot" and "applications.commands".
7) Under "Bot permissions", select the permissions you wish to give the bot.
    - At minimum, you will need to give the bot the following permissions:
        - ```Send Messages```
        - ```Read Message History```
        - ```Use Slash Commands```
        - ```View Channels```
        - ```Embed Links```
    - Alternatively, you can give the bot ```Administrator``` and be done with it, although depending on the server you might not want to or be allowed to do so.
8) After Step 7), Discord will auto generate a link to you. Go to that address. From there, you will be able to select which server(s) you'd like to add the bot to.
    - To create a brand new server to add the bot to, press the green plus button on the left sidebar on the normal Discord window ("Add a server"), then click "Create a server", input whatever server name you want and then finally click "Create".

### Part 3: Reddit API
1) Log into the Reddit account on which you wish to host the bot. (While you're at it, fill out ```"REDDITUSERUSERNAME"``` and ```"REDDITUSERPASSWORD"``` in ```Config.java```.
2) Go to the [Reddit Application Console](https://ssl.reddit.com/prefs/apps/). Scroll down and click on "create app".
    - For the name field, put whatever you want.
    - Click on "Script for personal use. Will only have access to the developers accounts".
    - For the description field, put whatever you want.
    - Don't put anything for the "about url".
    - For "redirect uri", enter "https://reddit.com".
3) Click on "edit" on the app you just created. 
    - The string underneath "personal use script" corresponds to ```"REDDITBOTID"``` in ```Config.java```.
    - "secret" corresponds to ```"REDDITBOTSECRET"``` in ```Config.java```.

### Part 4: Create MongoDB database
[Follow this guide to create a free MongoDB Atlas cluster.](https://www.youtube.com/watch?v=rPqRyYJmx2g) 
- The URL with ```mongodb+srv:...``` corresponds to ```MONGOUIR``` in ```"Config.java"```.

### Part 5: Hosting Bot on AWS
(Credit to [this guide](https://shiffman.net/a2z/bot-ec2); much of this part is adopted from it and adjusted for Java.)

Then, [follow this guide to get and setup a free AWS EC2 VPS (for one year), and host your bot on it.](https://shiffman.net/a2z/bot-ec2/)
