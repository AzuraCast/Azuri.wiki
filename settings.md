**Command**: settings

**Description**: Settings for the bot

**Example**:

![command example](https://i.ninjalabs.dev/5tvo31n.png)

### Sub Commands

**Command**: settings home <id>

**Description**: Sets homeroom, the bot will return to this on restarts or using `join home`


***

**Command**: settings url

**Description**: Sets the radio's stream URL, this is for the audio, not API.

**Example**: http://thebestradio.net/stream

***

**Command**: settings api

**Description**: Sets the radio's AzuraCast API 

**Example**: http://azura.thebestradio.net/api/nowplaying/1

**Important**: This **must** be the now playing URL with station id, the normal API without station ID **will not work**

***

**Command**: settings timezone

**Description**: Sets the timezone for conventions on recently played.

***

**Command**: settings permission <role/user/premission> <command> <id>

**Description**: Sets permission for commands, 'MANAGE_GUILD'(Manage Server) or 'ADMINISTRATOR'(Administrator) override these.

***

**Command**: settings prefix <prefix>

**Description**: Set the prefix for the server

***

**Command**: settings locale <avaiable/locale code>

**Description**: Set the server's locale, use `settings locale avaiable` to view supported languages