# 🗃️ Making a new template
Simply copy an existing template folder and rename it as desired to get started. All templates reside in the `templates` folder and have the same file and folder structure inside. The file and folder names in your template folder must follow this schema:
```
📁template_name
├── 📁fonts
├── 📁img
├── 📄template.html
└── 📄template.css
```
The files in the `img` and `fonts` folders can be named however you like, just don't forget to change the references to said files in the `template.html` and `template.css`. The usual "EzColor" templates will only feature one image in the `img` folder, which is only used for debug and testing purposes, while the older style templates (like the `default (img)`, the only bundled template with that old structure) use multiple image files to build the overlay visuals.

Once you have your new template files and folders set up and ready, you can modify the template using HTML, CSS, and JavaScript to achieve the desired look and functionality. You can read more about how this can be done in the next section.

# 🎨 Editing a template
> [!NOTE]
> The following instructions are for the templates using the latest EzColor style and structure.<br>
> Please refer to the "[Differences between template types](https://github.com/LolJohn11/FGCasterOverlay/wiki/Overlay-Templates-%F0%9F%96%BC#differences-between-template-types-ezcolor-vs-img)" chapter at the bottom of this page for important info on how to modify the old "IMG" style templates.

> [!TIP]
> - Some style properties might reside in the HTML file, but most of the style properties are stored in the CSS file; either way, look in both files to see exactly where the needed property you seek is. For the most part, individual elements' style properties are in the CSS files, while more general layout styles (for wrappers and containers, for example) are in the HTML files.
> - Developer console in your browser is your friend! If you want to see what's going on in the overlay, or find out the name or the code of a specific element you see in the overlay, open it in your browser using the same link you put in the streaming software as a browser source, and then open the browser console to check the elements. On Chrome-based browsers, for example, you can do it by pressing F12 or Ctrl+Shift+I.
## Game & Tag Mode
Each template has two settings at the top of the `template.html` file that are required to make the character selection and player display mode work correctly.<br>
### Game
The first one is used to assign which game the template is used for:
```
<input type="hidden" id="overlayGame" value="" />
```
To set up this value correctly, go to the [fightersgeneration.com](https://www.fightersgeneration.com/games1.html) website and find the page with your desired game. Once there, copy the last part of the URL without the `.html` part and paste it in between the brackets inside of the `value=""` part of the line.<br>
For example, for Tekken 8, the page is `https://www.fightersgeneration.com/games/tekken8.html`, so this code line should look like this:
```
<input type="hidden" id="overlayGame" value="tekken8" />
```
### Tag Mode
The second line is used to determine whether the template is set to support a tag-based game with more than one character per player and/or two players per side:
```
<input type="hidden" id="isTagGame" value="false" />
```
If your template is for a tag-based game, change this value to `true`, otherwise leave it at the default `false` value.
## Colors
To adjust the colors of the background elements, open the `template.css` file, and at the very top of it, you should see the section called `SVG ELEMENTS COLOR SETTINGS`. Everything in that section of the code up until the text that says `END OF SVG ELEMENTS COLOR SETTINGS` is the settings for editing the colors of the overlay's visual elements. Each block of code has comments to show which group of parameters does what. Default values are provided in the comments next to each line so that you can always go back to the way things were before by posting the default values in place of the actual code.
You can also adjust the colors of the text, if you wish, by writing additional CSS code pointing to specific elements, like this:
```
#element {
	color: #YOUR_COLOR_HEX_CODE;
}
```
In default templates, the player plaques have a gradient background. If you need to change it to a solid color, just switch all of the gradient points to the same color as an easy way to do this.
## Fonts
If you want to change any font used by the overlay, put the desired custom font file into the `fonts` folder inside of the template folder, and then refer to that file in the `template.css` like this:
```
@font-face {
	font-family: 'FONT NAME';
	src: url('fonts/FONT NAME.otf');
	font-weight: normal;
	font-style: normal;
}
```
Replace the `FONT NAME` with the name of the file, and don't forget to write the correct file extension that matches the format of the font (`.ttf`, `.otf`, or other).<br>
After that, specify that specific font for the desired text element via the CSS:
```
#element {
	font-family: 'FONT NAME';
}
```
If you want to change the font for the *entire* overlay, you can address the `body` element within the CSS instead of specific elements.<br>
**Note:** Changing fonts for the overlay will most likely require size and position adjustment for the overlay elements, so keep that in mind if you decide to do this. You will also need to adjust the Text Autofit settings to make sure that it functions correctly for our new font and text size (explained in [this section](https://github.com/LolJohn11/FGCasterOverlay/wiki/Overlay-Templates-%F0%9F%96%BC#data-elements-text--images)).
## Shapes & Background Elements
Background images are defined at the top of the `debug-bg-container` class element.<br>
In default templates, the following images are included:
- Player 1 & 2 plaques, with and without the block for an image (4 images total)
- Team 1 & 2 plaques, with and without the block for an image (4 images total)
- Top info row background
- Bottom caster row background

If you wish to replace the SVG images with your own, please keep the following in mind:
- In order for the shadow effect not to be clipped by the edges of the SVG's bounding box, you may need to adjust the `viewBox` parameter of an SVG element, together with `width` and `height` parameters.
- For the player/team images, they must live inside of the player/team plaque SVG elements as an `<image>` HTML tag, and be bound by the `clipPath` defined inside of the SVG, which is the same size and shape as the visible drawn box for the images. It is recommended to keep the `preserveAspectRatio` settings the same, but you are welcome to try different alignment modes for the images depending on your use case.
- If you are working with Adobe Illustrator, these are the recommended export options for saving the SVG images:
    - Styling: Inline Style
	- Font: SVG
	- Images: Preserve
	- Object IDs: Layer Names or Unique (*you will have to rename them either way to match the existing code*)
	- Decimal: 2
	- Minify: OFF
	- Responsive: OFF
## Data Elements (Text & Images)
The actual data elements, consisting of text (and some images), are contained within the `scoreboardContainer` class element. In default templates, the data for the player character and the player ID is not shown anywhere, but it is being fed into the template, as you can see from the following JS part of the template code:
```
const p1Char = Array.isArray(p1.character) ?
	p1.character.join(', ') :
	(p1.character || '')
	.trim();
const p2Char = Array.isArray(p2.character) ?
	p2.character.join(', ') :
	(p2.character || '')
	.trim();

const p1ID = (p1.id || '')
	.trim();
const p2ID = (p2.id || '')
	.trim();
```
So if you wish to add them to the actual overlay display, you can do that by applying the same approach that is used for other similar data elements already present in the template.<br>
You can also change the settings for how Text Autofit function works in case you change the font or text box sizes for the overlay elements. To do that, find the `Text Autofit` section in the template's JS code and go to the `textFitConfig` function, where you can set the maximum and minimum font sizes of different elements.<br>
You can also adjust, remove, or create your own buffers if you need to fine-tune the text size by going further down the code until you find the `fitAllTextElements` function, where you can find the following section that governs the text buffers:
```
// Adjust buffers for specific elements
if (selector.includes('team1Name') || selector.includes('team2Name')) {
	buffer = 5;
} else if (selector.includes('topText')) {
	buffer = 5;
} else if (selector.includes('.score')) {
	buffer = 5;
} else if (selector.includes('team1Score') || selector.includes('team2Score')) {
	buffer = 0;
}
```
### Note on Caster tags
Default templates include a feature that automatically adds an `@` symbol before the Twitter \ X tag of a caster. If you wich to disable this functionality, or add it to other social media caster tags, navigate to the JS code of the HTML file inside the `socket.on('update_scoreboard', data => {` function that says `caster1Info` and `caster2Info`, where you can change this with a replacement code line already prepared for you - just replace the actual code with the one that is in the comment to those groups of code.
## Animations

### Intro\Loading Animation
Default templates include a "start-up" animation where the overlay elements slide into the screen on overlay load or refresh.<br>
The animation is assigned to each animated element via the `data-anim` property in the HTML, with possible values being `up`, `down`, `left`, and `right`, which are the direction the element will slide **towards** during the animation. For example, an element sliding from top to bottom (appearing from the top of the screen and sliding downward) will have a `data-anim="down"` property. Note that since the data elements (images & text) and the background images are separate elements, be sure to assign the same animation parameters to them if you want them to be in sync with one another during the animation cycle.<br>
If you wish to adjust the timing of the animation, you can do so in the `template.css` file by scrolling down to the section titled `Overlay animation keyframes` and adjusting the parameters there.
### Casters
In default templates, the caster block at the bottom of the overlay cycles through the caster names and all available (e.g., non-empty) social media tags for said casters. To adjust how long each "stage" of the cycle stays visible on screen, find the `Caster animation cycle` section of the JS code and inside, look at the `displayDurations` constant, where you can adjust the duration for each "stage" of the cycle individually (the number next to each stage is the time in milliseconds):
```
const displayDurations = {
	name: 20000,
    twitch: 6000,
    twitter: 6000,
    youtube: 6000,
    instagram: 6000
};
```
***

## Differences between template types (EzColor vs IMG)
The old template style (IMG) relies on raster images to create overlay visuals instead of using dynamic SVG elements. You can see an example of such a template in the form of the `default (img)` template. Thus, the process for modifying such a template differs slightly from the methods used for the rest of the templates. The differences are as follows:
- The images for the overlay elements must all be the size of the full overlay canvas (1920x1080 by default) to ensure proper alignment. The position of the elements can be adjusted in the template's code, of course, but the size recommendation still stands for all images except masks (see next point).
- Unlike the SVG-style template, the images for the players and teams exist as separate entities inside the `scoreboardContainer` class element, together with the rest of the data elements, not inside the SVG dynamic elements.
- By default, the elements that display images for Teams use mask image files (`img_mask_t1.png` and `img_mask_t2.png` respectively in the default template) to trim the resulting image to the rough shape of the background teams' plaques. Keep this in mind when changing the plaques.
- Last but not least, since this kind of template uses raster images, any changes to shapes, sizes, colors, etc. must be done by editing the images themselves and cannot be easily done via code manipulation of the template files.