'Dashboard Settings' in smartly is a work in progress.  There are dashboard-wide features being developed that are not yet ready for release (colors, icons, mods) _Stay tuned and thanks for your patience._

***
| <a href="https://github.com/ezeek/smartly/wiki/Home" >Home</a> | <a href="https://github.com/ezeek/smartly/wiki/Instructions" >Instructions</a>  | *Settings* | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|

_Zoomy should only be used as a last-resort for per-device dashboard calibration._
***

## Calibration

> "Your dashboard should end up looking like an app, not a website."

_This is an experimental feature._ If you cannot find your device or a particular device calibration doesn't appear to be working, please: <a href="#report-a-calibration-issue-or-missing-calibration">Report a calibration issue or missing calibration</a>

**OLD METHOD:**
* Create a separate dashboard for each device.
* Change the grid column width so that the tiles fit widthwise on the screen.
* Change font size and icon size to accommodate different screen sizes per dashboard.
* Leave grid column width empty and rely on HE 'auto width' feature.

**NEW METHOD:** (_see_ **Example 1**)
* Select each of your devices within 'Calibrate my Dashboard' feature.
* smartly automatically builds and injects advanced CSS media queries per device, per orientation.
* smartly automatically adjusts the size of the dashboard for best readability per device, per orientation.
* smartly automatically determines the visually best number of columns to show per device, per orientation.
* profit.

### "Calibrate my Dashboard"
We've put together a database of over 150 commonly used devices to be easily selected for automated dashboard calibration.  By selecting your device in this field, smartly will make intelligent visual choices and calculations for each selected device and each orientation so that regardless of the device you are viewing your dashboard with, it will look 'app-like'.

### "Force Display 2 Columns Wide"
If your device viewport (_different from screen resolution_) is over 375px wide, smartly may determine that your dashboard should display 3 columns wide.  If you prefer to show 2 columns wide, _also_ add your device here.

### "Add ZOOMY"
(_see_ **Example 2**) If your device isn't in our database, or you would like to build your own advanced CSS media query using smartly, you can temporarily add 'zoomy' calibration helper tile to do all the math and provide you with the CSS needed to get the job done.  _This should be used as a last resort, as we'd prefer to <a href="#report-a-calibration-issue-or-missing-calibration">report a missing calibration</a> so that we can quickly add it to the database and it can be used by all._

## Videos
<br>
<a href="https://hubitat.ezeek.us/smartly-wiki/ex_calibration.mp4"><img src="https://hubitat.ezeek.us/smartly-wiki/ex_preview_calibrate.png" width=75%></a>



## Examples
**Example 1** - The dashboard settings dialog.<br><br>
<a href="https://hubitat.ezeek.us/smartly-wiki/05_settings.png"><img src="https://hubitat.ezeek.us/smartly-wiki/05_settings.png" width=auto></a>

<br><br>

**Example 2** - The dashboard settings dialog, 'add ZOOMY' checkbox.<br><br>
<a href="https://hubitat.ezeek.us/smartly-wiki/ex_add-zoomy.png"><img src="https://hubitat.ezeek.us/smartly-wiki/ex_add-zoomy.png" width=auto></a>


## Report a calibration issue or missing calibration
If you have selected your device and the screen doesn't appear to be calibrated, please do the following:
1. Take a screenshot of the smartly 'dashboard settings' page showing which devices you have selected for 'calibrate my device'.
2. Take a screenshot of your dashboard in both portrait and landscape orientations on the device.
3. Copy and paste your 'Layout JSON' into https://pastebin.com and create a link to share.
4. Visit https://whatismyviewport.com and take note of your viewport size both portrait and landscape orientations.  
5. Either create a new issue here on GitHub or post to the release thread in hubitat forums with all of the above information and screenshots.  We will use this information to update our device database and improve on this feature.

***
| <a href="https://github.com/ezeek/smartly/wiki/Home" >Home</a> | <a href="https://github.com/ezeek/smartly/wiki/Instructions" >Instructions</a>  | *Settings* | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|

_Zoomy should only be used as a last-resort for device calibration._
***