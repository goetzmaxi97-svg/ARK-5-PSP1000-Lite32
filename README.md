# ARK-5-PSP1000-Lite32

Ein speziell angepasster und selbst kompilierter Build der **ARK-5 Custom Firmware**, der exklusiv auf die Hardware-Revision der originalen **PSP-1000 (Fat / 32 MB RAM)** zugeschnitten ist.

Während Standard-Builds von ARK-5 Code-Overhead für sämtliche PSP-Generationen sowie Funktionen für 64-MB-Konsolen (PSP-2000/3000/Go/Street) mitschleppen, entfernt diese Version alle unnötigen Module, optimiert die Compiler-Flags auf minimale Größe sowie maximale Ausführungsgeschwindigkeit und setzt Kernel-Parameter so, dass jedes verfügbare Kilobyte RAM aus der klassischen 32-MB-Hardware herausgeholt wird.

---

## Wichtige Optimierungen & Technische Änderungen

### 1. Speicher-Footprint & 32-MB-RAM-Management
* **Entfernter Multi-Modell-Overhead:** Alle Kernel-Patches, Laufzeitprüfungen und Speicher-Hooks für 64-MB-Modelle (02g, 03g, 04g, 07g, 09g, 11g) wurden entfernt. Es sind ausschließlich die Hardware-Definitionen für `01g` (PSP-1000) enthalten.
* **Verschlankte Kernel-Module (`flash0.ark`):** Die Kernmodule `SystemControl`, `Inferno` und `PopCorn` wurden mit der aktuellen `pspdev` GCC-Toolchain unter Verwendung aggressiver Größenoptimierung (`-Os`) sowie Dead Code Elimination (`-ffunction-sections`, `-fdata-sections`, `--gc-sections`) kompiliert.
* **Maximaler User-Space-RAM:** Durch den reduzierten Kernel-Heap steht speicherhungrigen Homebrews, Emulatoren und modernen Netzwerk-Plugins (wie WPA2) deutlich mehr freier Arbeitsspeicher zur Verfügung, bevor es zu Out-Of-Memory-Abstürzen (OOM) kommt.
* **Optimierte POPS-Ausführung (PS1):** Angepasste Speicherzuweisungen im PS1-Modul (`PopCorn`) verhindern Audio-Ruckler und Abstürze bei Multi-Disc-Spielen oder PS1-EBOOTs mit hoher Bitrate.

### 2. Hardware-spezifisches CPU- & Bus-Tuning
* **Sichere Overclocking-Profile für die PSP-1000:** Die Spannungs- und Frequenztabellen für das True Overclocking sind standardmäßig auf frühe Mainboards (TA-079 bis TA-086, `Table 1`) abgestimmt, um vorzeitige Systemabstürze über 333 MHz zu vermeiden.
* **333/166 MHz Standard-Takt in Spielen:** Der CPU- und Bus-Takt ist für PSP-ISOs und PS1-Spiele ab Werk auf 333/166 MHz voreingestellt, was für flüssigere Bildraten ohne manuelle Nachjustierung im VSH-Menü sorgt.
* **Memory-Stick-Cache-Beschleunigung:** Optimiertes Read-Ahead-Caching (`Inferno` & MS Speedup) ist standardmäßig aktiv, um die langsamere I/O-Geschwindigkeit älterer PSP-1000-Hardware und großer MicroSD-Adapter auszugleichen.

### 3. Allgemeine & Usability-Verbesserungen
* **Ressourcenschonende VSHGU-Overlays (`vshmenu.prx`):** Die Puffergrößen für die hardwarebeschleunigten XMB-Overlays wurden reduziert, damit Menüs flüssig rendern, ohne Hintergrundprozesse auszubremsen.
* **Vorkonfigurierte `settings.txt`:** Das Savedata-Paket bringt bereits eine auf 32 MB RAM abgestimmte `settings.txt` sowie den Legacy-Homebrew-Loader (`leda.prx`) mit.
* **cIPL-kompatibel:** Vollständig kompatibel mit der permanenten Custom-IPL-Installation auf allen PSP-1000-Mainboards für einen direkten Cold-Boot in die CFW.

---

## Enthaltene Dateien & Ordnerstruktur

```text
ms0:/
├── PSP/
│   ├── GAME/
│   │   ├── FasterARK/     # Live-Installer & Kernel-Loader
│   │   ├── CustomIPL/     # Permanenter cIPL-Flasher für PSP-1000
│   │   └── OC Tester/     # Overclock Stress Tester zur Takt-Validierung
│   └── SAVEDATA/
│       └── ARK_01234/     # Kern-Paket (flash0.ark, vshmenu.prx, leda.prx, settings.txt, etc.)
```

*(Hinweis: Der Ordner `ARK_01234` in `SAVEDATA` darf nach der Installation **nicht** gelöscht werden, da `vshmenu.prx`, `leda.prx` und `settings.txt` im Betrieb direkt von dort geladen werden.)*

---

## Installation

1. Stelle sicher, dass auf deiner PSP-1000 die offizielle Firmware **6.60** oder **6.61** installiert ist.
2. Kopiere die Ordner aus `PSP/GAME/` (`FasterARK`, `CustomIPL`, `OC Tester`) nach `ms0:/PSP/GAME/`.
3. Kopiere den Savedata-Ordner (`ARK_01234`) nach `ms0:/PSP/SAVEDATA/`.
4. Öffne auf der PSP das Menü `Spiel -> Memory Stick` und starte **FasterARK**.
5. Warte, bis die Installation von ARK-5 fehlerfrei abgeschlossen ist.
6. Starte anschließend **CustomIPL**, um die Firmware dauerhaft in den Boot-Sektor (cIPL) deiner PSP-1000 zu schreiben (optional, aber für sofortigen Kaltstart empfohlen).
7. *(Optional)* Nutze den **OC Tester**, um den maximal stabilen CPU-Takt deines PSP-1000-Mainboards sicher zu ermitteln.
8. Nach erfolgreicher Einrichtung können `FasterARK`, `CustomIPL` und `OC Tester` bei Bedarf aus `ms0:/PSP/GAME/` entfernt werden.

---

## Credits & Basis
* Basiert auf dem offiziellen **ARK-5 Projekt** und dem **PSPSDK**.
* Entwickelt für den Erhalt und maximale Performance auf originaler PSP-1000-Hardware von 2004/2005.
