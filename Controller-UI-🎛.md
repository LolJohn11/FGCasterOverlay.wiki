> [!NOTE]
> This page was last updated for the app version **1.7.1**. Newer releases might have UI differences not covered by this guide until it gets updated.<br>

This page is designed to help you understand how to operate the Controller UI portion of the app. It can look a little daunting at first, so hopefully this guide will help you get your bearings and start using the Controller to its maximum capacity.<br>
The Controller UI also includes helpful tooltips shown on hover to help you on your way.

***
## Main Panel

### Player Block
![image](./UI_playerblock.jpg)
1. **Player image selector** - This is where you select an image for the player that is going to be shown in the overlay. Allows for custom image files to be used, or you can pick a country flag from the dropdown selection. ***Hot tip:*** You can quickly jump to a given country by pressing the key with its first letter (keep pressing the key to cycle through all the countries that begin with that letter).
2. **Clan tag field** - Write the player's clan tag here if any ("ABC", "XYZ", etc.).
3. **Player ID toggle** - Upon activation, replaces the player name input field (**4**) with an ID input field. *This value is not displayed anywhere in the default overlay templates.*
4. **Player name field** - Pretty self-explanatory. If a template has the "Tag mode" enabled, you can enter up to two different player names per player side. TO do that, separate the player names by writing `&&` between them in the player name field so that they can be properly displayed in the overlay.
5. **Player profile selector** - Opens a dropdown where you can select a player profile from the existing files to populate the player fields. Useful for quickly loading up player data from a pre-saved list. Saving a player profile from data you currently have entered into the player fields is also supported. You can read more about how to create and manage profiles on this page [here](https://github.com/LolJohn11/FGCasterOverlay/wiki/Profiles-%F0%9F%93%81).
6. **Winner/Loser buttons** - If activated, will display a `[W]` or a `[L]` next to the player's name in the overlay to signify Winner's or Loser's side, respectively. Useful for Grand Finals and bracket resets.
7. **Player score.** Adjust the player's current score by using the `+` and `-` buttons, or simply enter the number manually in the number field.
8. **Team panel button** - Allows input data for the team that this player's side belongs to (see the **"Team Panel"** section below for more info).
9. **Character selector** - Automatically changes the selection of characters to match the correct game based on what overlay template is currently being used. Grabs the lists of characters from the game's page on [fightersgeneration.com](https://www.fightersgeneration.com/games1.html). Allows for multiple characters to be selected if a template has the "Tag mode" enabled. *This value is not displayed anywhere in the default overlay templates.*
#### Team Panel
![image](./UI_teamblock.jpg)
1. **Team image selector** - Works identically as the player image selector, only this time, it selects an image for the team instead.
2. **Team name field**
3. **Team profile selector** - Works identically to the player profile selector. Once again, if you want to learn more about profiles, check this page [here](https://github.com/LolJohn11/FGCasterOverlay/wiki/Profiles-%F0%9F%93%81).
4. **Team score** - Same functionality as the player score block. Press the `↺` button to reset the score to `0`.
### Swaps & Resets Block
![image](./UI_swapresetblock.jpg)<br>
**Swaps block** buttons swap data between player sides.<br>
**Resets Block** resets various values to their default state (default value or empty).
1. **Swap player names** - Also swaps player image, clan tag, player ID, winner/loser tag, and selected character.
2. **Swap player scores**
3. **Swap teams** - Swaps team names, scores, and images.
4. **Swap all** - Swaps all player values, player scores, and team values.
5. **Reset player values**
6. **Reset team values**
7. **Reset all values** - Will reset **ALL** values, including player and team values, match and stage info, and caster values.
### Match Type Block
![image](./UI_matchtypeblock.jpg)
1. **Match type selector** - Selects the match type between `Best Of` and `First To`. Toggling the `S` button will switch the display to the short version - `Best Of #` will display as `BO#`, and `First To #` will display as `FT#`.
2. **Custom text input** - Allows for inputting custom text that will be displayed in place of the preset match type values. This input field is only visible when neither the `BO` nor the `FT` buttons are toggled ON.
3. **Match number selector** - Used for setting the number of matches required for winning the set (the `#` in the `Best Of #` and `First To #`). This input field is hidden by default and is only visible when either one of the `BO` or `FT` buttons is toggled ON.
### Event Stage Block
![image](./UI_stageblock.jpg)
1. **Main Stage selector** - Sets the first half of the event stage title. Can be set independently from the "sub stage" title.
    - **P** = Pools
    - **RR** = Round Robin
    - **GF** = Grand Finals
    - **W** = Winners
    - **L** = Losers
    - **C** = Custom text input - brings up the custom text input field to set a custom value for both Main and Sub stage text.
2. **Sub Stage selector** - Sets the second half of the event stage title. Can be set independently from the "main stage" title.
    - **Q** = Quarterfinals
    - **S** = Semifinals
    - **F** = Finals
    - **R** = Round (brings up the round number selector when activated)
    - **BR** = Bracket Reset
3. **Round number selector** - Select the number of the current round. This block is only visible when the "Round" sub stage is selected.
### Extras Block
![image](./UI_extrablock.jpg)
1. **Caster panel toggle** - Opens up the Casters Panel.
2. **Bracket panel toggle** - Opens up the Bracket Panel.
3. **Settings button** - Opens up the Settings panel.
4. **Top Center Text input field** - Use this to set the custom text for the overlay. In default templates, it is displayed in the middle of the upper informational panel, and between the Match Type and Event Stage texts.
## Casters Panel
![image](./UI_casterspanel.jpg)
1. **Caster name input field** - Used to input the caster names, which, in default overlay templates, are shown at the bottom of the screen.
2. **Caster platform selector** - Each button opens up the field for filling out the tag for that caster's given social media platform. The buttons become colored with each platform's respective color if a value is present for that given caster field. In default overlay templates, the platform tags are visually cycled together with caster names as part of the animation in the overlay. Currently supported platforms are:
    - Twitch
	- Twitter / X
	- YouTube
	- Instagram

Please note that by default, the Twitter / X tag will automatically add a `@` symbol at the start of the tag. If you want to disable this feature, please see how you can do that on [this page](https://github.com/LolJohn11/FGCasterOverlay/wiki/Overlay-Templates-%F0%9F%96%BC#note-on-caster-tags).
## Bracket Panel
![image](./UI_bracketpanel.jpg)
1. **Platform API key fields** - Enter your API key for the respective platform. This is mandatory for making the player import function work. Please follow the instructions on how to get your API keys found in the documentation for each platforms:
	- [Challonge](https://challonge.apidog.io/authorization-1726705m0)
	- [Start.gg](https://developer.start.gg/docs/authentication)
2. **Event link fields** - Input the link to the desired event or bracket in any of the correct formats.
    - **For Challonge:** Either the full link `https://challonge.com/XXXXXXXX` or just the 4-digit event ID `XXXXXXXX`.
	- **For Start.gg:**  `https://www.start.gg/tournament/{TOURNAMENT_NAME}/event/{EVENT_NAME}/brackets/{PHASE_ID}/{PHASE_GROUP_ID}` would be the link format for the full path to a specific event's bracket. You can also only keep everything up to and including the `{EVENT_NAME}` to get all players of the event, or include everything up to and including the `{PHASE_ID}` to get all players from a specific bracket group.
3. **Import buttons** - Pressing either of these buttons will trigger the process of importing the list of players from the respective platform's link.
## Settings Panel
![image](./UI_settingspanel.jpg)
1. **UI Scale** - Use this to adjust the scale of the Controller interface. 90% scale fits into a window half the width of a 1080p screen, while 100% fits into the full width of a 1080p monitor in a vertical orientation. Play around with this setting to find the value that works best for your setup.
2. **Overlay Tempalte Selector** - Switches between available overlay templates.
3. **Force update character list toggle** - When enabled, switching templates or reloading the UI will forcibly update the character list for the game that is tied to the currently selected template. Use this to auto-update character lists for games that already have populated character lists but need to be updated with new ones from the game's web page on [fightersgeneration.com](https://www.fightersgeneration.com/games1.html).
## Additional Notes
- When a button's icon is colored in green (or some other odd color, as in the case of the caster platform buttons), this is used to indicate that some fields inside that button's related panels are populated with data. Use this to check at a glance which fields might be populated and which are empty.