Please make sure you check the official RuneLite [Troubleshooting](https://github.com/runelite/runelite/wiki/Troubleshooting-problems-with-the-client) page if this page does not resolve your problems.

# Table of contents
* [Client not launching](#client-not-launching)
* [Gray chunks not working](#gray-chunks-not-working)

## Client not launching

### Step 1: Install JDK
* Make sure you have the latest version of the Java Development Kit from [here](https://github.com/frekele/oracle-java/releases/latest).  
* Download the executable version for your operating system (most likely one named something similar to windows-x64.exe).  

![JDK Home](https://i.imgur.com/kz6TIoy.png)  

* Restart your PC and try to open ChunkLite, if this doesn't work continue to [step 2](#step-2-uninstall-other-versions-of-java).


### Step 2: Uninstall other versions of Java
* Search for "uninstall" on your PC and open "Add or remove programs".  

![Start Menu](https://i.imgur.com/wKTLMjU.png)  

* In the "Apps & features" window search for "java" and uninstall all versions you can find.  

![Apps & features](https://i.imgur.com/9HYjaSN.png)  

* Then reinstall the version of Java in [step 1](#step-1-install-jdk), if this doesn't work continue to [step 3](#step-3-use-a-batch-file).  


### Step 3: Use a batch file
* Download the [start.bat](https://cdn.discordapp.com/attachments/549295005949362196/583065494081372200/start.bat) (right-click -> Save as...) file and place it in the same folder as ChunkLite.jar.  

![start.bat](https://i.imgur.com/qzqkwDc.png)

* Or copy the text below, save as a .bat file and place it in the same folder as ChunkLite.jar.

```
start javaw -ea -jar ChunkLite.jar
```

* Run start.bat to start ChunkLite. If this doesn't work, refer to the [RuneLite Wiki](https://github.com/runelite/runelite/wiki/Troubleshooting-problems-with-the-client#client-not-launching).


## Gray chunks not working
* Make sure the GPU plugin is turned on, if it doesn't turn on or crashes your game please check the [RuneLite Wiki](#https://github.com/runelite/runelite/wiki/GPU-FAQ) for GPU related issues.  

![GPU Plugin](https://i.imgur.com/mq6IRqT.png)

* Make sure the Region Locker plugin is turned on and the "Render locked regions" option is checked.

![Region locker plugin](https://i.imgur.com/z0Uwkqj.png)  

![Render locked regions](https://i.imgur.com/2EppGgX.png)  

* If this doesn't resolve your issue it might be the "restart bug", a known issue with the plugin. In some cases locked regions are not rendered gray because of some interaction with the GPU. The only way to fix this is to restart the client. You might need to restart a few times before it starts working, moving your character around a bit and restarting your PC might help the success rate.

