Please make sure you check the official RuneLite [Troubleshooting](https://github.com/runelite/runelite/wiki/Troubleshooting-problems-with-the-client) page if this page does not resolve your problems.

# Table of contents
* [Client not launching](#client-not-launching)

## Client not launching

### Step 1: Install JDK
* Make sure you have the latest version of the Java Development Kit from [here](https://www.oracle.com/technetwork/java/javase/downloads/index.html).  

![JDK Home](https://i.imgur.com/X7pnDox.png)  

* Download the executable version for your operating system (most likely one named something similar to windows-x64.exe).  

![JDK Download](https://i.imgur.com/TtGtofC.png)  

* Restart your PC and try to open ChunkLite, if this doesn't work continue to [step 2](#step-2-uninstall-other-versions-of-java).


### Step 2: Uninstall other versions of Java
* Search for "uninstall" on your PC and open "Add or remove programs".  

![Start Menu](https://i.imgur.com/wKTLMjU.png)  

* In the "Apps & features" window search for "java" and uninstall all versions you can find.  

![Apps & features](https://i.imgur.com/9HYjaSN.png)  

* Then reinstall the version of Java in [step 1](#step-1-install-jdk), if this doesn't work continue to [step 3](#step-3-use-a-batch-file).  


### Step 3: Use a batch file
* Download the [start.bat](files/start.bat) (right-click -> Save as...) file and place it in the same folder as ChunkLite.jar.  

![start.bat](https://i.imgur.com/qzqkwDc.png)

* Or copy the text below, save as a .bat file and place it in the same folder as ChunkLite.jar.

```
start javaw -ea -jar ChunkLite.jar
```

* Run start.bat to start ChunkLite. If this doesn't work, refer to the [RuneLite Wiki](https://github.com/runelite/runelite/wiki/Troubleshooting-problems-with-the-client#client-not-launching).

