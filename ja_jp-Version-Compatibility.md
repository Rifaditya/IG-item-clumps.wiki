# バージョン互換性マトリクス

本書では、**Item Clumps** が対応するMinecraftバージョン、実行環境、開発ツールチェーン、互換性の範囲について包括的な概要を提供します。

> 📌 **リポジトリソース免責事項**: 本Wikiのドキュメントは**リポジトリ内の最新ソースコードの状態**を反映しており、CurseForgeやModrinthで公開されているビルドより先の未リリース機能や最新コミットが含まれる場合があります。

---

## 🧭 マルチ世代ライフサイクルマトリクス

| 対象バージョン | 世代 | SemVerタグ | Java | Fabric Loader | Fabric API | DasikLibrary | 設定GUI提供元 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | Modern Sovereign Era | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (ユニバーサル) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | Modern Sovereign Era | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ ビルドツールチェーンと環境仕様

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Gradleプロジェクトパス**: `Item Clumps v26.2/Item Clumps 26.2`
* **Loomバージョン**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Javaターゲットバージョン**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 内の依存関係範囲**:*
  ```json
  "depends": {
    "fabricloader": ">=0.19.1",
    "minecraft": ">=26.2-",
    "java": ">=25",
    "fabric-api": "*",
    "dasik-library": ">=1.8.2"
  },
  "suggests": {
    "yet-another-config-lib": "*",
    "modmenu": "*"
  }
  ```
* **実行時バージョン保護**: `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Gradleプロジェクトパス**: `Item Clumps v26.1/Item Clumps 26.1`
* **Loomバージョン**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Javaターゲットバージョン**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 内の依存関係範囲**:*
  ```json
  "depends": {
    "fabricloader": ">=0.19.1",
    "minecraft": ">=26.1.2",
    "java": ">=25",
    "fabric-api": ">=0.145.4+26.1.2",
    "dasik-library": ">=1.6.9+build.22"
  },
  "suggests": {
    "cloth-config": "*",
    "modmenu": "*"
  }
  ```

---

## 🏛️ 「1 Jar, 1 Version」の法則とアーカイブ構造

モジュール管理方針に基づき、各対象バージョンは独立したサブプロジェクトとして管理され、それぞれ個別のJARとしてビルドされます:

```
Instant Gratification Collection/Item Clumps/
├── Archive Jar of all versions/
│   ├── item-clumps-1.0.4+26.1.2.jar
│   └── item-clumps-1.0.23+26.2.jar
├── Item Clumps v26.1/
│   └── Item Clumps 26.1/
│       └── build/libs/item-clumps-1.0.4+26.1.2.jar
└── Item Clumps v26.2/
    └── Item Clumps 26.2/
        └── build/libs/item-clumps-1.0.23+26.2.jar
```

---

## 🔗 バージョン専用ドキュメントハブ

バージョン固有のメカニクス、GameRules、設定ガイドの詳細は以下を参照してください:
* [[👉 Minecraft 26.2 ドキュメントハブを開く|ja_jp-26.2-Home]]
* [[👉 Minecraft 26.1.2 ドキュメントハブを開く|ja_jp-26.1.2-Home]]
