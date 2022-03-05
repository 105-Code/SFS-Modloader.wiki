# Installation on Windows
Go to releases and download modloader-windows version you need. Once decompressed, follow the next steps.

1. First, copy "doorstop_config.ini" and "winhttp.dll" into "Spaceflight Simulator Game" folder next to "Spaceflight Simulator.exe".  
![Imgur](https://i.imgur.com/tXfPMNY.png)  
These files is used to inject modloader code into unity game. the code for these files can be found at [this repo](https://github.com/NeighTools/UnityDoorstop)  

2. Copy "0Harmony.dll" and "ModLoader.dll" from "Managed" folder to "Spaceflight Simulator_Data/Managed"  
  ![Imgur](https://i.imgur.com/26JJeb7.png)  
  "0Harmony.dll" is used to inject code into game in runtime and "ModLoader.dll" is used to read and execute mods.  

3. Create "MODS" folder into "Spaceflight Simulator_Data"  
  ![Imgur](https://i.imgur.com/gQtjemY.png)  
  "MODS" folder is used to store mod dll files.   


***

# Installation on MacOS
**Note:** The mod loader can run but there is an error reading the mod files so it is completely useless, but I am writing this guide in case anyone wants to fix this error on mac at least know how to run the mod loader. Also, this guide is similar to Linux, you can refer to the doorstop library to see how to install on Linux.  

Go to releases and download the modloader-macos version you need, then go to the Spaceflight Simulator folder like in the picture and do the following steps:  
![Imgur](https://i.imgur.com/lAiY08O.png?1)  


1. First, copy "run.sh", "doorstop_libs" and "ModLoaderMac.dll" to the "Spaceflight Simulator Game" folder next to "SpaceflightSimulator.app".
![Imgur](https://i.imgur.com/Y1Zlf7V.png)  
These files are used to inject modloader code into the Unity game. The code for these files can be found in this [repository ](https://github.com/NeighTools/UnityDoorstop.Unix)  

2. Now it is necessary to edit the execution command in Steam, to do this enter Steam and go to properties
![Imgur](https://i.imgur.com/FhSBn9N.png)  

![Imgur](https://i.imgur.com/VQhM8IX.png)  
Enter the following command in "Launch Options":  
`"users/myAccount/Application Support/Stream/steamapps/common/Spaceflight Simulator/run.sh" %command%`  

**Note**:The path may vary, so you have to put the path where you have steam and the game installed

3. Finally run the game to check that everything is working, and you should see something like this 
![Imgur](https://i.imgur.com/Cps6Gji.png)
