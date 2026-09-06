# ModVersionGuard y seguridad en tiempo de ejecución (MC 26.2)

Este documento detalla las comprobaciones de cargadores de clases sin dependencias, la arquitectura de protección de versión y mecanismos de protección de código de bytes en **Item Clumps** para **Minecraft 26.2**.

---

## 📊 Ficha técnica de características

| Propiedad | Valor |
| :--- | :--- |
| **Nombre del sistema** | Guardia de versión Knot ClassLoader |
| **Clase objetivo** | `net.instantgratification.item_clumps.util.ModVersionGuard` |
| **Clase verificada** | `net.minecraft.world.entity.item.ItemEntity` |
| **Verificación de biblioteca** | `net.dasik.social.api.config.ConfigHelper` (Requiere DasikLibrary $\ge 1.7.4$) |
| **Objetivo de seguridad** | Prevenir corrupción del mundo si se carga en una API de Minecraft incompatible |

---

## 🛡️ La arquitectura Knot ClassLoader

En Fabric Loader, las clases de mods se cargan en diferentes cargadores de clases (Knot ClassLoader vs. cargador de aplicaciones del sistema). Una llamada estándar a `Class.forName(name)` puede fallar falsamente o resolver clases obsoletas si no consulta el cargador de contexto del hilo activo.

Item Clumps implementa una resolución de cargador de clases en dos etapas:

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

## 💻 Implementación del código fuente Java real

De `ModVersionGuard.java` en Minecraft 26.2:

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

## 🔗 Documentación relacionada (MC 26.2)
* [[26.2 Configuración y Compilación Loom|es_es-26.2-Developer-Setup-and-Building]]
* [[26.2 Arquitectura y Mixins|es_es-26.2-Architecture-and-Mixins]]
* [[26.2 Preguntas Frecuentes y Diagnóstico|es_es-26.2-Troubleshooting-and-FAQ]]
