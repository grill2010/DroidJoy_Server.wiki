# Frequently asked questions

1. [Does DroidJoy work on Xbox, PlayStation or Nintendo Switch?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#1-does-droidjoy-work-on-xbox-playstation-or-nintendo-switch)
2. [Why does my game not detect the virtual gamepad of DroidJoy?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#2-why-does-my-game-not-detect-the-virtual-gamepad-of-droidjoy)
3. [Which games are supported?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#3-which-games-are-supported)
4. [I can't connect more than one Smartphone with the DroidJoy server, what can I do?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#4-i-cant-connect-more-than-one-smartphone-with-the-droidjoy-server-what-can-i-do)
5. [What is the difference between the Lite and the Full version of the DroidJoy app?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#5-what-is-the-difference-between-the-lite-and-the-full-version-of-the-droidjoy-app)
6. [What other possibilities to I have to establish a connection beside WiFi?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#6-what-other-possibilities-to-i-have-to-establish-a-connection-beside-wifi)
7. [I can't establish a connection to the DroidJoy server, what can I do?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#7-i-cant-establish-a-connection-to-the-droidjoy-server-what-can-i-do)
8. [What is the point of DroidJoy? It will never be as good as a real Gamepad!](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#8-what-is-the-point-of-droidjoy-it-will-never-be-as-good-as-a-real-gamepad)
9. [I have a problem with DroidJoy or I have a feature request, can I contact you?](https://github.com/grill2010/DroidJoy_Server/wiki/FAQ#9-i-have-a-problem-with-droidjoy-or-i-have-a-feature-request-can-i-contact-you)

### 1. Does DroidJoy work on Xbox, PlayStation or Nintendo Switch?

Unfortunately no!

DroidJoy works now only on Windows PCs and you have to install the DroidJoy server on your PC in order to communicate with your operating system. Consoles are closed sources and they do not allow to communicate with them in a way to emulate a gamepad. I've already put a lot of effort in creating DroidJoy and I even tried to communicate with a console over a _RemotePlay_ protocol but it just takes too much effort for one single person. Any help in regarding this issue would be highly appreciated.

### 2. Why does my game not detect the virtual gamepad of DroidJoy?

Most likely because it just supports XInput gamepads. Fortunately DroidJoy is finally able to emulate XInput gamepads out of the box. Just navigate to the specific "_Gamepad Tab_" and check the "_XInput_" checkbox. Don't forget to click "_Save Config_" afterwards.

Furthermore, be sure you have started the DroidJoy server before you have started your game or emulator. It could be that they do not recognize gamepads that have been plugged in during their runtime. Simply restart your game if you have plugged in an additional virtual gamepad which you intend to use within the game or emulator.

### 3. Which games are supported?

In general, all games which either supports DInput or XInput gamepads.

Please note: DInput gamepads must be calibrated with the game you want to play and not every game supports both types.

### 4. I can't connect more than one Smartphone with the DroidJoy server, what can I do?

You have most likely just configured one virtual gamepad. If you want to connect a second Smartphone navigate to another "_Gamepad Tab_" and check the "Plugged" checkbox. Don't forget to click "_Save Config_" afterwards. The maximum amount of gamepads which can be configured are four.

In general, you have to configure the same amount of gamepads as the amount of Smartphones which would like to establish a connection to the DroidJoy server.

### 5. What is the difference between the Lite and the Full version of the DroidJoy app?

The Lite version contains ads which must be viewed to unlock certain features and the customize functionality is not available for free. Beside these limitations the lite version contains all features of the full version and you can use it without any time limitation.

The Full version is not available for free but it includes all features and no ads are included. You only have to purchase it one time and you can install it on all your Android devices. If you want to support me I really appreciate a nice review in the Store.

### 6. What other possibilities to I have to establish a connection beside WiFi?

If you don't have any WiFi network available at home, you can also establish a connection via Bluetooth. Please be sure that there are many Bluetooth vendors and not all of them are supported by the DroidJoy server. If the _Bluetooth_ label in the DroidJoy server _Home_ Tab is showing **Availabe** then Bluetooth is supported on your PC. If not, it means that Bluetooth is not enabled or it is not supported on your PC.

You also have the possibility to create a WiFi hotspot with your Smartphone and connect your PC with it. Restart your DroidJoy server and you should be able to establish a connection.

### 7. I can't establish a connection to the DroidJoy server, what can I do?

If your are using WiFi to establish a connection, be sure that your Smartphone and your PC are both registered in the same WiFi network. If they are, be sure that your Antivirus program or your firewall is not blocking the connection attempts.

Restart the DroidJoy server and the DroidJoy app and try it again. If you are still not able to establish a connection feel free to contact me.

### 8. What is the point of DroidJoy? It will never be as good as a real Gamepad!

The intention of DroidJoy was never to replace a real gamepad. It doesn't matter how good or how beautiful you design a virtual controller app on a Smartphone, it will never be able to replace a real gamepad. However, the goal of DroidJoy is it to offer the best virtual gamepad experience you can achieve and to use it as an additional tool beside real gamepads.

Just imagine, you have one gamepads at home and a friend is coming over. You want to play some multiplayer games and you would like to use your projector in your living room. Wouldn't it be inconvenient for your friend if he has to use your Keyboard as input device? Not to mention if your girlfriend also wants to join the game. I always try to improve the user experience of DroidJoy so if you ever have some problems or if you are missing a special kind of feature don't hesitate to contact me.

### 9. I have a problem with DroidJoy or I have a feature request, can I contact you?

Of course!

Don't hesitate to contact me at any time at <a href="mailto:f.grill160@gmail.com">f.grill160@gmail.com</a> or at the DroidJoy [Facebook](https://www.facebook.com/DroidJoy/) page. I will try to reply as soon as possible.