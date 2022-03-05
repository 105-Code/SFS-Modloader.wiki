# Instalación en Windows
Ve a versiones y descargue la version de  modloader-windows que necesite. Una vez descomprimido, siga los siguientes pasos.

1. Primero, copie "doorstop_config.ini" y"winhttp.dll" dentro de la carpeta de "Spaceflight Simulator Game" a la par de "Spaceflight Simulator.exe".
![Imgur](https://i.imgur.com/tXfPMNY.png)  
Esos archivos son usados para inyectar el codigo del modloader dentro de ljuego. El codigo de estos archivos los puedes encontrar en el siguiente [repositorio](https://github.com/NeighTools/UnityDoorstop)  

2. Copie "0Harmony.dll" y "ModLoader.dll" desde la carpeta "Managed" a "Spaceflight Simulator_Data/Managed"  
  ![Imgur](https://i.imgur.com/26JJeb7.png)  
  "0Harmony.dll" es usado para la inyección de código dentro del juego en tiempo de ejecución, yd "ModLoader.dll"  es usado para leer y ejecutar los mods.  

3. Cree la carpeta "MODS" dentro de "Spaceflight Simulator_Data"  
  ![Imgur](https://i.imgur.com/gQtjemY.png)  
  La carpeta "MODS" es usada para almacenar los mods.   


***

# Instalacion en MacOS
**Nota:** El modloader puede ejecutarse en mac pero hay un error al momento de leer los archivos de los mods que lo vuelve inútil el modloader, pero escribo esta guía por si alguien quiere arreglar este error en mac, que por lo menos sepa como ejecutar el modloader. Además, esta guía es similar para linux, puedes revisar la guía de doorstop library para ver como se instala en linux.  

Ve a versiones y descarga la versión modloader-macos que necesites, luego ve al folder donde tiene instalado Spaceflight Simulator como en la imagen y siga los siguientes pasos:  
![Imgur](https://i.imgur.com/t4zwXLy.png) 


1. Primero, copie "run.sh", "doorstop_libs" y"ModLoaderMac.dll" en la carpeta "Spaceflight Simulator Game" a la par de "SpaceflightSimulator.app".
![Imgur](https://i.imgur.com/Y1Zlf7V.png)  
Estos archivos son usados para inyectar el código del modloader dentro del juego. El código de estos archivos los puedes encontrar en el siguiente [repositorio ](https://github.com/NeighTools/UnityDoorstop.Unix)  

2. Ahora es necesario editar el comando de ejecución en Steam, Para hacer esto entre en Steam y a propiedades  
![Imgur](https://i.imgur.com/4qI6NzI.png)   

![Imgur](https://i.imgur.com/axH20PN.png)  
Ingres el sigueinte commando en "Opciones de lanzamiento":  
`"users/myAccount/Application Support/Stream/steamapps/common/Spaceflight Simulator/run.sh" %command%`  

**Note**:La ruta puede variar, por lo que debe poner la ruta donde tiene instalado Steam y el juego

3. Finalmente ejecute el juego y verifique que todo este funcionando, y debería ver algo como esto:
![Imgur](https://i.imgur.com/Cps6Gji.png)
