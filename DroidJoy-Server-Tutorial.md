# DroidJoy Server Tutorial

The DroidJoy Server is a program which can be installed on Windows 7 and above. The Server communicates with two open source drivers called [vJoy](http://vjoystick.sourceforge.net/site/) and [ScpVbus](https://github.com/shauleiz/ScpVBus). These two drivers are able to emulate DInput and XInput gamepads. In order to control these virtual gamepads you have to install the DroidJoy App on your Smartphone. The DroidJoy Server is able to handle up to 4 Clients.

## How can I enable XInput emulation for a virtual gamepad?

Just navigate to the specific "_**Gamepad**_" Tab (1-4), select the "_Plugged_" and the "_XInput_" checkbox (checkbox "_Plugged_" is selected by default for Gamepad 1). Don't forget to click "_Save Config_" afterwards.

![Enable XInput emulation](https://raw.githubusercontent.com/grill2010/grill2010.github.io/master/images/droidJoy/help/enable_xinput.jpg)

## I have problems with the virtual XInput device, can I disable this driver?

You can disable the virtual XInput driver called ScpVbus by navigating to the Home Tab and click the "**_Uninstall_**" button in the XInput section.

![Disable XInput driver](https://raw.githubusercontent.com/grill2010/grill2010.github.io/master/images/droidJoy/help/disable_xinput.jpg)

After you've uninstalled the XInput feature you are not able to emulate XInput gamepads anymore. It is not recommended, use this uninstalling feature only if you have some serious problems on your PC. In order to finish the uninstalling process you have to restart your PC. If the XInput driver is not installed you will see an "**_Install_**" button instead of the "**_Uninstall_**" button.

## I have problems with the virtual DInput device, can I disable this driver?

You cannot disable the virtual DInput driver directly in the DroidJoy Server but you can disable it manually. Be sure you've stopped the running DroidJoy Server instance. Navigate to the Windows "_**Device Manager**_" and expand the "_**Human Interface Devices**_" branch. Right click on _**vJoy Device**_ and click disable.

![Disable DInput driver](https://raw.githubusercontent.com/grill2010/grill2010.github.io/master/images/droidJoy/help/disable_dinput.jpg)