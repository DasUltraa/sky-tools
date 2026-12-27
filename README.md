# Sky Tools für Minecraft 26.3

Hier liegen der Loader und die signierten Versionen von Sky Tools. Der Quellcode wird hier nicht veröffentlicht.

## Installation

1. Minecraft 26.3 mit Fabric Loader und Fabric API installieren.
2. Eine ältere `sky-tools-*.jar` aus dem `mods`-Ordner entfernen.
3. [SkyTools-Loader.jar herunterladen](https://github.com/DasUltraa/sky-tools/raw/main/SkyTools-Loader.jar) und in `mods` legen.
4. Minecraft starten. Der Loader lädt die aktuelle Sky-Tools-Version herunter und prüft Signatur und Prüfsumme.

Bei späteren Updates genügt ein Neustart von Minecraft. Ist zusätzlich eine normale Sky-Tools-Jar im `mods`-Ordner, verwendet Minecraft diese und der Loader lädt kein Update.

Wenn ein Download fehlschlägt, steht die Ursache in `minecraft/skytools-loader/loader.log`. Eine bereits geladene Version kann der Loader weiterverwenden.
