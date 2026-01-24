Setting up Eclipse IDE for J2ME on Linux (x86_64) guide

PREPARATIONS:
<br>
Download Eclipse IDE for java package (not newer than 2024-06!):
<br>
https://www.eclipse.org/downloads/packages/ or https://nnproject.cc/dl/d/eclipse-java-2023-12-R-linux-gtk-x86_64.tar.gz

Download MTJ plugin:
<br>
https://nnproject.cc/dl/d/mtj.zip

Download JDK 8:
<br>
https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html or https://nnproject.cc/dl/d/jre-8u202-linux-x64.tar.gz

Download ProGuard:
<br>
https://sourceforge.net/projects/proguard/files/proguard/6.2/ or http://nnproject.cc/dl/d/proguard.zip

Download KEmulator nnx64 (multi-platform):
<br>
https://nnproject.cc/kem/

Install 32-bit libraries for running preverifier:
<br>
`sudo apt install libxt-dev:i386`

Extract JDK, Eclipse, ProGuard and KEmulator.
<br>
Make `kemulator.sh` and `uei/emulator` in kemnnx64 executable with `chmod +x`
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
Add...>Standard VM, fill in "JRE home" field with path to where you extracted JDK 8, click Finish.
<br>
Make it default.

Go to Java ME category, locate path to extracted proguard in field "Proguard Root Directory".
<br>
Open Device Management, click Manual Install..
<br>
Locate extracted kemnnx64, click Refresh.
<br>
When KEmulator nnx64 option appears, click Finish.
<br>
* if kemulator doesn't appear there, edit emulator file in kemnnx64/uei as text by adding correct path to java
<br>
Make new configuration as default.

Go to Java ME>Packaging>Obfuscation, check "Use specified arguments".
<br>
Enter following: `-dontusemixedcaseclassnames -dontnote -defaultpackage '' -dontoptimize`

DEVELOPEMENT:
<br>
Change perspective: Window>Perspective>Open Perspective>Other...>Java ME
<br>
Right click in Package Explorer, New>Java ME Project, name your project, click Finish.
<br>
Right click at src folder, New>Java ME MIDlet, name your main MIDlet class, click Finish.
<br>
Code.

BUILDING:
<br>
Open Application Descriptor, click Create Package, check Use deployment category, and Obfuscate the code if needed.

ALWAYS CHECK COMPILED RESULT:
<br>
Open output jar package as archive (it will appear in project/deployed/KEmulator), make sure everything is on place.
<br>
* if resources are missing, go to Application Descriptor, Build tab, check every item.
<br>
* if there is no classes, most likely that preverifier failed to complete. Error Logs or .log file might help.

LAUNCHING IN EMULATOR:
<br>
In Application Descriptor, click Launch as emulated Java ME or JAD.
<br>
* if JAD does not work, then project was probably renamed. Edit .mtj file in project folder, by setting current name in second line.