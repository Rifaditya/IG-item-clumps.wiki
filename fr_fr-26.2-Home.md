# Centre de Documentation Minecraft 26.2

Bienvenue dans la documentation dédiée d'**Item Clumps** sur **Minecraft 26.2** (`1.0.23+26.2`), développé par **Dasik (Rifaditya)**.

> 📌 **Avertissement sur le Code Source du Dépôt** : La documentation de ce Wiki reflète l'**état actuel du code source dans le dépôt**, pouvant inclure des commits récents non publiés ou des fonctionnalités en cours de développement avant les publications officielles sur CurseForge et Modrinth.

---

## 📊 Fiche Technique de Version

| Propriété | Valeur |
| :--- | :--- |
| **Version Cible du Jeu** | Minecraft `26.2` (`>=26.2-`) |
| **Version du Mod** | `1.0.23+26.2` |
| **ID du Mod** | `item_clumps` |
| **Ligne de Version** | Instant Gratification (IG) |
| **Environnement** | Côté Serveur Exclusivement (`environment: *`) |
| **Prérequis Java** | Java 25+ (`release = 25`) |
| **Dépendances Requises** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **Fournisseurs GUI Optionnels** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **Chemin de Configuration** | `config/item-clumps.json` |

---

## ⚡ Navigation Rapide des Fonctionnalités (MC 26.2)

Découvrez l'ensemble des systèmes techniques et de gameplay de la version 26.2 :

### 🎮 Gameplay & Mécaniques
* [[26.2 Fusion en Méga-Piles|fr_fr-26.2-Clumping-Mechanics-and-Mega-Stacks]] — Agrégation agressive, élargissement de boîte de collision, protection 64 bits et calcul sans allocation.
* [[26.2 Ramassage Intelligent|fr_fr-26.2-Smart-Pickup-and-Inventory-Distribution]] — Entrée native en lot unique dans l'inventaire, simulation de place et piles propres.
* [[26.2 Intégration des Entonnoirs|fr_fr-26.2-Hopper-and-Automation-Integration]] — Extraction au goutte-à-goutte ($2.5\text{ items/s}$) préservant les cadences d'automatisation.
* [[26.2 Minuteur de Disparition & Âge|fr_fr-26.2-Despawn-Timer-and-Age-Inheritance]] — Héritage de l'âge le plus récent ($\min(\text{age}_A, \text{age}_B)$) pour sécuriser les usines.
* [[26.2 Étiquettes Holographiques & Seuils|fr_fr-26.2-Holographic-Labels-and-Thresholds]] — Rendu d'étiquettes personnalisées vanilla, formatage de quantité et contrôle `label_min_count`.
* [[26.2 Compatibilité des Mods|fr_fr-26.2-Compatibility-and-Integrations]] — Protection des items en vol pour mods d'aimants, sync dynamique avec Stack Size Adjuster et usines.

### ⚙️ Administration & Configuration
* [[26.2 Table des GameRules|fr_fr-26.2-GameRules]] — Tableau complet des 5 GameRules avec namespace, valeurs par défaut et limites.
* [[26.2 Commandes & Administration|fr_fr-26.2-Commands-and-Administration]] — Administration via commandes `/gamerule` standard et interface graphique (politique d'absence).
* [[26.2 Progrès & Statistiques|fr_fr-26.2-Advancements]] — Suivi des statistiques natives via `Stats.ITEM_PICKED_UP` (politique d'absence).
* [[26.2 Configuration & Interface|fr_fr-26.2-Configuration]] — Schéma JSON, interface graphique YACL v3 et valeurs par défaut pour nouveaux mondes.

### 💻 Développement & Ingénierie
* [[26.2 Sécurité ModVersionGuard|fr_fr-26.2-ModVersionGuard-and-Safety]] — Résolution du Knot ClassLoader à l'exécution et vérifications du bytecode.
* [[26.2 Architecture & Mixins|fr_fr-26.2-Architecture-and-Mixins]] — Hiérarchie des paquets, cibles Mixin (`ItemEntityMixin`, `HopperBlockEntityMixin`) et points d'injection.
* [[26.2 Configuration & Compilation Loom|fr_fr-26.2-Developer-Setup-and-Building]] — Configuration JDK 25, commandes Loom Gradle (`./gradlew build --no-daemon`) et publication Maven locale.
* [[26.2 API & Intégration d'Addons|fr_fr-26.2-API-and-Addon-Integration]] — Modèles d'extension et intégration avec l'API DasikLibrary.
* [[26.2 FAQ & Diagnostics|fr_fr-26.2-Troubleshooting-and-FAQ]] — Étapes de diagnostic, FAQ sur la disparition et bancs d'essai de performances.

---

## 🧭 Retour au Hub Central
* [[🏠 Retour au Portail Central|fr_fr-Home]]
* [[📋 Voir la Matrice des Versions Multi-Ères|fr_fr-Version-Compatibility]]
