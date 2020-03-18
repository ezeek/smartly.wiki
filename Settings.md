'Dashboard Settings' in smartly is a work in progress.  There are dashboard-wide features being developed that are not yet ready for release.  _Stay tuned and thanks for your patience._

***
### Next: <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a><br>
_Zoomy should only be used as a last-resort for per-device dashboard calibration._
***

## Calibration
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

Instead of having to create a separate dashboard for each device , you'll notice the tiles width-wise on your device are perfectly sized to allow the visually correct number of tile columns with additional padding to the right. The idea is that your dashboard should end up looking like an app, not a website. The CSS code that's displayed in the red 'zoomy' helper tile is the current code being used to achieve that visually perfect size. To see it in action, change the size of your browser window while viewing your dashboard.



### Calibrate my Device
**What does it do?** We've put together a database of over a 150 commonly used device 

### Force Display 2 Columns Wide
What this does, how to use it, what to expect, note.

### Add ZOOMY
What this does, how to use it, what to expect, note.

## Examples
**Example 1** - The dashboard settings dialog.
<a href="https://hubitat.ezeek.us/smartly-wiki/05_settings.png"><img src="https://hubitat.ezeek.us/smartly-wiki/05_settings.png" width=auto></a>


## Report a calibration issue or missing calibration
If you have selected your device and the screen doesn't appear to be calibrated, please do the following:
1. Take a screenshot of the smartly 'dashboard settings' page showing which devices you have selected for 'calibrate my device'.
2. Take a screenshot of your dashboard in both portrait and landscape orientations on the device.
3. Copy and paste your 'Layout JSON' into https://pastebin.com and create a link to share.
4. Visit https://whatismyviewport.com and take note of your viewport size both portrait and landscape orientations.  
5. Either create a new issue here on GitHub or post to the release thread in hubitat forums with all of the above information and screenshots.  We will use this information to update our device database and improve on this feature.

***
### Next: <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a><br>
_Zoomy should only be used as a last-resort for device calibration._
***