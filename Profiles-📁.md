You can store pre-made profiles of players with their data and quickly select them on the go to populate the overlay.<br>
Player data includes name, clan tag, ID, image, and a list of preferred characters. Team data includes the team name and image.

## Player profiles

Put the player profile files in `/profiles/players/` folder.<br>
Sub-folders are supported, so feel free to create those for better file organization if needed.<br>
<br>
The player profile file must be in the `.json` format, with the following structure (values provided are an example):
```
{ 
"name": "Name",
"clan": "ABC",
"id": "1234567890",
"img": "us",
"characters": ["Chun-Li", "Ryu"]
}
```
If you want to specify a custom image, leave the `img` field value blank (with empty quotes like this: `""`) and put the desired custom image next to the profile file and ***name it the same as the profile file*** or else it won't work. Example: `Player.json` and `Player.png`.

The `characters` field must be filled out with the characters the same way they are written on the game's page on [fightersgeneration.com](https://www.fightersgeneration.com/games1.html) - meaning you have to write, for example, `Ken Masters` instead of `Ken` for this to work.<br>
This field also supports characters from different games, which can be present in the same list. Just put characters from different games in the `characters` array.<br>
Also, if you want to explicitly specify a multi-game character list (if, for example, you are afraid that a character name might get picked up by the wrong game if they have similar-named characters), then that field must be structured like this:
```
"characters": {
	"tekken8": ["Jin Kazama", "Reina"],
	"sf6": ["Ryu", "Guile"]
	}
```

### Import from brackets

Starting with version 1.7.0, you can import player profiles from [Challonge](https://challonge.com/) and [Start.gg](https://www.start.gg/) by using the Bracket Panel in the Controller UI. To do this, you would need to generate an API key for whichever platform you will be importing the players from. While Start.gg only has one type of an API key, it is important in the Challonge's chase to use their "API v1 Key" for this process to work.<br>
Upon import, the app will generate the player profiles in a folder that will be names the same as the name of the event the bracket is in plus the bracket name if the link to the event links to a specific bracket (only in the case of Start.gg).<br>
Pleasse refer to the relevant section on the [Controller UI wiki page](https://github.com/LolJohn11/FGCasterOverlay/wiki/Controller-UI-%F0%9F%8E%9B#bracket-panel) for more information on how to operate this part of the app.

## Team profiles

Put the team profile files in `/profiles/teams/` folder.<br>
Sub-folders are supported, so create those for better file organization if needed.<br>
<br>
The team profile file must be in the `.json` format, with the following structure (values provided are an example):
```
{ 
"name": "Name",
"img": "us"
}
```
If you want to specify a custom image, leave the `img` field value blank (with empty quotes like this: `""`) and put the desired custom image next to the profile file and ***name it the same as the profile file*** or else it won't work. Example: `Team.json` and `Team.png`.