**Tip:** Scroll down and take a look at the <a href="#examples">Example images</a> before starting to get orientated.

> "Let us know if any instructions could use improvement. Thanks!"

***
| <a href="https://github.com/ezeek/smartly/wiki/Home" >Home</a> | *Instructions*  | <a href="https://github.com/ezeek/smartly/wiki/Settings" >Settings</a> | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|
***

## Let's get started

_Before using this utility, BACKUP your existing JSON for each Dashboard you plan to work with._

* On your HE Dashboard, click the 'gear' icon (*settings*).
* It is recommended you click the *Settings* > *Advanced* > *CSS* tab, select and DELETE all your existing CSS before proceeding. 
* Go to *Settings* > *Advanced* > *Layout* and copy all of the text within the text area of the Layout JSON page. (_see_ **Example 1**)
* Open https://hubitat.ezeek.us/smartly in another browser tab.
* Paste the copied JSON into the ' *Your Layout JSON* ' text area of 'smartly' in that browser tab. (_see_ **Example 2**)
* Choose the skin you would like to use or leave it as the default.
* Choose the settings you wish to update (see *Update Options* below).  ***It is highly recommended you leave all options checked.***


### Click 'Update' ###
You'll be presented with a preview grid of dashboard, and a settings 'gear' for additional dashboard-wide settings. (_see_ **Example 3**)

* By clicking on a tile in the preview grid, you will be given options to change/replace titles, icons and to add labels (if applicable). (_see_ **Example 4**)
* The 'settings' gear to the top-right of the preview grid opens the 'Settings' page. (_see_ **Example 5**)
* If changes are made, be sure to click 'Save' and ' *Update* ' your JSON again.

### Click 'Copy to Clipboard' ###
* Back in your HE Dashboard, in the *Settings* > *Advanced* > *Layout* tab, DELETE all the previous JSON code and PASTE the updated JSON that had been copied to your clipboard.
* Click ' *Save Layout JSON* '.
* REFRESH your Dashboard, or if the HE app, back out of the dashboard and re-open it.

### Did you remember to refresh your dashboard after saving your updated JSON?
_If within the HE app, back out and click back in to your Dashboard._

***

## Notes

### 'half height' tiles and your first update
> "This may take a little legwork to go through and rearrange on the new open real estate, but you'll only have to do this once."

(_see_ **Example 6**) After updating your JSON for the first time, many tiles that were 1x1 will now be 'half height'. This allows for simple tiles with short titles (or tiles with shortened replacement titles) to take up less space. Some require more space, like dimmers, thermostats, etc which will be set as 2x height (square) by default. To make any tile square again, simply make the tile 2x height. This may take a little legwork to go through and rearrange on the new open real estate, but you'll only have to do this once.

After getting things how you'd like them, run your JSON through smartly again to ensure your grid rows and columns are re-calculated correctly.  Additionally, this is a good time to shorten any titles that wrap to 2 lines but otherwise would look great as a half-height tile.  

### Update Options
> "Sorry, no changes allowed until we have our color templates finalized in the skins."

(_see_ **Example 2**) I recommend keeping everything as defaults for now.  As you become more experienced with using smartly, using these options you can mix different skins, potentially using colors, fonts and/or styling from another.

* [default] **Tile Color Templates (custom Colors)** - updates all of the color templates for tile types and their corresponding states from 'smartly-base' skin and any selected skin you've chosen.
* [default] **CSS (formatting and icons)** - updates visual styles with default icon replacements, visual enhancements and UI enhancements from 'smartly-base' skin and any selected skin you've chosen.
* [default] **Recommended settings (grid gap, rounded corners, etc)** - required in order to have smartly curated design alignment of elements within tiles.

<br><br>

***
| <a href="https://github.com/ezeek/smartly/wiki/Home" >Home</a> | *Instructions*  | <a href="https://github.com/ezeek/smartly/wiki/Settings" >Settings</a> | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|
***


<br><br>
## Examples

***
**Example  1** - 'Select All' and copy your 'Layout JSON' to your clipboard.
***
<a href="https://hubitat.ezeek.us/smartly-wiki/01_copy-from-he.png"><img src="https://hubitat.ezeek.us/smartly-wiki/01_copy-from-he.png" width=auto></a>



<br><br>

***
**Example 2** - Paste your 'Layout JSON' into smartly 'Your Layout JSON' box and click 'Update'.
***
<a href="https://hubitat.ezeek.us/smartly-wiki/02_paste-to-smartly.png" border=1><img src="https://hubitat.ezeek.us/smartly-wiki/02_paste-to-smartly copy.png" width=auto></a>

<br><br>

***
**Example 3** - Dashboard preview grid and 'dashboard settings' gear are shown.<br><br>
_At this point you can either just click 'copy to clipboard' or make changes, 'Update' again and then 'copy to clipboard'._
***

<a href="https://hubitat.ezeek.us/smartly-wiki/03_smartly-update.png"><img src="https://hubitat.ezeek.us/smartly-wiki/03_smartly-update copy.png" width=auto></a>

<br><br>

***
**Example 4** - Edit a tile by clicking on it within the preview grid.
***
<a href="https://hubitat.ezeek.us/smartly-wiki/04_tile-editor.png"><img src="https://hubitat.ezeek.us/smartly-wiki/04_tile-editor.png" width=auto></a>

<br><br>

***
**Example 5** - Edit the Dashboard Settings by clicking on the 'settings' gear.<br><br>
_This is where you'll select your device (if available) within 'Calibrate my Device' feature._ (_see_ <a href="https://github.com/ezeek/smartly/wiki/Settings">Settings</a>)
***
<a href="https://hubitat.ezeek.us/smartly-wiki/05_settings.png"><img src="https://hubitat.ezeek.us/smartly-wiki/05_settings.png" width=auto></a>

<br><br>

***
**Example 6** - After 'copy to clipboard' and pasting your updated 'Layout JSON' back into HE.  'Save JSON' and REFRESH.

**Note:** As smartly has optimized the tile height for 'half-height' tiles, you'll now have more real estate to work with. Some tiles have long titles that wrap into the second line and push the icon down, but **don't let that discourage you** from leaving them as half-height!  Make note of them and you can shorten the titles later.
***


<a href="https://hubitat.ezeek.us/smartly-wiki/06_postsave.png"><img src="https://hubitat.ezeek.us/smartly-wiki/06_postsave.png" width=auto></a>

<br><br>

***
**Example 7** - After rearranging tiles and adding some text tiles for labels, etc it's time to copy and paste your HE JSON into smartly again and doing another 'Update'.  This time we'll replace those long titles!

**Note:** By default, many of your tiles will have very descriptive names like "Basement West Smoke Detector" or "Front Door Schlage Lock".  I challenge you to rely on the tile colors and icons to tell the story of the tile, and shorten the title to "Front Door".  Even with that short title, it will _obviously_ be your lock based on the icon and the color of the tile.  Do this often and you'll take full advantage of smartly.
***



<a href="https://hubitat.ezeek.us/smartly-wiki/06_after-pretitle.png"><img src="https://hubitat.ezeek.us/smartly-wiki/06_after-pretitle.png" width=auto></a>

<br><br>

***
**Example 8** - After shortening a few titles, you'll start to see the potential of smartly.
***
<a href="https://hubitat.ezeek.us/smartly-wiki/07_after-posttitle.png"><img src="https://hubitat.ezeek.us/smartly-wiki/07_after-posttitle.png" width=auto></a>

<br><br>

***
**Example 9** - Try a different skin! _Skin tile template colors are in active development._
***
<a href="https://hubitat.ezeek.us/smartly-wiki/09_smartly.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_smartly.png?" width=45% align=left></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_smartly-dark.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_smartly-dark.png?" width=45%></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_coastal.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_coastal.png?" width=45% align=left></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_evergreen.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_evergreen.png?" width=45%></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_wander.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_wander.png?" width=45% align=left></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_studio.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_studio.png?" width=45%></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_studio-dark.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_studio-dark.png?" width=45% align=left></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/09_nebula.png"><img src="https://hubitat.ezeek.us/smartly-wiki/09_nebula.png?" width=45%></a>
<br><br>

***
| <a href="https://github.com/ezeek/smartly/wiki/Home" >Home</a> | *Instructions*  | <a href="https://github.com/ezeek/smartly/wiki/Settings" >Settings</a> | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|
***
