Only works in win32 build of nnmod.

By default it has `ma3smwemu.dll` bundled.
<br>
if KEmulator doesn't find MA-5 or MA-7 dll, it will use this.

To use MA-5 emulator, place `M5_EmuSmw5.dll` and `M5_EmuHw.dll` in the same directory as KEmulator.jar
<br>
Those can be taken from YAMAHA MidRadio player

To use MA-7 emulator, place `M7_EmuSmw5.dll` and `M7_EmuHw.dll` in the same directory as KEmulator.jar
<br>
Those can be taken from SoftBank MEXA Emulator

MA-7 is required for `com.jblend.media.smaf.AudioPhraseTrack` API support

See keitai wiki for more information