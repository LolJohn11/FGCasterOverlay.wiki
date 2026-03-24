> [!NOTE]
> This page was last updated for the app version **1.6.0.** Newer releases might have UI differences not covered by this guide until it gets updated.<br>

This page is designed to help you understand how to operate the Controller UI portion of the app. It can look a little daunting at first, so hopefully this guide will help you get your bearings and start using the Controller to its maximum capacity.

***
## Main Panel

### Player Block
![image](./UI_playerblock.jpg)
1. **Player image selector.** This is where you select an image for the player that is going to be shown in the overlay. Allows for custom image files to be used OR you can pick a country flag from the dropdown selection. ***Hot tip:*** you can quickly jump to a given country by pressing the key with its first letter (keep pressing the key to cycle through all the countries that begin with that letter).
2. **Clan tag field.** Write the player's clan tag here if any ("ABC", "XYZ", etc.).
3. **Player ID toggle.** Upon activation, replaces the player name input field (**4**) with an ID input field. *This value is not displayed anywhere in the default overlay templates.*
4. **Player name field.** Pretty self-explanatory. If a template has the "Tag mode" enabled, you can enter up to two different player names per player side. TO do that, separate the player names by writing `&&` between them in the player name field so that they can be properly displayed in the overlay.
5. **Player profile selector.** Opens a dropdown where you can select a player profile from the existing files to populate the player fields. Useful for quickly loading up player data from a pre-saved list. Saving a player profile from data you currently have entered into the player fields is also supported. You can read more about how to create and manage profiles on this page [here](https://github.com/LolJohn11/FGCasterOverlay/wiki/Profiles-%F0%9F%93%81).
6. **Winner/Loser buttons.** If activated, will display a `[W]` or a `[L]` next to the player's name in the overlay to signify Winner's or Loser's side, respectively. Useful for Grand Finals and bracket resets.
7. **Player score.** Adjust the player's current score by using the `+` and `-` buttons, or simply enter the number manually in the number field.
8. **Team panel button.** Allows to input data for the team that this player's side belongs to (see the **"Team Panel"** section below for more info).
9. **Character selector.** Automatically changes the selection of characters to match the correct game based on what overlay template is currently being used. Allows for multiple characters to be selected if a template has the "Tag mode" enabled. *This value is not displayed anywhere in the default overlay templates.*
#### Team Panel
![image](./UI_teamblock.jpg)
1. **Team image selector.** Works identically as the player image selector, only this time, it selects an image for the team instead.
2. **Team name field.**
3. **Team profile selector.** Works identically to the player profile selector. Once again, if you want to learn more about profiles, check this page [here](https://github.com/LolJohn11/FGCasterOverlay/wiki/Profiles-%F0%9F%93%81).
4. **Team score.** Same functionality as the player score block. Press the `↺` button to reset the score to `0`.
### Swaps & Resets Block
![image](./UI_swapresetblock.jpg)
### Match Type Block
![image](./UI_matchtypeblock.jpg)
### Event Stage Block
![image](./UI_stageblock.jpg)
### Extras Block
![image](./UI_extrablock.jpg)
## Casters Panel
![image](./UI_casterspanel.jpg)
## Settings Panel
![image](./UI_settingspanel.jpg)
## Additional Notes
* When a button's icon is colored in <font color="green">green</font>, this is used to indicate that some fields inside that button's related panels are populated with data. Use this to check at a glance which fields might be populated and which are empty.