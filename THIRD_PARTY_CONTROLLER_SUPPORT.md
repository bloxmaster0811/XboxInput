# third-party controller support

XboxInput currently supports the official wired Microsoft Xbox One and Xbox Series
controller families listed in the README. Third-party controllers are not enabled by
default because different brands can use different USB protocols, input formats and
rumble commands even when they look like an Xbox controller.

This guide originally explains how to submit a useful compatibility request without risking your
normal XboxInput installation.

I no longer have the time to keep up to date with the myriad of requests but anyone is free to use the probe to develop their own forks of XboxInput with support.


- Download the probe 

https://github.com/bloxmaster0811/XboxInput/releases/download/v1.2/XboxInputCompatProbe.xex

## Run the compatibility probe

1. Copy `XboxInputCompatProbe.xex` to the console, for example `Hdd:\XboxInputCompatProbe.xex`.
2. Add only the probe as a plugin, then reboot.
3. Wait until the dashboard is fully loaded.
4. Plug in only the controller you want checked. Do not plug in USB storage or other
   controllers during the probe.
5. Wait at least five seconds.
6. Retrieve `HDD:\XboxInputCompatProbe.log` with FTP or USB.
7. Remove the probe entry, and reboot.

The probe is observation only; Its designed to record only the USB information such as vendor ids given to the console in order to assess it.


