Гайд по настройке Eclipse IDE для J2ME разработки на Windows

ПОДГОТОВКА:
<br>
Пакет Eclipse IDE for java (не новее чем 2024-06!):
<br>
https://www.eclipse.org/downloads/packages/ или http://nnproject.cc/dl/d/eclipse-java-2024-03-R-win32-x86_64.zip

MTJ плагин:
<br>
https://nnproject.cc/dl/d/mtj.zip

JDK 8:
<br>
https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html или https://nnproject.cc/dl/d/jdk-8u401-windows-x64.exe

ProGuard:
<br>
https://sourceforge.net/projects/proguard/files/proguard/6.2/ или http://nnproject.cc/dl/d/proguard.zip

KEmulator nnmod:
<br>
https://nnproject.cc/kem/

Распакуйте Eclipse, ProGuard и KEmulator.
<br>
Запустите Eclipse IDE.

УСТАНОВКА IDE:
<br>
Установите плагин MTJ:
<br>
Откройте Help>Install New Software...>Add...>Archive...; Найдите скачанный mtj.zip, нажмите Add.
<br>
Соглашайтесь с каждым диалогом, ждите пока не попросит перезапустить IDE.

Откройте Window>Preferences.
<br>
В Java>Installed JREs, добавьте JDK 8:
<br>
Add...>Standard VM, в поле "JRE home" заполните путь куда вы установили JDK 8, нажмите Finish. 
<br>
Задайте его по умолчанию.

Перейдите в категорию Java ME, укажите путь куда был распакован ProGuard в поле "Proguard Root Directory".
<br>
Откройте Device Management, нажмите Manual Install..
<br>
Укажите путь куда был распакован kemnnmod, нажмите Refresh.
<br>
Задайте новую конфигурацию по умолчанию.

В Java ME>Packaging>Obfuscation, поставьте галку на "Use specified arguments".
Введите следующее: `-dontusemixedcaseclassnames -dontnote -defaultpackage '' -dontoptimize -microedition`

РАЗРАБОТКА:
<br>
Поменяйте перспективу IDE: Window>Perspective>Open Perspective>Other...>Java ME
<br>
ПКМ по содержимому Package Explorer, New>Java ME Project, назовите свой проект, Finish.
<br>
ПКМ по папке src в проекте, New>Java ME MIDlet, назовите свой главный MIDlet класс, Finish.
<br>
Программируйте.

СБОРКА:
<br>
Откройте Application Descriptor в проекте, нажмите Create Package, поставьте галку на Use deployment category и Obfuscate the code

ВСЕГДА ПРОВЕРЯЙТЕ РЕЗУЛЬТАТ СБОРКИ:
<br>
Откройте выходной jar файл как архив (он появится в проект/deployed/KEmulator),
<br>
Убедитесь что все на месте.
<br>
* Если ресурсы отсутствуют, откройте Application Descriptor, вкладка Build, прокликайте каждый элемент.
<br>
* Если нет классов, скорее всего preverifier. Логи в Error Logs или .log файле могут помочь.

ЗАПУСК В ЭМУЛЯТОРЕ:
<br>
В Application Descriptor, нажмите Launch as emulated Java ME или JAD
<br>
* если опция с JAD файлом не работает, значит проект был переименован. ПКМ по проекту, Properties>Java ME, обновите все названия файлов.

ДОБАВЛЕНИЕ ДРУГИХ ЭМУЛЯТОРОВ:
<br>
Повторите шаг с Device Management, затем в Application Descriptor добавьте новую конфигурацию под надписью Runtime.