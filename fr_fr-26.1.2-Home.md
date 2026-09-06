# Centre de Documentation Minecraft 26.1.2

Bienvenue dans la documentation dédiée d'**Item Clumps** sur **Minecraft 26.1.2** (`1.0.4+26.1.2`), développé par **Dasik (Rifaditya)**.

> 📌 **Avertissement sur le Code Source du Dépôt** : La documentation de ce Wiki reflète l'**état actuel du code source dans le dépôt**, pouvant inclure des commits récents non publiés ou des fonctionnalités en cours de développement avant les publications officielles sur CurseForge et Modrinth.

---

## 📊 Fiche Technique de Version

| Propriété | Valeur |
| :--- | :--- |
| **Version Cible du Jeu** | Minecraft `26.1.2` (`>=26.1.2`) |
| **Version du Mod** | `1.0.4+26.1.2` |
| **ID du Mod** | `item_clumps` |
| **Ligne de Version** | Instant Gratification (IG) |
| **Environnement** | Côté Serveur Exclusivement (`environment: *`) |
| **Prérequis Java** | Java 25+ (`release = 25`) |
| **Dépendances Requises** | `fabricloader >=0.19.1`, `fabric-api >=0.145.4+26.1.2`, `dasik-library >=1.6.9+build.22` |
| **Fournisseurs GUI Optionnels** | `cloth-config *` (Cloth Config v2), `modmenu *` |
| **Chemin de Configuration** | `config/item-clumps.json` |

---

## ⚡ Navigation Rapide des Fonctionnalités (MC 26.1.2)

Découvrez l'ensemble des systèmes techniques et de gameplay de la version 26.1.2 :

### 🎮 Gameplay & Mécaniques
* [[26.1.2 Fusion en Méga-Piles|fr_fr-26.1.2-Clumping-Mechanics-and-Mega-Stacks]] — Agrégation des items au sol, élargissement de boîte de collision et calculs de fusion.
* [[26.1.2 Ramassage Intelligent|fr_fr-26.1.2-Smart-Pickup-and-Inventory-Distribution]] — Entrée séquentielle par lots, simulation de capacité et piles vanilla propres.
* [[26.1.2 Intégration des Entonnoirs|fr_fr-26.1.2-Hopper-and-Automation-Integration]] — Extraction au goutte-à-goutte ($2.5\text{ items/s}$) respectant les cadences d'automatisation.
* [[26.1.2 Minuteur de Disparition & Âge|fr_fr-26.1.2-Despawn-Timer-and-Age-Inheritance]] — Héritage de l'âge le plus récent ($\min(\text{age}_A, \text{age}_B)$) pour protéger les usines.
* [[26.1.2 Étiquettes Holographiques|fr_fr-26.1.2-Holographic-Labels]] — Rendu d'étiquettes personnalisées vanilla et formatage de la quantité.

### ⚙️ Administration & Configuration
* [[26.1.2 Table des GameRules|fr_fr-26.1.2-GameRules]] — Tableau de référence des 4 GameRules avec namespace, valeurs par défaut et limites.
* [[26.1.2 Commandes & Administration|fr_fr-26.1.2-Commands-and-Administration]] — Administration via commandes standard `/gamerule` et interface graphique (vérification de la politique d'absence).
* [[26.1.2 Progrès & Statistiques|fr_fr-26.1.2-Advancements]] — Suivi des statistiques natives Minecraft via `Stats.ITEM_PICKED_UP` (vérification de la politique d'absence).
* [[26.1.2 Configuration & Interface|fr_fr-26.1.2-Configuration]] — Schéma JSON, intégration Cloth Config v2 et valeurs par défaut pour nouveaux mondes.

### 💻 Développement & Ingénierie
* [[26.1.2 Architecture & Mixins|fr_fr-26.1.2-Architecture-and-Mixins]] — Hiérarchie des paquets, cibles Mixin (`ItemEntityMixin`, `HopperBlockEntityMixin`) et points d'injection.
* [[26.1.2 Configuration & Compilation Loom|fr_fr-26.1.2-Developer-Setup-and-Building]] — Configuration JDK 25, commandes de compilation Loom Gradle (`./gradlew build --no-daemon`) et publication Maven locale.
* [[26.1.2 API & Intégration d'Addons|fr_fr-26.1.2-API-and-Addon-Integration]] — Modèles d'extension et intégration avec l'API DasikLibrary.
* [[26.1.2 FAQ & Diagnostics|fr_fr-26.1.2-Troubleshooting-and-FAQ]] — Étapes de diagnostic, FAQ sur la disparition et tests de performance.

---

## 🧭 Retour au Hub Central
* [[🏠 Retour au Portail Central|fr_fr-Home]]
* [[📋 Voir la Matrice des Versions Multi-Ères|fr_fr-Version-Compatibility]]
