# SkyTools für Minecraft 26.3

Hier liegen die Loader und die signierten Versionen von SkyTools. Der Quellcode wird hier nicht veröffentlicht.

## Installation

1. Minecraft 26.3 mit Fabric Loader und Fabric API installieren.
2. Alle älteren SkyTools-Dateien aus dem `mods`-Ordner entfernen, **auch die bisherige `SkyTools-Loader.jar`**. Sie bekommt keine Updates mehr.
3. Genau einen Loader herunterladen und in `mods` legen:
   - [SkyTools Full](https://github.com/DasUltraa/sky-tools/raw/main/SkyTools-Full-Loader.jar): alle Funktionen, auch automatische.
   - [SkyTools Only Legit](https://github.com/DasUltraa/sky-tools/raw/main/SkyTools-Only-Legit-Loader.jar): ohne automatisches Klicken, Laufen und Zielen. Ob etwas nach den Regeln eines Servers erlaubt ist, wurde nicht geprüft.
4. Minecraft starten. Der Loader lädt die aktuelle Version herunter und prüft Signatur und Prüfsumme.

Einstellungen und Tasten der älteren Version übernimmt SkyTools Full beim ersten Start. Eine Kopie bleibt in `config/skytools-backups`.

Bei späteren Updates genügt ein Neustart von Minecraft. Unter **General → Version and Channel** lässt sich zwischen Stable und Beta wählen.

Wenn etwas nicht klappt, steht die Ursache in `loader.log` im Ordner `skytools-loader-full-stable` oder `skytools-loader-only-legit-stable` des Minecraft-Ordners.
