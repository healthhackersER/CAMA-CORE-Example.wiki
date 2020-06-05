You can find some documentation on how to debug the react native environment on this [react-native documantation](https://reactnative.dev/docs/debugging).

Most of the documentation you will find is for debuging IOs environment. 
If you have IOs device ... go for it!
If not ... Good luck!

In this HowTo I will present the way you can debug Android devices, attached via USB and connecting VSCode to the packager. This enables you to place Breakpoints, display local and class variables and execute walkthroughs to debug your code insted of fishing for issues based on logging or prints.

It should be as simple as

1. Run Android  
   ```npm run android```
2. Run `Attach to packager` in VSCode debugging cofinguration.

# Step 1 - Run Android
Run the application and wait till you see eather your emulator popping up or the application on your device connected via USB. If you connect your device via USB make sure you have the developers option on an you allow the connection between your developer machine and your android device.

**Command:**
`npm run android`

> The process takes some time and memory to build and load everything required. 
> (Surface Pro 6 - i7-8650U CPU @ 1,9GHz - 8,00 GB Memory - Running the emulator takes more than 5min).  
> **Make sure you have enough memmory**.
> Debugging on an real device, attached via USB is much faster!

## Success
Your environment is loaded successfull once:
1. **Packager** is loaded. The NodeJS window displays a welcome message.

**Emulator**  
2. **Emulator** Window is openend and device displayed  
3. **Chrome Debugging Tab** is openend  

**USB Debugging**  
4. **Application loaded** on device  

Dont close the NodeJS Window. You can change the code and hit the "r" button to reload the application. 
If you want to attach VSCode to the packager no other debuger should be attached. Close the Chrome Debuging Tab to debug in VSCode.

# Packager
```


               ######                ######
             ###     ####        ####     ###
            ##          ###    ###          ##
            ##             ####             ##
            ##             ####             ##
            ##           ##    ##           ##
            ##         ###      ###         ##
             ##  ########################  ##
          ######    ###            ###    ######
      ###     ##    ##              ##    ##     ###
   ###         ## ###      ####      ### ##         ###
  ##           ####      ########      ####           ##
 ##             ###     ##########     ###             ##
  ##           ####      ########      ####           ##
   ###         ## ###      ####      ### ##         ###
      ###     ##    ##              ##    ##     ###
          ######    ###            ###    ######
             ##  ########################  ##
            ##         ###      ###         ##
            ##           ##    ##           ##
            ##             ####             ##
            ##             ####             ##
            ##          ###    ###          ##
             ###     ####        ####     ###
               ######                ######

                 Welcome to React Native!
                Learn once, write anywhere



To reload the app press "r"
To open developer menu press "d"
```

# Step 2 - Attach VSCode to Packager
**Prerequisite**: [React-Native-Tools Extansion](https://marketplace.visualstudio.com/items?itemName=msjsdiag.vscode-react-native) installed.

Navigate to the Debug Tab in VSCode. From the drop down menu pick the option `Attach to the packager` and click on the play butten.

You are connected if you see this message:
```
Der Debugger-App-Worker wird gestartet.
Es wurde eine Verbindung zwischen dem Proxy (Paketerstellungs-Manager) und der React Native-Anwendung eingerichtet.
```
# Step 3 - Start Debugging
Add a breakpoint to some functions and reload the application.
You can reload the application by opening the NodeJS Screen and pressing "r". Once the code is executed VSStudio will stop and you can inspect your variables or walk trough the functions. A detailed tutorial on Debugging with VSCode can be found [here](https://code.visualstudio.com/Docs/editor/debugging).

## 🤮 Debuggen nicht möglich

### Bereits ein Debugger mit dem Paketerstellungs-Manager verbunden
```
Der Debugger-App-Worker wird gestartet.
Es wurde eine Verbindung zwischen dem Proxy (Paketerstellungs-Manager) und der React Native-Anwendung eingerichtet.
Die Verbindung zwischen Proxy (Paketerstellungs-Manager) und React Native-Anwendung wurde getrennt. Es wird in Kürze versucht, die Verbindung erneut herzustellen...
Debuggen nicht möglich. Es ist bereits ein anderer Debugger mit dem Paketerstellungs-Manager verbunden. Schließen Sie ihn, bevor Sie erneut versuchen, ein Debugging mit VSCode durchzuführen. (error code 505)
```
Look out for the **Chrome Debugging Tab** which had been opened on startup with the `run android` command and close it. Then try to attach again.

