# Référence des GameRules avec Namespace (MC 26.2)

Ce document fournit une référence complète de toutes les GameRules enregistrées par **Item Clumps** sur **Minecraft 26.2**.

---

## 📊 Fiche Technique de Catégorie GameRules

| Propriété | Valeur |
| :--- | :--- |
| **Identifiant de Catégorie** | `item_clumps:item_clumps` |
| **Titre Localisé** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Méthode d'Enregistrement** | `DynamicGameRuleManager.registerCategory(...)` (API DasikLibrary) |
| **Persistance en Jeu** | Sauvegardé par monde dans `level.dat` (CompoundTag `GameRules`) |
| **Autorité Réseau** | Autorité côté serveur (évalué dynamiquement à chaque tick serveur) |

---

## 📋 Tableau de Référence Complet des GameRules

| Identifiant GameRule | Type | Par Défaut | Limites Valides | Description & Effet en Jeu |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Booléen | `true` | `true` / `false` | Interrupteur principal. Si `true`, les items au sol fusionnent au-delà des limites. Si `false`, retour à la fusion vanilla de 64. |
| `item_clumps:max_clump_size` | Entier | `9999` | `64` à `2147483647` | Nombre total maximal d'items dans une entité. *(Remarque : Désactivé si `stack-size-adjuster` est présent)*. |
| `item_clumps:render_labels` | Booléen | `true` | `true` / `false` | Si `true`, affiche une étiquette flottante (ex. `Pierre x500`) au-dessus des méga-piles. |
| `item_clumps:merge_radius` | Entier | `1` | `1` à `10` | Rayon horizontal en blocs pour rechercher des items identiques à fusionner. |
| `item_clumps:label_min_count` | Entier | `-1` | `-1` à `2147483647` | Seuil avant d'afficher l'étiquette. `-1` utilise la taille maximale vanilla ($> 64$ pour la pierre, $> 16$ pour les perles). |

---

## 💻 Exemples d'Administration via le Chat en Jeu

Toutes les GameRules sont modifiées en temps réel sans redémarrage de serveur :

### 1. Ajustement du Rayon de Recherche de Fusion
```text
/gamerule item_clumps:merge_radius 3
```
*Élargit le rayon de recherche d'items à un périmètre horizontal de $3\text{ blocs}$.*

### 2. Définition d'une Capacité d'Amas Ultra-Élevée
```text
/gamerule item_clumps:max_clump_size 50000
```
*Permet aux entités individuelles au sol de contenir jusqu'à $50\,000$ items.*

### 3. Activation/Désactivation des Étiquettes Flottantes
```text
/gamerule item_clumps:render_labels false
```
*Masque toutes les étiquettes flottantes pour un rendu visuel 100 % vanilla.*

### 4. Personnalisation du Seuil Minimal d'Étiquette
```text
/gamerule item_clumps:label_min_count 100
```
*Affiche les étiquettes uniquement sur les amas contenant $101$ items ou plus.*

---

## 🔗 Documentation Associée (MC 26.2)
* [[26.2 Commandes & Administration|fr_fr-26.2-Commands-and-Administration]]
* [[26.2 Configuration & Interface|fr_fr-26.2-Configuration]]
* [[26.2 Fusion en Méga-Piles|fr_fr-26.2-Clumping-Mechanics-and-Mega-Stacks]]
