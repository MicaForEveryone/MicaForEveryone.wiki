## There's a white/black rectangle on titlebar
It's a bug in DWM and seems like it was there since Windows 8, but looks like it's fixed on build 22557. Mica For Everyone has nothing to do with it.


## Window doesn't have a backdrop background after enabling Extend Window Frame Into Client Area, or it's not rendering correctly
Just disable it. In some special cases like Console Host Window, it works. In most apps you would see white text on white background.


## Window is not displaying properly
Create a rule for process or class of this window and set backdrop type and titlebar color to default, also don't enable Extend Frame Into Client Area and Blur Behind. Mica For Everyone will ignore matching windows so it'll displayed as Mica For Everyone is not running.

## Is there any way to apply Mica to a browser's titlebar?
### Firefox
Use [Wavefox](https://github.com/QNetITQ/WaveFox) theme.

### Chromium
  - **NOTE:** The following instruction may not apply to all Chromium browsers.
  - Use the `--disable-windows10-custom-titlebar` command line flag.