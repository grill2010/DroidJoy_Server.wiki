# Troubleshooting

1. [Firewall](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#1-firewall)
2. [Antivirus program](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#2-antivirus-program)
3. [Network](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#3-network)
4. [Bluetooth](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#4-bluetooth)
5. [DroidJoy Server](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#5-droidjoy-server)
6. [Game support](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#6-game-support)
7. [Others](https://github.com/grill2010/DroidJoy_Server/wiki/Troubleshooting#7-others)

### 1. Firewall

The most common reason for connection problems is the firewall. To enable an interference-free communication you have to make an exception for the DroidJoy Server in your firewall and restart the Server afterwards. Furthermore be sure that port **4268** and **4269** are open. If you are using Bluetooth to establish a connection, be sure that your PC is set to visible.

### 2. Antivirus program

Sometimes your Antivirus program (Antivir, Kaspersky, Norton etc.) is blocking the network capabilities of the DroidJoy Server. You could try to make an exception for the DroidJoy Server in your Antivirus program and restart your Server afterwards.

If it doesn't work please contact the support team of you specifc Antivirus program.

### 3. Network

If you are using WiFi, it is important that your Smartphone and your PC are registered in the same network. If not, you are not able to establish a connection.

If you have some problems with your WiFi and your Bluetooth you can either create a mobile hotspot or you can share your Smartphone's internet connection with USB tethering.

### 4. Bluetooth

The DroidJoy Sever is using an API from [32feet](https://github.com/inthehand/32feet) to enable Bluetooth communication. Unfortunately, there are several Bluetooth vendors on the market and not all of them are supported by the API. If the DroidJoy Server will not be accessible via Bluetooth, it will be shown in the DroidJoy Server _Home Tab_.

Please be sure that you have enabled Bluetooth on your PC and check if your PC is set to visible.

### 5. DroidJoy Server

If the DroidJoy Server installer gets stuck on your PC you can try to download the special manual installer package from [here](https://github.com/grill2010/DroidJoy_Server/releases). Extract the package and just follow the instructions in the README file.

### 6. Game support

If your game is not recognizing the DroidJoy virtual gamepad, please try to enable the XInput mode. Just navigate to the desired _Gamepad Tab_ and check the _XInput_ checkbox. Don't forget to click save afterwards. Restart your game and it should be able to detect a virtual Xbox 360 gamepad.

If your game is not supporting XInput devices and you have to use the standard DInput virtual gamepad, be sure you have calibrated the virtual DInput gamepad with the game you want to play in order to make it work.

### 7. Others

If you still have any problems, please feel free to contact me at <a href="mailto:f.grill160@gmail.com">f.grill160@gmail.com</a>. I will do my best to help you with your problem.




