# Minecraft 26.2 Dokumentations-Hub

Willkommen bei der Dokumentation für **Item Clumps** auf **Minecraft 26.2** (`1.0.23+26.2`), entwickelt von **Dasik (Rifaditya)**.

> 📌 **Repository-Quellcode-Hinweis**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Stand des Quellcodes im Repository** wider, welcher kürzliche unveröffentlichte Commits oder Entwicklungsfunktionen vor den offiziellen Releases auf CurseForge und Modrinth enthalten kann.

---

## 📊 Versions-Infobox

| Eigenschaft | Wert |
| :--- | :--- |
| **Ziel-Spielversion** | Minecraft `26.2` (`>=26.2-`) |
| **Mod-Version** | `1.0.23+26.2` |
| **Mod-ID** | `item_clumps` |
| **Release-Reihe** | Instant Gratification (IG) |
| **Umgebung** | Nur serverseitig (`environment: *`) |
| **Java-Anforderung** | Java 25+ (`release = 25`) |
| **Erforderliche Abhängigkeiten** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **Optionale GUI-Provider** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **Konfigurationspfad** | `config/item-clumps.json` |

---

## ⚡ Schnelle Feature-Navigation (MC 26.2)

Erkunden Sie alle technischen und spielmechanischen Systeme im Release 26.2:

### 🎮 Gameplay & Mechaniken
* [[26.2 Mega-Stapel-Zusammenführung|de_de-26.2-Clumping-Mechanics-and-Mega-Stacks]] — Aggressive Item-Aggregation, Bounding-Box-Erweiterung, 64-Bit-Überlaufschutz und speicherfreie Mathematik.
* [[26.2 Intelligentes Aufnahmesystem|de_de-26.2-Smart-Pickup-and-Inventory-Distribution]] — Single-Batch-Inventaraufnahme, Kapazitätssimulation und saubere Vanilla-Stapelerstellung.
* [[26.2 Trichter-Integration|de_de-26.2-Hopper-and-Automation-Integration]] — 1-Item-Tröpfchen-Extraktion ($2.5\text{ Items/s}$) unter Einhaltung der Vanilla-Zeiten.
* [[26.2 Despawn-Timer & Altersvererbung|de_de-26.2-Despawn-Timer-and-Age-Inheritance]] — Vererbung des jüngsten Alters ($\min(\text{age}_A, \text{age}_B)$) zum Schutz ertragreicher Farmen.
* [[26.2 Holografische Schilder & Schwellenwerte|de_de-26.2-Holographic-Labels-and-Thresholds]] — Vanilla-Namensschild-Rendering, Mengenformatierung und Schwellenwert-Filter `label_min_count`.
* [[26.2 Mod-Kompatibilität|de_de-26.2-Compatibility-and-Integrations]] — Flugschutz für Magnet-Mods, dynamischer Sync mit Stack Size Adjuster und Mob-Farm-Unterstützung.

### ⚙️ Administration & Konfiguration
* [[26.2 GameRules-Referenztabelle|de_de-26.2-GameRules]] — Vollständige Tabelle aller 5 GameRules mit Namespace, Standardwerten, Grenzen und Titeln.
* [[26.2 Befehle & Administration|de_de-26.2-Commands-and-Administration]] — Verwaltung über Standard-`/gamerule`-Befehle und Spielregeln-GUI (Absence-Richtlinie verifiziert).
* [[26.2 Fortschritte & Statistiken|de_de-26.2-Advancements]] — Natives Statistik-Tracking über `Stats.ITEM_PICKED_UP` (Absence-Richtlinie verifiziert).
* [[26.2 Konfiguration & GUI|de_de-26.2-Configuration]] — JSON-Schema, YACL v3 GUI-Integration und Standardwerte für neue Welten.

### 💻 Entwicklung & Technik
* [[26.2 ModVersionGuard & Sicherheit|de_de-26.2-ModVersionGuard-and-Safety]] — Knot-Klassenlader-Auflösung und Bytecode-Sicherheitsprüfungen zur Laufzeit.
* [[26.2 Architektur & Mixins|de_de-26.2-Architecture-and-Mixins]] — Pakethierarchie, Mixin-Ziele (`ItemEntityMixin`, `HopperBlockEntityMixin`) und Injektionspunkte.
* [[26.2 Setup & Loom-Build|de_de-26.2-Developer-Setup-and-Building]] — JDK 25-Setup, Loom-Gradle-Build-Befehle (`./gradlew build --no-daemon`) und lokales Maven-Publishing.
* [[26.2 API & Addon-Integration|de_de-26.2-API-and-Addon-Integration]] — Erweiterungsmuster und Integration mit der DasikLibrary-API.
* [[26.2 FAQ & Diagnose|de_de-26.2-Troubleshooting-and-FAQ]] — Diagnoseschritte, Despawn-FAQs und Leistungs-Benchmarks.

---

## 🧭 Zurück zum zentralen Hub
* [[🏠 Zurück zum zentralen Portal|de_de-Home]]
* [[📋 Multi-Ären-Versionsmatrix anzeigen|de_de-Version-Compatibility]]
