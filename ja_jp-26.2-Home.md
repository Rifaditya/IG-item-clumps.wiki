# Minecraft 26.2 ドキュメントハブ

**Dasik (Rifaditya)** が設計した、**Minecraft 26.2** (`1.0.23+26.2`) 向け **Item Clumps** の専用ドキュメントへようこそ。

> 📌 **リポジトリソース免責事項**: 本Wikiのドキュメントは**リポジトリ内の最新ソースコードの状態**を反映しており、CurseForgeやModrinthで公開されているビルドより先の未リリース機能や最新コミットが含まれる場合があります。

---

## 📊 バージョン情報ボックス

| 項目 | 値 |
| :--- | :--- |
| **対象ゲームバージョン** | Minecraft `26.2` (`>=26.2-`) |
| **MODバージョン** | `1.0.23+26.2` |
| **MOD ID** | `item_clumps` |
| **シリーズ** | Instant Gratification (IG) |
| **環境** | サーバーサイド専用 (`environment: *`) |
| **必要Javaバージョン** | Java 25+ (`release = 25`) |
| **必須依存関係** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **任意GUIプロバイダー** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **設定ファイルパス** | `config/item-clumps.json` |

---

## ⚡ 機能クイックナビゲーション (MC 26.2)

26.2 リリースの完全な技術仕様とゲームプレイシステムを確認する:

### 🎮 ゲームプレイとメカニクス
* [[26.2 メガスタック結合メカニクス|ja_jp-26.2-Clumping-Mechanics-and-Mega-Stacks]] — 強力なアイテム集約、当たり判定拡大、64ビットオーバーフロー対策、ヒープ割り当てゼロ計算。
* [[26.2 スマート回収システム|ja_jp-26.2-Smart-Pickup-and-Inventory-Distribution]] — 一括インベントリ取得、容量シミュレーション、バニラスタック生成。
* [[26.2 ホッパー自動化連携|ja_jp-26.2-Hopper-and-Automation-Integration]] — バニラの自動化タイミングを維持する1個抽出ドリップ処理 ($2.5\text{ 個/秒}$)。
* [[26.2 デスポーンタイマーと年齢継承|ja_jp-26.2-Despawn-Timer-and-Age-Inheritance]] — トラップタワーを守る最新寿命継承 ($\min(\text{age}_A, \text{age}_B)$)。
* [[26.2 ホログラフィックラベルと閾値|ja_jp-26.2-Holographic-Labels-and-Thresholds]] — バニラネームタグ描画、数量フォーマット、`label_min_count` しきい値制御。
* [[26.2 Mod 互換性|ja_jp-26.2-Compatibility-and-Integrations]] — マグネットMOD飛行中の保護、Stack Size Adjuster動的同期、トラップサポート。

### ⚙️ サーバー管理と設定
* [[26.2 GameRules 一覧表|ja_jp-26.2-GameRules]] — 全5種のGameRules一覧、初期値、設定可能範囲、ローカライズ名。
* [[26.2 コマンドと管理|ja_jp-26.2-Commands-and-Administration]] — 標準の `/gamerule` コマンドおよび設定UIによるサーバー管理 (不在ポリシー確認済み)。
* [[26.2 進捗と統計|ja_jp-26.2-Advancements]] — `Stats.ITEM_PICKED_UP` を通じたネイティブな統計追跡 (不在ポリシー確認済み)。
* [[26.2 設定と GUI|ja_jp-26.2-Configuration]] — JSONスキーマ、YACL v3 GUI連携、新規ワールドの初期値設定。

### 💻 開発と技術仕様
* [[26.2 ModVersionGuard と安全性|ja_jp-26.2-ModVersionGuard-and-Safety]] — 実行時Knotクラスローダー解決とバイトコード安全保護。
* [[26.2 アーキテクチャと Mixin|ja_jp-26.2-Architecture-and-Mixins]] — パッケージ階層、Mixin対象 (`ItemEntityMixin`, `HopperBlockEntityMixin`)、注入ポイント。
* [[26.2 開発環境と Loom ビルド|ja_jp-26.2-Developer-Setup-and-Building]] — JDK 25設定、Loom Gradleビルドコマンド (`./gradlew build --no-daemon`)、ローカルMaven公開。
* [[26.2 API とアドオン連携|ja_jp-26.2-API-and-Addon-Integration]] — 拡張パターンとDasikLibrary API連携。
* [[26.2 FAQ と診断|ja_jp-26.2-Troubleshooting-and-FAQ]] — 診断手順、消滅に関するFAQ、ベンチマークテスト。

---

## 🧭 セントラルハブに戻る
* [[🏠 セントラルポータルに戻る|ja_jp-Home]]
* [[📋 マルチ世代バージョンマトリクスを表示|ja_jp-Version-Compatibility]]
