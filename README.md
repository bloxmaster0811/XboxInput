# XboxInput  — Use Xbox One/Series Controllers on your modded Xbox 360!
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/bloxmaster0811/XboxInput/total?logo=github&link=github.com%2Fbloxmaster0811%2FXboxInput%2Freleases%2F)
 ![GitHub Release](https://img.shields.io/github/v/release/bloxmaster0811/XboxInput?style=flat&logo=github&link=https%3A%2F%2Fgithub.com%2Fbloxmaster0811%2FXboxInput%2Freleases%2F)
 ![GitHub Repo stars](https://img.shields.io/github/stars/bloxmaster0811/XboxInput?style=flat&logo=github) [!["Buy Me A Coffee"](https://raw.githubusercontent.com/pachadotdev/buymeacoffee-badges/main/bmc-yellow.svg)](https://www.buymeacoffee.com/bloxmaster0811)
 


Use wired official Xbox One and Xbox Series controllers as standard Xbox 360
gamepads on a modded Xbox 360 .

Controllers compatible with this includes Xbox One, One S, Elite, Elite Series
2, and Series X|S wired controllers.

Full Xbox 360 Controller functionality with rumble.

Multiple controllers up to 4 connected are supported! Please report any problems to the issues page!

This repository has been archived by me as I feel this plugin has achieved what I set out to do when creating this and can no longer contribute to its development.
Anyone is free to fork the plugin and contribute to that with extra features as per the GPL-3.0 license.

## Installation
Copy to the Hard drive or any other location to be added from within Dashlaunch or installed manually via the launch.ini

Incompatible with Hiddriver 360!

1. Download from [Here](https://github.com/bloxmaster0811/XboxInput/releases/)
2. Copy `XboxInput.xex` to the hard drive or any usb location.
3. Add from within Dashlaunch or add `pluginN = HDD:\XboxInput.xex` to the `[Plugins]` section of the
   DashLaunch `launch.ini` replacing N with the appropriate plugin index; see `launch.ini.example`.
4. Reboot with the controller disconnected. Once the dashboard is running,
   connect it by USB.

The controller may not turn on by itself! You will need to press the guide button to manually wake the controller

If the controller does not connect straight away unplug and replug the cable.

If you're still having problems, check if there are any firmware updates available for your controller. You can use the Xbox Accessories app on PC or Xbox to do so.

Tested working with Xbox One S controller and Xbox Series Controller on an RGH 3 Console
## Building
See `BUILDING.md`.
This project requires the Xbox 360 XDK and Visual Studio 2010. 

## Credits
Thanks to EnTim23 who made the Hiddriver360 project and helped provide the backend virtual controller configuration and mapping https://github.com/EinTim23/hiddriver360

Thanks to Durg5 who made the riffmaster-rgh360 project who saved me the headache of figuring out the GIP transport https://github.com/Durg5/riffmaster-rgh360

Thanks to the various authors who wrote the Linux xpad driver which provided useful reference points and implementations of controller functionality. https://github.com/torvalds/linux/blob/master/drivers/input/joystick/xpad.c
## licensing
This release is GPL-3.0. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
