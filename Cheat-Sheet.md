This is a more or less unsorted list of things that I regularly look up. Maybe its usefull to somebody else as well.

## Allwys look in the PlanetCNC_TNG_GCode.pdf first, its located in the Doc folder of you Planet CNC installation!!



### Usefull Links
* Support Forum: https://www.cnczone.com/forums/planetcnc/
* Adding Toolbar Buttons: https://planet-cnc.com/adding-user-toolbar-buttons-planetcnc-tng-software/
* MODBUS communication with FULING VFD DZB300 https://www.cnczone.com/forums/planetcnc/442788-software.html


### MDI&scripting Commands
* =cmd_list() shows all available paths to the Menue items, usefull if you want to make custom buttons etc..
* (print, your text)  prints "your text" in the output windows

### GCodes

* M62 P Q     P outpout number, Q0 = off, Q1 = on
* M63 P Q [E]    P outpout number, Q frequency, E duty cycle
* M63 P R    P outpout number, R RCServo Postion (0-100%) 

### Broken file dialog on lubuntu
OS file dialogs are not working correctly and the tng version is shown which is a bare minimum. Original PlanetCNC tries to use either zenity or kdialog. The call to zenity seems to be broken in Lubuntu 22.04.1 LTS (Jammy Jellyfish) 64 Bit and kdialog is not installed by default.
check if kdialog is installed. if not install it:

sudo apt install kdialog 

restart PlanetCNC 
dialogs should not work.

