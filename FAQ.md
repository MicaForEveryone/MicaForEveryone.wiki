## There's a white/black rectangle on titlebar
It's a bug in DWM and seems like it was there since Windows 8, but looks like it's fixed on build 22557. Mica For Everyone has nothing to do with it.


## Window doesn't have Mica background after enabling Extend Window Frame Into Client Area, and It's not rendering correctly
Just disable it, It doesn't work at all and it is expected to not work. in some special cases like Console Host Window, it works. but in the most apps you would see white text on white background.


## Window is not displaying properly
Create a rule for process or class of this window and set backdrop type and titlebar color to default, also don't enable Extend Frame Into Client Area and Blur Behind. Mica For Everyone will ignore matching windows so it'll displayed as Mica For Everyone is not running.