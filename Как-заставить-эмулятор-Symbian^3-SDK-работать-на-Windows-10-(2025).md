Как заставить эмулятор Symbian^3 SDK работать на Windows 10

Открыть `epoc32/release/winscw/udeb/ekern.exe` в хекс редакторе и заменить `E8 A4 0D 00 00` на `90 90 90 90 90` (NOPы)
Открыть `epoc32/data/epoc.ini`, убрать там `JustInTime` и поставить `PlatSecProcessIsolation ON`

Этот патч убирает загрузку символа `KiUserExceptionDispatcher` из ntdll.dll, именной экспорт которого был удален из Windows 10.
Естественно это ломает эксепшны, так что аттач дебагера из карбида работать не будет.

дополнение:
<br>
байты для беллы сдк: `E8 4E 1A 00 00`