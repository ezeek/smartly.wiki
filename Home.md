I'm a huge fan of Hubitat and the concept of local automation, but as a web developer (with a graphic design background) I couldn't sleep at night with how the stock HE dashboard looks.  I built a decent looking dash for my purposes, which isn't too difficult because HE give us the ability to use our own CSS.  

Initially I shared my JSON with some cobbled together instructions, but with the help of a team of testers and fellow developers over the past two months, I built it into an extensible skin engine.  I hope you'll enjoy using smartly, and I hope you'll continue to support the development by reporting issues and with your patience.

_These skins use image and font assets that are hosted on a CloudFlare mirrored server.  A docker-based locally hosted option with JSinject intelligent switching between local and cloud assets is in development_ (_see_ **<a href="#roadmap">Roadmap</a>**)

***
### Next: <a href="https://github.com/ezeek/smartly-archive/wiki/Instructions" >Instructions</a>
***


## Quickstart
* Visit https://hubitat.ezeek.us/smartly
* Copy and paste your HE Dashboard JSON into the green box
* Click 'Update'
* Click 'copy to clipboard' and paste back into your HE Dashboard.
* 'Save JSON' and **refresh** (or when using HE app, back out and click back into your dashboard).

## Features
* Title replacement/customization.
* Add personalized/custom labels to image and video tiles.
* Icon replacement _per tile_ and _per state_ with **5200+ modern material design icons** (now with search!) 
* Intelligent device screen calibration (no more creating separate dashboards for each device!)
* Visually pleasing 'smartly base' skin and additional skins being actively developed.
* All skins carefully designed to be compatible with 'half height' tiles (smarter use of space).
* HE dashboard UI facelift (with focus on useable mobile design).

## Screenshots

insert 5-6 screenshots


## Roadmap
* Allow for use of forked smartly-skin GitHub repos (make your own skins!)
* Docker-based image prebuilt specifically for local storage of all required skin assets.
* JSinject Device Driver for intelligently switching between using local or cloudflare hosted assets.

<br><br>

***
### Next: <a href="https://github.com/ezeek/smartly-archive/wiki/Instructions" >Instructions</a>
***