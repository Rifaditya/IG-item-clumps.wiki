# ModVersionGuardと実行時安全性 (MC 26.2)

本書では、**Minecraft 26.2** における外部依存ゼロの実行時クラスローダー検査、バージョン保護アーキテクチャ、バイトコード安全機構を解説します。

---

## 📊 機能情報ボックス

| 項目 | 値 |
| :--- | :--- |
| **システム名** | Knotクラスローダー・バージョンガード |
| **対象クラス** | `net.instantgratification.item_clumps.util.ModVersionGuard` |
| **検証クラス** | `net.minecraft.world.entity.item.ItemEntity` |
| **ライブラリ検証** | `net.dasik.social.api.config.ConfigHelper` (DasikLibrary $\ge 1.7.4$ が必要) |
| **安全目標** | 非互換なMinecraft環境での起動によるワールド破損を防止 |

---

## 🛡️ Knotクラスローダーアーキテクチャ

Fabric Loader環境では、MODのクラスは複数のクラスローダーに分かれてロードされます。アクティブスレッドのローダーを介さない通常の `Class.forName(name)` 呼び出しは誤って失敗する可能性があります。

Item Clumps は2段階の安全なクラスローダー解決を実装しています:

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

## 💻 実際のJavaソースコード実装

Minecraft 26.2 の `ModVersionGuard.java` より:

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

## 🔗 関連ドキュメント (MC 26.2)
* [[26.2 開発環境と Loom ビルド|ja_jp-26.2-Developer-Setup-and-Building]]
* [[26.2 アーキテクチャと Mixin|ja_jp-26.2-Architecture-and-Mixins]]
* [[26.2 FAQ と診断|ja_jp-26.2-Troubleshooting-and-FAQ]]
