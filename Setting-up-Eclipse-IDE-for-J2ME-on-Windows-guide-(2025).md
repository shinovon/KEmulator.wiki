Setting up Eclipse IDE for J2ME on Windows guide

PREPARATIONS:
<br>
Download Eclipse IDE for java package (not newer than 2024-06!):
<br>
https://www.eclipse.org/downloads/packages/ or http://nnproject.cc/dl/d/eclipse-java-2024-03-R-win32-x86_64.zip

Download MTJ plugin:
<br>
https://nnproject.cc/dl/d/mtj.zip

Download JDK 8:
<br>
https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html or https://nnproject.cc/dl/d/jdk-8u401-windows-x64.exe

Download ProGuard:
<br>
https://sourceforge.net/projects/proguard/files/proguard/6.2/ or http://nnproject.cc/dl/d/proguard.zip

Download KEmulator nnmod:
<br>
https://nnproject.cc/kem/

Extract Eclipse, ProGuard and KEmulator.
<br>
Launch Eclipse IDE.

IDE SETUP:
<br>
Install MTJ plugin:
<br>
Open Help>Install New Software...>Add...>Archive...; locate mtj.zip, click Add.
<br>
Agree with every prompt, wait until it asks to restart.

Open Window>Preferences.
<br>
Go to Java>Installed JREs, add JDK 8:
<br>
Add...>Standard VM, fill in "JRE home" field with path to where you installed JDK 8, click Finish.
<br>
Make it default.

Go to Java ME category, locate path to extracted proguard in field "Proguard Root Directory".
<br>
Open Device Management, click Manual Install..
<br>
Locate extracted kemnnmod, click Refresh.
<br>
When KEmulator nnmod option appears, click Finish.
<br>
Make new configuration as default.

Go to Java ME>Packaging>Obfuscation, check "Use specified arguments".
<br>
Enter following: `-dontusemixedcaseclassnames -dontnote -defaultpackage '' -dontoptimize -microedition`

DEVELOPEMENT:
<br>
Change perspective: Window>Perspective>Open Perspective>Other...>Java ME
<br>
Right click in Package Explorer, New>Java ME Project, name your project, click Finish.
<br>
Right click in src folder, New>Java ME MIDlet, name your main MIDlet class, click Finish.
<br>
Code.

BUILDING:
<br>
Open Application Descriptor, click Create Package, check Use deployment category, and Obfuscate the code if needed.

ALWAYS CHECK COMPILED RESULT:
<br>
Open output jar package as archive (it will appear in `<project>/deployed/KEmulator`), make sure everything is on place.
<br>
* if resources are missing, go to Application Descriptor, Build tab, check every item.
<br>
* if there is no classes, most likely that preverifier failed to complete. Error Logs or .log file might help.

LAUNCHING IN EMULATOR:
<br>
In Application Descriptor, click Launch as emulated Java ME or JAD.
<br>
* if JAD does not work, then project was probably renamed. Edit .mtj file in project folder, by setting current name in second line.

ADDING MORE EMULATORS:
<br>
Repeat Device Management step in IDE SETUP, then in Application Descriptor add new configuration under Runtime.