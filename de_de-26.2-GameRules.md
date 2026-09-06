# GameRules-Referenz mit Namespace (MC 26.2)

Dieses Dokument bietet eine vollständige Referenz für alle von **Item Clumps** registrierten GameRules auf **Minecraft 26.2**.

---

## 📊 GameRules-Kategorie-Infobox

| Eigenschaft | Wert |
| :--- | :--- |
| **Kategorie-Identifikator** | `item_clumps:item_clumps` |
| **Lokalisierter Titel** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Registrierungsmethode** | `DynamicGameRuleManager.registerCategory(...)` (DasikLibrary-API) |
| **Laufzeit-Persistenz** | Gespeichert pro Welt in `level.dat` (`GameRules` CompoundTag) |
| **Netzwerk-Autorität** | Serverseitige Autorität (dynamisch im Server-Tick geprüft) |

---

## 📋 Vollständige GameRules-Referenztabelle

| GameRule-Identifikator | Typ | Standard | Gültiger Bereich | Beschreibung & Gameplay-Effekt |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Boolean | `true` | `true` / `false` | Hauptschalter. Bei `true` verschmelzen Boden-Items über normale Limits hinaus. Bei `false` gilt Vanilla-Verschmelzung bis 64. |
| `item_clumps:max_clump_size` | Integer | `9999` | `64` bis `2147483647` | Maximale Gesamtitemzahl in einer einzelnen Entität. *(Hinweis: Deaktiviert, falls `stack-size-adjuster` installiert ist)*. |
| `item_clumps:render_labels` | Boolean | `true` | `true` / `false` | Bei `true` wird eine schwebende Mengenbeschriftung (z. B. `Stein x500`) über Mega-Stapeln angezeigt. |
| `item_clumps:merge_radius` | Integer | `1` | `1` bis `10` | Horizontaler Block-Suchradius zum Auffinden identischer Items zum Verschmelzen. |
| `item_clumps:label_min_count` | Integer | `-1` | `-1` bis `2147483647` | Mindestmenge, bevor die Beschriftung gerendert wird. `-1` nutzt Vanilla-Max-Stapelgröße ($> 64$ für Stein, $> 16$ für Perlen). |

---

## 💻 Administrationsbeispiele im Spiel-Chat

Alle GameRules werden in Echtzeit ohne Serverneustart angepasst:

### 1. Suchradius für Verschmelzung anpassen
```text
/gamerule item_clumps:merge_radius 3
```
*Erweitert den Item-Suchradius auf einen horizontalen Umfang von $3\text{ Blöcken}$.*

### 2. Ultrahohe Stapelkapazität einstellen
```text
/gamerule item_clumps:max_clump_size 50000
```
*Erlaubt einzelnen Entitäten am Boden, bis zu $50.000$ Items aufzunehmen.*

### 3. Schwebende Mengenbeschriftungen umschalten
```text
/gamerule item_clumps:render_labels false
```
*Versteckt alle schwebenden Beschriftungen für eine reine Vanilla-Optik.*

### 4. Mindestschwellenwert für Beschriftungen anpassen
```text
/gamerule item_clumps:label_min_count 100
```
*Zeigt Beschriftungen nur bei Stapeln mit $101$ oder mehr Items an.*

---

## 🔗 Verwandte Dokumentation (MC 26.2)
* [[26.2 Befehle & Administration|de_de-26.2-Commands-and-Administration]]
* [[26.2 Konfiguration & GUI|de_de-26.2-Configuration]]
* [[26.2 Mega-Stapel-Zusammenführung|de_de-26.2-Clumping-Mechanics-and-Mega-Stacks]]
