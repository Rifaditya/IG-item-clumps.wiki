# Architektur & Mixin-Übersicht (MC 26.2)

Dieses Dokument beschreibt die interne Paketstruktur, Klassenhierarchie, Mixin-Ziele, Shadow-Member und Injektionspunkte für **Item Clumps** auf **Minecraft 26.2**.

---

## 🌳 Pakethierarchie & Klassendiagramm

```
net.instantgratification.item_clumps
│
├── ItemClumpsFabric.java                   [Main Entrypoint / GameRules Registration]
│
├── config/
│   ├── ItemClumpsConfig.java               [Configuration POJO / ConfigHelper Persistence]
│   ├── ModMenuIntegration.java             [ModMenuApi Provider / Safe GUI Factory]
│   └── YaclScreenHelper.java               [YetAnotherConfigLib v3 Screen Factory]
│
├── mixin/
│   ├── HopperBlockEntityMixin.java         [Hopper Drip Extraction Mixin]
│   └── ItemEntityMixin.java                [Mega-Stack Aggregation & Smart Pickup Mixin]
│
└── util/
    └── ModVersionGuard.java                [Knot ClassLoader Runtime Safety Guard]
```

---

## 🛠️ Vollständige Mixin-Ziele & Injektionsübersicht

### 1. `ItemEntityMixin.java`
* **Zielklasse**: `net.minecraft.world.entity.item.ItemEntity`
* **Oberklassen-Erweiterung**: `extends net.minecraft.world.entity.Entity`

| Member / Methode | Annotation | Injektionspunkt | Zweck |
| :--- | :---: | :---: | :--- |
| `getItem()` | `@Shadow` | N/A | Greift auf den Item-Stapel zu. |
| `setItem(ItemStack)` | `@Shadow` | N/A | Ändert den Item-Stapel und aktualisiert Tracker-Daten. |
| `target` | `@Shadow` | N/A | UUID des Zielspielers (für Wurf-Sicherheit). |
| `pickupDelay` | `@Shadow` | N/A | Ticks des Aufhebeverzögerungs-Timers. |
| `age` | `@Shadow` | N/A | Ticks des Despawn-Alters-Timers ($0\text{ bis }6000$). |
| `setItem` | `@Inject` | `@At("TAIL")` | Aktualisiert das Namensschild bei Änderung der Stapelmenge. |
| `isMergable` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Überschreibt Max-Stapel-Prüfung durch `max_clump_size`-GameRule. |
| `mergeWithNeighbours` | `@Redirect` | `INVOKE -> AABB.inflate(DDD)` | Allokationsfreie Erweiterung des horizontalen Suchradius ($r \in [1, 10]$). |
| `tryToMerge` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Führt 64-Bit-Summenberechnung, Altersvererbung und Magnetprüfung aus. |
| `playerTouch` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Übergibt Items im Single-Batch als saubere Vanilla-Stapel ins Inventar. |

---

### 2. `HopperBlockEntityMixin.java`
* **Zielklasse**: `net.minecraft.world.level.block.entity.HopperBlockEntity`

| Methode | Annotation | Injektionspunkt | Zweck |
| :--- | :---: | :---: | :--- |
| `addItem(Container, ItemEntity)` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Zieht 1-Item-Portionen ($2.5\text{ Items/s}$) aus Mega-Stapeln in Trichter. |

---

## 📄 Mixin-Konfiguration (`item-clumps.mixins.json`)

```json
{
    "required": true,
    "package": "net.instantgratification.item_clumps.mixin",
    "compatibilityLevel": "JAVA_25",
    "refmap": "item-clumps-refmap.json",
    "mixins": [
        "HopperBlockEntityMixin",
        "ItemEntityMixin"
    ],
    "injectors": {
        "defaultRequire": 1
    }
}
```

---

## 🔗 Verwandte Dokumentation (MC 26.2)
* [[26.2 Mega-Stapel-Zusammenführung|de_de-26.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.2 Trichter-Integration|de_de-26.2-Hopper-and-Automation-Integration]]
* [[26.2 Setup & Loom-Build|de_de-26.2-Developer-Setup-and-Building]]
