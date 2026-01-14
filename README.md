Build Windows 11 WIM with NetFx3 & WLAN Drivers
Zweck

Dieses PowerShell-Script erstellt aus einer bestehenden Windows-11-ISO eine angepasste install.wim (und optional boot.wim), mit folgenden Erweiterungen:

Integration von .NET Framework 3.5 (NetFx3) offline

Integration von WLAN-Treibern (INF-basiert)

Optional: WLAN bereits im Windows Setup / WinPE durch Injection in boot.wim

Das Ergebnis eignet sich u. a. für:

SCCM / ConfigMgr

MDT

manuelle Installationen ohne LAN

Autopilot-Vorbereitungen (in Kombination mit autounattend.xml)

Features im Überblick

ISO-Auswahl per Dialog

Anzeige & Auswahl des gewünschten ImageIndex

Export nur eines Images (saubere, kleine WIM)

Offline-Integration von NetFx3 aus sources\sxs

WLAN-Treiber-Injection via Add-WindowsDriver -Recurse

Optional: Treiber auch in `boot.wim (Index

gib als coe aus, sodass ichs übernehmen kann... kannst auch in fancy machen
# 🛠️ Build Windows 11 WIM with NetFx3 & WLAN Drivers

> PowerShell-Script zur Erstellung einer angepassten Windows-11-`install.wim`  
> inkl. **.NET Framework 3.5** und **WLAN-Treibern (INF-basiert)**  
> optional auch **WLAN im Windows Setup (boot.wim / WinPE)**

---

## ✨ Zweck

Dieses Script nimmt eine originale **Windows-11-ISO** und erzeugt daraus eine neue, angepasste WIM:

- 🔌 **NetFx3 (.NET Framework 3.5)** offline integriert  
- 📡 **WLAN-Treiber** direkt im Image  
- 🧩 optional: WLAN bereits im **Setup / WinPE** (boot.wim)  
- 🧼 nur **ein ImageIndex** → kleinere, saubere WIM  
- 🖱️ Auswahl per GUI (ISO & Treiberordner)

Geeignet für:
- ConfigMgr / SCCM
- MDT
- USB-/ISO-Installationen ohne LAN
- Autopilot-Vorbereitungen (in Kombination mit `autounattend.xml`)

---

## 🧱 Ergebnis (Output)

Das Script erstellt im Script-Verzeichnis einen Ordner:



Windows 11 with net<DD-MMM-YYYY>
├─ install.wim # immer
└─ boot.wim # optional (wenn gewählt)


Der Pfad zur `install.wim` wird automatisch ins Clipboard kopiert.

---

## ✅ Voraussetzungen

- Windows 10/11
- **PowerShell als Administrator**
- Ausreichend Speicherplatz (ca. 15–25 GB)
- Windows-11-ISO mit:
  - `install.wim` **oder** `install.esd`
  - `sources\sxs` (für NetFx3)
- **Entpackter Treiberordner** mit `.inf` Dateien  
  (kein reines `Setup.exe`)

Empfohlen:
- Temp-Pfad ausserhalb OneDrive (z. B. `C:\Temp\Images`)

---

## 📡 WLAN-Treiber – erforderliche Dateien

Der Treiberordner **muss INF-basiert sein**.  
Folgende Dateitypen sind relevant:

### Pflicht
- `*.inf` → **Steuerdatei (zwingend erforderlich)**

### Typischerweise zusätzlich vorhanden (automatisch genutzt)
- `*.sys` → eigentlicher Treiber
- `*.cat` → Signatur
- `*.dll`, `*.dat` → Hilfsdateien / Firmware

Beispiel (Intel Wi-Fi):


WiFi
├─ Netwtw6e.inf
├─ Netwtw14.inf
├─ Netwtw18.inf
├─ *.sys
├─ *.cat


➡️ **Wichtig:**  
Du musst **keine einzelne INF auswählen**.  
`Add-WindowsDriver -Recurse` matched automatisch die passende Hardware.

---

## 🧠 install.wim vs. boot.wim (Kurz erklärt)

| Datei | Zweck |
|-----|------|
| `install.wim` | Installiertes Windows / OOBE |
| `boot.wim` (Index 2) | Windows Setup / WinPE |

### Empfehlung
- **Ohne LAN / Autopilot / WLAN-only:**  
  → `install.wim` **und** `boot.wim` injizieren  
- **Immer LAN vorhanden:**  
  → `install.wim` reicht oft

⚠️ `boot.wim` ersetzt **nicht** `install.wim` – beides hat unterschiedliche Aufgaben.

---

## 🧾 Ablauf (Kurz)

1. Script als **Administrator** starten  
2. Windows-11-ISO auswählen  
3. WLAN-Treiberordner auswählen  
4. ImageIndex wählen (z. B. Pro / Education / Enterprise)  
5. Entscheiden, ob `boot.wim` injiziert werden soll  
6. Fertig – WIM liegt im Zielordner

---

## 🧩 Autounattend.xml – wichtiger Hinweis

Dieses Script **erstellt keine `autounattend.xml`**, ist aber **voll kompatibel** damit.

### Typische Einsatzzwecke mit autounattend.xml
- Microsoft-Konto-Zwang entfernen
- Lokale Benutzer erstellen
- Region / Sprache / Tastatur setzen
- OOBE automatisieren
- Autopilot vorbereiten

### Empfohlenes Tool
👉 **Schneegans Autounattend Generator**  
https://schneegans.de/windows/unattend-generator/

Vorgehen:
1. Autounattend.xml mit Schneegans-Tool erstellen
2. Datei z. B.:
   - auf USB-Stick legen **oder**
   - ins ISO integrieren (`sources\autounattend.xml`)
3. Installation starten → vollautomatisiert

> Kombination aus **angepasster WIM + autounattend.xml**  
> = saubere, reproduzierbare Windows-Installationen ohne Klickorgien

---

## 🐛 Typische Fehler & Fixes

### ❌ „You do not have permissions to mount and modify this image“
Ursache: `boot.wim` ist nach dem Kopieren **ReadOnly** (ISO-Attribut).

✔️ Fix (bereits im Script enthalten):
```powershell
attrib -r boot.wim

❌ DISM haengt / alte Mounts
dism /Cleanup-Wim

❌ Schreiben im Temp-Pfad blockiert

Kein OneDrive / geschuetzter Ordner verwenden

Empfohlen: C:\Temp\Images

🔐 Sicherheit & Signaturen

Das Script injiziert nur signierte Treiber

ForceUnsigned wird nicht verwendet

Geeignet fuer produktive Umgebungen

🚀 Erweiterungen (optional)

Moegliche Erweiterungen:

automatische ISO-Erstellung (oscdimg, Windows ADK)

Logging / Transcript

weitere Treiber (Storage / RST / VMD)

Cleanup-Switch fuer Temp-Dateien

🧑‍💻 Lizenz / Nutzung

Freie Nutzung in Projekten & Kundenumgebungen.
Keine Garantie – Einsatz auf eigene Verantwortung.
