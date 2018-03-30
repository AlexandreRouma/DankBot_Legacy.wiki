|Name        |Alias|Usage              |Description |
|------------|-----|-------------------|------------|
|SAY         |-    |say [text]         |Say the entered text|
|CALCULATE   |CALC |calculate [exp]    |Evaluate a math expression|
|HELP        |-    |help [command]     |Get help for of command. If now command enter, gives the github wiki link.|
|PING        |-    |ping               |Get the bot ping|
|LONELY      |-    |lonely             |Say @everyone|
|DISPENSED   |-    |dispensed          |Change @TheDispenser's nickname to a random german insult|
|BASE64ENCODE|B64E |base64encode [text]|Encode text to base64|
|BASE64DECODE|B64D |base64decode [text]|Decode base64 back to text|
|RANDOM      |RND  |random [max]       |Choose a nomber randomly between 0 and max|
|AESTHETICS  |AES  |aesthetics [text]  |Change text to look ａｅｓｔｈｅｔｉｃｓ|
|MOCK        |-    |mock [text]        |Change random letters to uppercase|
|LEET        |-    |leet [text]        |Translate text to 1337 5p34k|
|PLAY        |-    |play [url/search]  |Play a youtube video in the vocal channel you're in|
|PAUSE       |-    |pause              |Pause the currently playing song|
|RESUME      |-    |resume             |Resume the currently playing song|
|STOP        |-    |stop               |Stop playing a song and quit audio channel (need vote if not bot admin)|
|SKIP        |-    |skip               |Skip the currently playing song (need vote if not bot admin)|
|LOOP        |-    |loop               |Loop the playlist|
|PLAYLIST    |PL   |playlist           |Get the current playlist|
|SOUNDEFFECT |SE   |soundeffect [name] |Play a sound effect in the vocal channel you're in|
|REMOVE      |RM   |loop               |Remove a song from the playlist|
|DUMPROLES   |-    |dumproles          |Dump all roles on the server|
|SETPREFIX   |-    |setprefix [prefix] |Set the bot prefix|
|SETGAME     |-    |setgame [game]     |Set the 'playing' text|
|RELOAD      |-    |reload             |reload the config file|
|AVATAR      |-    |avatar [user]      |Get the avatar from a user|
|USERINFO    |-    |userinfo [user]    |Get info for a user|
|QRCODE      |QR   |qr [text]          |Create a qr code that contains a certain text|
|URBAN       |URB  |urban [word]       |Search a word on urban dictionaries (use '-r-' for random word)|
|IMAGE       |IMG  |image [search]     |Search on Google Images|

## Miscellaneous Commands
|   Name    |  Alt  |       Usage        |                             Desciption                              |
|-----------|-------|--------------------|---------------------------------------------------------------------|
| say       | -     | say [message]      | The bot will send back the message sent to him                      |
| calc      | -     | calc [formula]     | Use the bot as a calculator [NOT IMPLEMENTED YET]                   |
| help      | -     | help               | Sends this to the user typing this command                          |
| rng       | -     | rng [max]          | Displays a random number between 0 and MAX                          |
| b64encode | b64e  | b64encode [string] | Encodes a string in base 64                                         |
| b64decode | b64d  | b64decode [string] | Decodes a string from base 64                                       |
| aesthetic | asth  | aesthetic [string] | Transforms the string to look  ａ ｅ ｓ ｔ ｈ ｅ ｔ ｉ ｃ                     |
| run       | -     | run [lang] [code]  | Run a piece of code (do `run list` for the list of languages)       |
| leet      | -     | leet [string]      | Translates the text in l33t speech                                  |
| mock      | -     | mock [string]      | Mocking meme (random caps)                                          |
| why       | -     | why                | The meaning of life                                                 |
| calculate | calc  | calculate [expres] | Evaluates a mathematical expression                                 |


## Administration Commands
|    Name    |  Alt  |       Usage        |                             Desciption                              | Requires Permission|
|------------|-------|--------------------|---------------------------------------------------------------------|--------------------|
| shutdown   | -     | stop               | Shutdown the bot                                                    |         YES        |
| setprefix  | -     | setprefix [prefix] | Set the prefix for the bot to use                                   |         YES        |
| setgame    | -     | setgame            | Set the name of the game the bot is playing                         |         YES        |
| reload     | -     | reload             | Reload the config file                                              |         YES        |
| reset      | -     | reset              | Resets the configuration file                                       |         YES        |
| avatar     | -     | avatar [user]      | Gets the avatar from a user                                         |         NO         |
| amibotadmin| -     | amibotadmin [user] | Tells the user if he's bot admin or not                             |         NO         |
| ping       | -     | ping               | Executing this command will ask the bot to respond with a message   |         NO         |
| dumproles  | -     | dumproles          | Dumps the name and ID of all the roles of the server                |         NO         |
| userinfo   | -     | userinfo [user]    | Shows info about the user                                           |         NO         |


## Search Commands
|    Name    |  Alt  |        Usage        |                             Desciption                              |
|------------|-------|---------------------|---------------------------------------------------------------------|
| google     | g     | google [search]     | Make a Google search                                                |
| image      | img   | image [search]      | Make a Google Image search                                          |
| youtube    | yt    | youtube             | Search for a youtube video and back the URL                         |
| urban      | u     | urban [search]      | Search a word on Urban Dictionaries                                 |
| comment    | cmt   | comment [search]    | Get a random comment from a youtube video                           |
| lasttweet  | lt    | google [search]     | Get the last tweet from a twitter user                              |
| randomtweet| rt    | randomtweet [search]| Get a random tweet from the last 100 tweets of a twitter user       |


## Audio Commands
|    Name     |  Alt  |           Usage            |                             Desciption                              |
|-------------|-------|----------------------------|---------------------------------------------------------------------|
| play        | -     | play [song]                | Plays the song at the youtube URL or search for the song on youtube |
| skip        | -     | skip                       | Skips the song currently playing                                    |
| remove      | -     | remove                     | Remove a song from the playlist                                     |
| stop        | -     | play [song]                | Makes the bot quit the channel and clears the playlist              |
| playlist    | pl    | playlist                   | List all the songs in the playlist                                  |
| loop        | -     | loop                       | Enable loop mode for playlist                                       |
| soundeffect | se    | soundeffect [sound effect] | Play a sound effect (See sound effect list)                         |


## Image Commands
|   Name    |  Alt  |       Usage        |                             Desciption                              |
|-----------|-------|--------------------|---------------------------------------------------------------------|
| hsgtf     | -     | hsgtf              | Make a "Has science got to far" meme from the last image posted     |
| wth       | -     | wth                | Make a "Worst than hitler" meme from last image posted              |
| usoab     | -     | usoab              | Make a "Ugly son of a bitch" meme from last image posted            |
| suicide   | -     | suicide            | Sends back a nooseguy picture                                       |
| wtf       | -     | wtf                | Sends back the Jackie Chan WTF meme                                 |
| qr        | -     | qr [text]          | Encoding                                                            |
| elians    | el    | elians [text]      | Translates text in elians script                                    |
