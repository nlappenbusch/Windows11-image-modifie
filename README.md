# Windows 11 WIM Builder (NetFx3 + WLAN)

Dieses PowerShell-Script erstellt aus einer Windows-11-ISO eine angepasste
`install.wim` (und optional `boot.wim`) mit:

- integriertem .NET Framework 3.5 (NetFx3)
- integrierten WLAN-Treibern (INF-basiert)
- optional: WLAN bereits im Windows Setup / WinPE

Geeignet fuer SCCM / ConfigMgr, MDT, USB-Installationen und Autopilot-Vorbereitung.

---

## Voraussetzungen

- Windows 10/11
- PowerShell als Administrator
- Genug freier Speicher (ca. 15–25 GB)
- Windows-11-ISO mit:
  - install.wim oder install.esd
  - sources\sxs (fuer NetFx3)
- Entpackter WLAN-Treiberordner mit .inf Dateien

Empfohlen:
- Temp-Pfad ausserhalb OneDrive (Script nutzt C:\Temp\Images)

---

## Ergebnis / Output

Das Script erzeugt im Script-Verzeichnis einen Ordner:

Windows 11 with net<DD-MMM-YYYY>
- install.wim
- boot.wim (optional)

Der Pfad zur install.wim wird automatisch ins Clipboard kopiert.

---

## WLAN-Treiber – erforderliche Dateien

Der Treiberordner muss INF-basiert sein.

Pflicht:
- *.inf

Typisch zusaetzlich:
- *.sys
- *.cat
- *.dll / *.dat

Beispiel:
WiFi\
- Netwtw6e.inf
- Netwtw14.inf
- Netwtw18.inf

Das Script nutzt Add-WindowsDriver -Recurse. Eine manuelle Auswahl einzelner INFs ist nicht notwendig.

---

## install.wim vs. boot.wim

install.wim:
- Installiertes Windows
- OOBE / Autopilot relevant

boot.wim (Index 2):
- Windows Setup / WinPE

Empfehlung:
- WLAN-only / Autopilot / kein LAN: install.wim + boot.wim
- Immer LAN vorhanden: install.wim reicht meist

---

## autounattend.xml

Dieses Script erstellt keine autounattend.xml, ist aber voll kompatibel damit.

Typische Einsatzzwecke:
- Microsoft-Konto-Zwang entfernen
- Lokale Benutzer erstellen
- Sprache / Region / Tastatur setzen
- OOBE automatisieren

Empfohlenes Tool:
https://schneegans.de/windows/unattend-generator/

Die autounattend.xml kann z. B.:
- auf einen USB-Stick gelegt werden oder
- ins ISO integriert werden (sources\autounattend.xml)

---

## Typische Fehler

boot.wim laesst sich nicht mounten:
- Ursache: ReadOnly-Attribut von ISO
- Fix: attrib -r boot.wim (im Script bereits enthalten)

DISM haengt:
- dism /Cleanup-Wim

---

## Hinweise

- Es werden nur signierte Treiber integriert
- Keine ForceUnsigned-Option
- Geeignet fuer produktive Umgebungen
