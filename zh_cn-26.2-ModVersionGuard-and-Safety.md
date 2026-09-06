# ModVersionGuard 运行时安全守卫 (MC 26.2)

本文档深入阐释 **Minecraft 26.2** 下 **Item Clumps** 的零依赖运行时类加载器检测、版本守卫架构与字节码安全防护机制。

---

## 📊 特性信息框

| 属性 | 数值 |
| :--- | :--- |
| **系统名称** | Knot 类加载器版本守卫 |
| **目标类** | `net.instantgratification.item_clumps.util.ModVersionGuard` |
| **验证目标类** | `net.minecraft.world.entity.item.ItemEntity` |
| **基础库验证** | `net.dasik.social.api.config.ConfigHelper`（需要 DasikLibrary $\ge 1.7.4$） |
| **安全目标** | 防止在不兼容的 Minecraft API 下启动导致世界存档损坏 |

---

## 🛡️ Knot 类加载器架构与安全解析

在 Fabric Loader 中，模组类是通过不同类加载器加载的（Knot 类加载器与系统应用程序加载器）。若不查询当前线程上下文加载器，普通的 `Class.forName(name)` 可能意外报错或解析到过时类。

Item Clumps 实现了双阶段类加载解析机制：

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

## 💻 真实源码实现参考

源自 Minecraft 26.2 的 `ModVersionGuard.java`：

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

## 🔗 相关文档 (MC 26.2)
* [[26.2 开发者配置与构建|zh_cn-26.2-Developer-Setup-and-Building]]
* [[26.2 架构设计与 Mixin|zh_cn-26.2-Architecture-and-Mixins]]
* [[26.2 常见问题与诊断|zh_cn-26.2-Troubleshooting-and-FAQ]]
