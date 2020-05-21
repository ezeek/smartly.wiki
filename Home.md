***
| *Home* | <a href="https://github.com/ezeek/smartly/wiki/Instructions" >Instructions</a>  | <a href="https://github.com/ezeek/smartly/wiki/Settings" >Settings</a> | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|

Also see: <a href="#instructional-videos">Instructional Videos</a>
***

## Introducing smartly!

> "Make it prettier and more 'marketable', hubitat sales will increase, hubitat will hire more developers that fix all the things, smartly ends up being unnecessary."

I'm a huge fan of Hubitat, what it stands for and the concept of local automation.  Sadly, when compared to SmartThings, ActionTiles, etc the dashboard was lacking a modern feel. Sure, HE developers allowed Custom CSS so you can do anything you'd like with it, but along with a few basic shortcomings there was no consistent design and no consistent way to 'skin' the dashboard.

> "Let's face it, the stock HE dashboard isn't pretty. Let's give HE an assist to get them over the hump."

With this in mind, and with the help of an excellent team of testers and new friends over the past two months, we've built a user-friendly skin engine.  I hope you'll enjoy using smartly, and I hope you'll continue to support the development by reporting issues and with your patience.

_These skins use image and font assets that are hosted on a CloudFlare mirrored server.  A docker-based locally hosted option with JSinject intelligent switching between local and cloud assets is in development_ (_see_ **<a href="#roadmap">Roadmap</a>**)
<br><br>
## Quickstart
_'Layout JSON' is within your HE Dashboard > 'settings' gear top-right > 'Advanced' tab > 'Layout' tab_
* Visit https://hubitat.ezeek.us/smartly
* Copy and paste your HE Dashboard 'Layout JSON' into the green box.
* Click 'Update'.
* Click 'copy to clipboard' and paste back into your HE Dashboard 'Layout JSON'.
* 'Save JSON' and **refresh** (or when using HE app, back out and click back into your dashboard).
<br>
<a href="https://hubitat.ezeek.us/smartly-wiki/ex_quickstart.mp4"><img src="https://hubitat.ezeek.us/smartly-wiki/ex_preview_quickstart.png" width=50%></a>

## Features
* Title replacement/customization.
* Add personalized/custom labels to image and video tiles.
* Icon replacement _per tile_ and _per state_ with **5200+ modern material design icons** (now with search!) 
* Responsive device screen calibration (no more creating separate dashboards for each device!)
* Visually pleasing 'smartly base' skin and additional skins being actively developed.
* All skins carefully designed to allow for 'half height' tiles (smarter use of space).
* HE dashboard UI facelift (with focus on useable mobile design).

## Screenshots

<a href="https://hubitat.ezeek.us/smartly-wiki/02_paste-to-smartly.png"><img src="https://hubitat.ezeek.us/smartly-wiki/02_paste-to-smartly.png" width=45% align=left></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/03_smartly-update.png"><img src="https://hubitat.ezeek.us/smartly-wiki/03_smartly-update.png" width=45%></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/04_tile-editor.png"><img src="https://hubitat.ezeek.us/smartly-wiki/04_tile-editor.png?" width=45% align=left></a>

<a href="https://hubitat.ezeek.us/smartly-wiki/05_settings.png"><img src="https://hubitat.ezeek.us/smartly-wiki/05_settings.png?" width=45%></a>

## Roadmap
* [built, testing] Make your own skins!  Extensible and dead-simple skin creation. (_see_ **<a href="https://github.com/ezeek/smartly-skins">smartly-skins repo</a>**)
* [in development] Docker-based image, prebuilt specifically for local storage of all required skin assets.
* [in development] JSinject Device Driver for intelligently switching between using local or cloudflare hosted assets.
* [proof of concept done] We have a 'developer' theme in the works that enables full css targeting of the parent tile div, using nothing but CSS and HE's JSON without using psuedo classes or JSinject.  _stay tuned_
* Allow 5200+ material icon chooser to be used per tile TYPE to set default tile type icons.
* Allow simple color and border changes per tile and per tile state.
* Allow replacement of titles on 'thermostat', 'dashboard links' and others that are non-standard.

* Allow replacement of titles on 'dashboard links' and others that are non-standard.

## Changelog
* v1.02 | 3-31-20 | <a href="https://github.com/ezeek/smartly/issues?q=is%3Aissue+is%3Aclosed">issues</a> #41, #42
* v1.01 | 3-28-20 | <a href="https://github.com/ezeek/smartly/issues?q=is%3Aissue+is%3Aclosed">issues</a> #1, #38, #39, #40
* v1.00 | 3-22-20 | initial release

<br><br>
***
| *Home* | <a href="https://github.com/ezeek/smartly/wiki/Instructions" >Instructions</a>  | <a href="https://github.com/ezeek/smartly/wiki/Settings" >Settings</a> | <a href="https://github.com/ezeek/smartly/wiki/Zoomy-(advanced)" >Zoomy (advanced)</a>     |
|-|-|-|-|
***

## https://paypal.me/spelcheck

smartly is and will *always* be free, but the server that it runs on isn't.  we are running on a modest AWS EC2 instance behind CloudFlare [free], which totals up to roughly $100/year.

we graciously accept donations, and they will be put towards covering the cost of the server, but also coffee for 'ludicrous' speed enhancements, bug fixes and support. 

![](https://media.giphy.com/media/TCDHJPxeWgTsY/giphy.gif)