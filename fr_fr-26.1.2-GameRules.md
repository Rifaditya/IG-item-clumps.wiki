# Référence des GameRules avec Namespace (MC 26.1.2)

Ce document fournit une référence complète de toutes les GameRules enregistrées par **Item Clumps** sur **Minecraft 26.1.2**.

---

## 📊 Fiche Technique de Catégorie GameRules

| Propriété | Valeur |
| :--- | :--- |
| **Identifiant de Catégorie** | `item_clumps:item_clumps` |
| **Titre Localisé** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Méthode d'Enregistrement** | `DynamicGameRuleManager.registerCategory(...)` (API DasikLibrary) |
| **Persistance en Jeu** | Sauvegardé par monde dans `level.dat` (CompoundTag `GameRules`) |

---

## 📋 Tableau de Référence Complet des GameRules

| Identifiant GameRule | Type | Par Défaut | Limites Valides | Description & Effet en Jeu |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Booléen | `true` | `true` / `false` | Interrupteur principal. Si `true`, les items fusionnent au-delà des limites normales. |
| `item_clumps:max_clump_size` | Entier | `9999` | `64` à `2147483647` | Nombre total maximal d'items dans une entité au sol. |
| `item_clumps:render_labels` | Booléen | `true` | `true` / `false` | Si `true`, affiche une étiquette flottante (ex. `Pierre x500`) au-dessus des méga-piles. |
| `item_clumps:merge_radius` | Entier | `1` | `1` à `10` | Rayon horizontal en blocs pour rechercher des items identiques à fusionner. |

---

## 💻 Exemples d'Administration via le Chat en Jeu

### 1. Ajustement du Rayon de Recherche de Fusion
```text
/gamerule item_clumps:merge_radius 3
```

### 2. Définition de la Capacité d'Amas
```text
/gamerule item_clumps:max_clump_size 50000
```

### 3. Activation/Désactivation des Étiquettes Flottantes
```text
/gamerule item_clumps:render_labels false
```

---

## 🔗 Documentation Associée (MC 26.1.2)
* [[26.1.2 Commandes & Administration|fr_fr-26.1.2-Commands-and-Administration]]
* [[26.1.2 Configuration & Interface|fr_fr-26.1.2-Configuration]]
* [[26.1.2 Fusion en Méga-Piles|fr_fr-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
