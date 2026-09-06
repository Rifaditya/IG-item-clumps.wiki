# Commandes & Administration (MC 26.1.2)

Ce document détaille l'administration de serveur, nœuds de permissions, syntaxe de commandes et vérification de la Politique d'Absence pour **Item Clumps** sur **Minecraft 26.1.2**.

---

## 📊 Fiche Technique d'Administration

| Propriété | Valeur |
| :--- | :--- |
| **Moteur de Commandes** | Règles du jeu natives Minecraft Vanilla (`/gamerule`) |
| **Niveau de Permission Requis** | Niveau 2 (OP / Administrateur / Triche activée en solo) |
| **Commandes Brigadier Dédiées** | **Aucune** (Politique d'absence vérifiée : `/gamerule` standard) |
| **Côté d'Exécution** | Côté Serveur / Console & Chat du serveur intégré |

---

## 📜 Politique d'Absence & Architecture

> 📌 **Vérification de la Politique d'Absence** : Item Clumps omet intentionnellement tout sous-arbre de commandes Brigadier personnalisé (pas de commande `/itemclumps`). Toutes les fonctionnalités administratives sont intégrées à 100 % dans le moteur natif des `GameRules` de Minecraft.

---

## 🛠️ Syntaxe des Commandes & Requêtes

### 1. Consultation des Valeurs Actives
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. Modification des Valeurs
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 Documentation Associée (MC 26.1.2)
* [[26.1.2 Table des GameRules|fr_fr-26.1.2-GameRules]]
* [[26.1.2 Configuration & Interface|fr_fr-26.1.2-Configuration]]
* [[26.1.2 FAQ & Diagnostics|fr_fr-26.1.2-Troubleshooting-and-FAQ]]
