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

# 🎨 Editing a template (WIP)
> [!NOTE]
> The following instructions are for the templates using the latest EzColor style and structure.<br>
> Please refer to the "[Differences between template types](https://github.com/LolJohn11/FGCasterOverlay/wiki/3.-Overlay-Templates-%F0%9F%96%BC%EF%B8%8F#differences-between-template-types-ezcolor-vs-img)" chapter on this page for important info on how to modify the old "IMG" style templates.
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

## Fonts

## Shapes & Background Elements

## Data Elements (Text & Images)

## Animations
### Intro\Loading Animation
### Casters

***

## Differences between template types (EzColor vs IMG)
The old template style (IMG) relies on raster images to create overlay visuals instead of using dynamic SVG elements. You can see an example of such a template in the form of the `default (img)` template. Thus, the process for modifying such a template differs slightly from the methods used for the rest of the templates. The differences are as follows:
- The images for the overlay elements must all be the size of the full overlay canvas (1920x1080 by default) to ensure proper alignment. The position of the elements can be adjusted in the template's code, of course, but the size recommendation still stands for all images except masks (see next point).
- By default, the elements that display images for Teams use mask image files (`img_mask_t1.png` and `img_mask_t2.png` respectively in the default template) to trim the resulting image to the rough shape of the background teams' plaques. Keep this in mind when changing the plaques.
- Last but not least, since this kind of template uses raster images, any changes to shapes, sizes, colors, etc. must be done by editing the images themselves and cannot be easily done via code manipulation of the template files.