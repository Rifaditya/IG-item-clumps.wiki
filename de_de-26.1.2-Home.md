# Minecraft 26.1.2 Dokumentations-Hub

Willkommen bei der Dokumentation für **Item Clumps** auf **Minecraft 26.1.2** (`1.0.4+26.1.2`), entwickelt von **Dasik (Rifaditya)**.

> 📌 **Repository-Quellcode-Hinweis**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Stand des Quellcodes im Repository** wider, welcher kürzliche unveröffentlichte Commits oder Entwicklungsfunktionen vor den offiziellen Releases auf CurseForge und Modrinth enthalten kann.

---

## 📊 Versions-Infobox

| Eigenschaft | Wert |
| :--- | :--- |
| **Ziel-Spielversion** | Minecraft `26.1.2` (`>=26.1.2`) |
| **Mod-Version** | `1.0.4+26.1.2` |
| **Mod-ID** | `item_clumps` |
| **Release-Reihe** | Instant Gratification (IG) |
| **Umgebung** | Nur serverseitig (`environment: *`) |
| **Java-Anforderung** | Java 25+ (`release = 25`) |
| **Erforderliche Abhängigkeiten** | `fabricloader >=0.19.1`, `fabric-api >=0.145.4+26.1.2`, `dasik-library >=1.6.9+build.22` |
| **Optionale GUI-Provider** | `cloth-config *` (Cloth Config v2), `modmenu *` |
| **Konfigurationspfad** | `config/item-clumps.json` |

---

## ⚡ Schnelle Feature-Navigation (MC 26.1.2)

Erkunden Sie alle technischen und spielmechanischen Systeme im Release 26.1.2:

### 🎮 Gameplay & Mechaniken
* [[26.1.2 Mega-Stapel-Zusammenführung|de_de-26.1.2-Clumping-Mechanics-and-Mega-Stacks]] — Boden-Item-Aggregation, Bounding-Box-Erweiterung und Verschmelzungsmathematik.
* [[26.1.2 Intelligentes Aufnahmesystem|de_de-26.1.2-Smart-Pickup-and-Inventory-Distribution]] — Paketierte Inventaraufnahme, Kapazitätssimulation und saubere Vanilla-Stapel.
* [[26.1.2 Trichter-Integration|de_de-26.1.2-Hopper-and-Automation-Integration]] — 1-Item-Tröpfchen-Extraktion ($2.5\text{ Items/s}$) zur Erhaltung der Vanilla-Automationszeiten.
* [[26.1.2 Despawn-Timer & Altersvererbung|de_de-26.1.2-Despawn-Timer-and-Age-Inheritance]] — Vererbung des jüngsten Alters ($\min(\text{age}_A, \text{age}_B)$) zum Schutz ertragreicher Farmen.
* [[26.1.2 Holografische Schilder|de_de-26.1.2-Holographic-Labels]] — Vanilla-Namensschild-Rendering und Mengenkennzeichnung.

### ⚙️ Administration & Konfiguration
* [[26.1.2 GameRules-Referenztabelle|de_de-26.1.2-GameRules]] — Vollständige Referenztabelle aller 4 GameRules mit Namespace, Standardwerten, Grenzen und Titeln.
* [[26.1.2 Befehle & Administration|de_de-26.1.2-Commands-and-Administration]] — Verwaltung über Standard-`/gamerule`-Befehle und Spielregeln-GUI (Absence-Richtlinie verifiziert).
* [[26.1.2 Fortschritte & Statistiken|de_de-26.1.2-Advancements]] — Natives Statistik-Tracking über `Stats.ITEM_PICKED_UP` (Absence-Richtlinie verifiziert).
* [[26.1.2 Konfiguration & GUI|de_de-26.1.2-Configuration]] — JSON-Schema, Cloth Config v2 GUI-Integration und Standardwerte für neue Welten.

### 💻 Entwicklung & Technik
* [[26.1.2 Architektur & Mixins|de_de-26.1.2-Architecture-and-Mixins]] — Pakethierarchie, Mixin-Ziele (`ItemEntityMixin`, `HopperBlockEntityMixin`) und Injektionspunkte.
* [[26.1.2 Setup & Loom-Build|de_de-26.1.2-Developer-Setup-and-Building]] — JDK 25-Setup, Loom-Gradle-Build-Befehle (`./gradlew build --no-daemon`) und lokales Maven-Publishing.
* [[26.1.2 API & Addon-Integration|de_de-26.1.2-API-and-Addon-Integration]] — Erweiterungsmuster und Integration mit der DasikLibrary-API.
* [[26.1.2 FAQ & Diagnose|de_de-26.1.2-Troubleshooting-and-FAQ]] — Diagnoseschritte, Despawn-FAQs und Leistungs-Benchmarks.

---

## 🧭 Zurück zum zentralen Hub
* [[🏠 Zurück zum zentralen Portal|de_de-Home]]
* [[📋 Multi-Ären-Versionsmatrix anzeigen|de_de-Version-Compatibility]]
