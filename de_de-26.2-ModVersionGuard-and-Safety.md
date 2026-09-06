# ModVersionGuard & Laufzeitsicherheit (MC 26.2)

Dieses Dokument beschreibt abhängigkeitsfreie Laufzeit-Klassenlader-Prüfungen, Versionswächter-Architektur und Bytecode-Schutzmechanismen in **Item Clumps** für **Minecraft 26.2**.

---

## 📊 Feature-Infobox

| Eigenschaft | Wert |
| :--- | :--- |
| **Systemname** | Knot-Klassenlader-Versionswächter |
| **Zielklasse** | `net.instantgratification.item_clumps.util.ModVersionGuard` |
| **Geprüfte Klasse** | `net.minecraft.world.entity.item.ItemEntity` |
| **Bibliotheksprüfung** | `net.dasik.social.api.config.ConfigHelper` (Erfordert DasikLibrary $\ge 1.7.4$) |
| **Sicherheitsziel** | Verhindert Weltbeschädigung bei inkompatibler Minecraft-API |

---

## 🛡️ Die Knot-ClassLoader-Architektur

Im Fabric Loader werden Mod-Klassen über unterschiedliche Klassenlader geladen (Knot vs. System). Ein normaler Aufruf von `Class.forName(name)` kann fehlschlagen, wenn nicht der Thread-Kontextlader befragt wird.

Item Clumps implementiert eine zweistufige Klassenlader-Auflösung:

```
                     ┌───────────────────────────────────┐
                     │ ModVersionGuard.checkClass Invoked│
                     └─────────────────┬─────────────────┘
                                       │
                                       ▼
                     ┌───────────────────────────────────┐
                     │ Query Knot Thread Context Loader  │
                     │ Thread.currentThread()            │
                     │   .getContextClassLoader()        │
                     └─────────────────┬─────────────────┘
                                       │
                      ┌────────────────┴────────────────┐
                      │ (Success)                       │ (ClassNotFoundException)
                      ▼                                 ▼
        ┌───────────────────────────┐     ┌───────────────────────────┐
        │ Game Continues Execution  │     │ Fallback to Current Loader│
        │ Safe Runtime Verified     │     │ ModVersionGuard.class     │
        └───────────────────────────┘     │   .getClassLoader()       │
                                          └─────────────┬─────────────┘
                                                        │
                                       ┌────────────────┴────────────────┐
                                       │ (Success)                       │ (ClassNotFoundException)
                                       ▼                                 ▼
                         ┌───────────────────────────┐     ┌───────────────────────────┐
                         │ Game Continues Execution  │     │ Throw Descriptive Warning │
                         │ Safe Runtime Verified     │     │ Halt Corrupted World Load │
                         └───────────────────────────┘     └───────────────────────────┘
```

---

## 💻 Reale Java-Quellcode-Implementierung

Aus `ModVersionGuard.java` in Minecraft 26.2:

```java
// Copyright (C) 2026 Dasik (Rifaditya) | GNU GPLv3
package net.instantgratification.item_clumps.util;

public final class ModVersionGuard {
    private ModVersionGuard() {}

    public static void checkClass(String modName, String requiredClassName) {
        ClassLoader contextLoader = Thread.currentThread().getContextClassLoader();
        ClassLoader currentLoader = ModVersionGuard.class.getClassLoader();
        try {
            if (contextLoader != null) {
                Class.forName(requiredClassName, false, contextLoader);
            } else {
                Class.forName(requiredClassName, false, currentLoader);
            }
        } catch (ClassNotFoundException e) {
            try {
                Class.forName(requiredClassName, false, currentLoader);
            } catch (ClassNotFoundException e2) {
                throw new RuntimeException("\n" +
                    "=====================================================================\n" +
                    " [PRE-RELEASE / VERSION GUARD WARNING] " + modName + "\n" +
                    "---------------------------------------------------------------------\n" +
                    " CRITICAL: Incompatible Minecraft Game Runtime or Missing Class!\n" +
                    " Required Class : " + requiredClassName + "\n" +
                    " Status         : UNRESOLVED AT RUNTIME\n\n" +
                    " Safety Protection:\n" +
                    " Execution halted to prevent unreleased/incompatible build deployment\n" +
                    " or broken world state save corruption.\n\n" +
                    " Troubleshooting Steps:\n" +
                    " 1. Verify target Minecraft version (26.2+ release drop).\n" +
                    " 2. Ensure all required dependencies (Fabric API, DasikLibrary) are loaded.\n" +
                    " 3. Build/Download a verified matching release JAR from Modrinth/CurseForge.\n" +
                    "=====================================================================");
            }
        }
    }
}
```

---

## 🔗 Verwandte Dokumentation (MC 26.2)
* [[26.2 Setup & Loom-Build|de_de-26.2-Developer-Setup-and-Building]]
* [[26.2 Architektur & Mixins|de_de-26.2-Architecture-and-Mixins]]
* [[26.2 FAQ & Diagnose|de_de-26.2-Troubleshooting-and-FAQ]]
