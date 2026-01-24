Download latest ExportRMS.jar release from https://github.com/shinovon/ExportRMS/releases

* Backup original application JAR from which you want to export saves
* Edit MANIFEST.MF inside ExportRMS.jar to match `MIDlet-Name` and `MIDlet-Vendor`
* Install and run it
* Make sure it replaced original application
* Choose path to save
* Export
* Copy resulted files to `rms` in KEmulator dir, preserving structure

You may also transfer saves back to device or to an another device using "Import" option

JSR-75 support is required.