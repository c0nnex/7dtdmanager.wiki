# Configuration Options
### Server
* ServerHost  
IP or Hostname of server to connect to
* ServerTelnetPort  
Telnet Port of the server. Be sure to open the firewall!
* ServerPassword  
Telnet password of the server  

### Payday
* CoinsPerMinute (default: 1)  
Number of Coins as plaayer gets per minute online time. Set to 0 to disable. If [MinimumDistanceForPayday] is set, the player must have moved as least as many meters to get coins per online time. 
* CoinsPerZombiekill (default: 5)  
Number of coins a player gets for killing any zombie. Set to 0 to disable.
* CoinLossPerDeath (default: 100)  
Number of coins a player loses if he dies. Player do not lose coins when eliminated by another player. The wallet of a player cannot become negative.
* MinimumDistanceForPayday (default: 10.0)  
Distance im meters a player must have moved to receive [CoinsPerMinute]

### Bounties
* CoinPercentageOnKill (default: 2.0)    
Percentage of the coins the killer will take from a victims body. (PVP only) Set to 0 to disable.
* BountyFactor (default: 5.0)  
Factor to multiply the bloodcoins with to be set as bounty on the killer. Set to 0 to disable.

### MOTD
* MOTD  
The MOTD shown when a player logs in

### Polling
* PollInterval (in milliseconds default: 30000 = 30 seconds)  
The interval the server is polled when no player is near any "important" position or no on is on-line. This interval can be shortened internally by events (e.g shop restocking).
* PositionInterval (in milliseconds default: 2000 = 2 seconds)  
The interval the server is polled for player positions if someone is near any "important" position (e.g. a shop or spwanpoint). A value below 2000 is not necessary in most cases.
* PaydayInterval (in minutes default: 1)  
The interval the server will pay players in (see CoinsPerMinute)
* PositionTrackingRangeFactor (default: 10.0)  
Factor that will be applied to "important" areas (e.g. shops) to decide if the polling shall switch to [PositionInterval] polling. Set to 0 to disable.
E.g.: If a shop is at position 0,0 with a size of 10x10 meters and the Factor is 10.0 , the polling will be switch to [PositionIntervall] if a player is with in the area of 100,100 around the center (0,0).
**warning** Setting the factor too high can cause heavy load on your 7DTD Server.

### Ping Limits
* MaxPingAccepted (in milliseconds default: 250)  
If a player exceeds the MaxPingAccepted in Average (last 10 pings) he will be kicked. Set to 0 to disable.
* BanAfterKicks (default: 5)  
If a player was kicked [BanAfterKicks] times for exceeding the limit, he will be banned. Set to 0 to disable
* BanDuration (string , any 7dtd accepted ban string)  
Duration of the ban to impose on a Ping-Limit-Banned player

### Localization support
* DefaultLanguage (string default: english)  
Default langauge to use for commands and feedback. To add a language, copy lang/english-default-xml to lang/myourlanguage.xml and edit it. Players can switch languages with the [language] command.
Currently english, german and swedish are distributed. If you want to contribute a languagefile, you are welcome!

### Admins
To add an admin to your 7DTDManager place a line in the Admins section:  
`<Admin SteamID="[steam64id]" AdminLevel="[level of the admin 1-100]" />`

### Command Configuration
All builtin commands can be changed. Just change the values.
`<CommandConfiguration Command="addcoins" Cost="0" CoolDown="0" Enabled="true" Level="100" Aliases="" />`  
* Cost  
The cost in coins for executing the command
* CoolDown  
The cooldown in minutes before a player can use the command again
* Enabled (true or false)  
Enable/Disable a command at all
* Level  
The Level needed to issue the command
* Aliases  
A `,` seperated list of aliases for the command. E.g. for transfer "give,tr"

### Shops
(TODO)

###All Other Options not mentioned here are currently unused yet.

