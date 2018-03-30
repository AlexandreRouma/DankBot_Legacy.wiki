# CURRENT
|Name        |Alias|Bot Admin Only|Usage              |Description                                                               |
|------------|-----|--------------|-------------------|--------------------------------------------------------------------------|
|say         |-    |No            |say [text]         |Say the entered text                                                      |
|calculate   |calc |No            |calculate [exp]    |Evaluate a math expression                                                |
|help        |-    |No            |help [command]     |Get help for of command. If now command enter, gives the github wiki link.|
|ping        |-    |No            |ping               |Get the bot ping                                                          |
|lonely      |-    |Yes           |lonely             |Say @everyone                                                             |
|dispensed   |-    |No            |dispensed          |Change @TheDispenser's nickname to a random german insult                 |
|base64encode|b64e |No            |base64encode [text]|Encode text to base64                                                     |
|base64decode|b64d |No            |base64decode [text]|Decode base64 back to text                                                |
|random      |rnd  |No            |random [max]       |Choose a nomber randomly between 0 and max                                |
|aesthetics  |aes  |No            |aesthetics [text]  |Change text to look aesthetic                                             |
|mock        |-    |No            |mock [text]        |Change random letters to uppercase                                        |
|leet        |-    |No            |leet [text]        |Translate text to 1337 5p34k                                              |
|commandstats|cst  |No            |commandstats       |Give stats about the bot's commands                                       |
|play        |-    |No            |play [url/search]  |Play a youtube video in the vocal channel you're in                       |
|pause       |-    |No            |pause              |Pause the currently playing song                                          |
|resume      |-    |No            |resume             |Resume the currently playing song                                         |
|stop        |-    |No            |stop               |Stop playing a song and quit audio channel (need vote if not bot admin)   |
|skip        |-    |No            |skip               |Skip the currently playing song (need vote if not bot admin)              |
|loop        |-    |No            |loop               |Loop the playlist                                                         |
|playlist    |pl   |No            |playlist           |Get the current playlist                                                  |
|soundeffect |se   |No            |soundeffect [name] |Play a sound effect in the vocal channel you're in                        |
|remove      |rm   |No            |loop               |Remove a song from the playlist                                           |
|dumproles   |-    |No            |dumproles          |Dump all roles on the server                                              |
|setprefix   |-    |Yes           |setprefix [prefix] |Set the bot prefix                                                        |
|setgame     |-    |Yes           |setgame [game]     |Set the 'playing' text                                                    |
|reload      |-    |Yes           |reload             |reload the config file                                                    |
|avatar      |-    |No            |avatar [user]      |Get the avatar from a user                                                |
|userinfo    |-    |No            |userinfo [user]    |Get info for a user                                                       |
|qrcode      |qr   |No            |qr [text]          |Create a qr code that contains a certain text                             |
|urban       |urb  |No            |urban [word]       |Search a word on urban dictionaries (use '-r-' for random word)           |
|image       |img  |No            |image [search]     |Search on Google Images                                                   |

# LEGACY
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
