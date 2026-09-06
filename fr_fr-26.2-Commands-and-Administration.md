# Commandes & Administration (MC 26.2)

Ce document détaille l'administration de serveur, nœuds de permissions, syntaxe de commandes et vérification de la Politique d'Absence pour **Item Clumps** sur **Minecraft 26.2**.

---

## 📊 Fiche Technique d'Administration

| Propriété | Valeur |
| :--- | :--- |
| **Moteur de Commandes** | Règles du jeu natives Minecraft Vanilla (`/gamerule`) |
| **Niveau de Permission Requis** | Niveau 2 (OP / Administrateur / Triche activée en solo) |
| **Commandes Brigadier Dédiées** | **Aucune** (Politique d'absence vérifiée : `/gamerule` standard) |
| **Côté d'Exécution** | Côté Serveur / Console & Chat du serveur intégré |
| **Synchronisation** | Instantanée (aucun redémarrage serveur requis) |

---

## 📜 Politique d'Absence & Architecture

> 📌 **Vérification de la Politique d'Absence** : Item Clumps omet intentionnellement tout sous-arbre de commandes Brigadier personnalisé (ex. pas de commande `/itemclumps`). Toutes les fonctions administratives sont intégrées à 100 % dans le moteur natif des `GameRules` de Minecraft. Cela garantit une compatibilité maximale avec les blocs de commande vanilla, les plugins de permissions (LuckPerms) et les panneaux d'administration (Pterodactyl, AMP).

---

## 🛠️ Syntaxe des Commandes & Requêtes

Les administrateurs peuvent consulter ou modifier les valeurs à l'aide de la syntaxe standard :

### 1. Consultation des Valeurs Actives
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
/gamerule item_clumps:label_min_count
```

### 2. Modification des Valeurs
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
/gamerule item_clumps:label_min_count <integer (-1 to max)>
```

---

## 🖥️ Écran Graphique des Règles de Jeu

En solo ou sur monde LAN :
1. Rendez-vous dans le **Menu de jeu** $\rightarrow$ **Modifier le monde** (ou **Créer un monde** $\rightarrow$ **Règles du jeu**).
2. Faites défiler jusqu'à la catégorie personnalisée intitulée **« Item Clumps »**.
3. Cochez les cases pour les booléens ou saisissez les valeurs numériques directement dans les champs textuels.

---

## 🔗 Documentation Associée (MC 26.2)
* [[26.2 Table des GameRules|fr_fr-26.2-GameRules]]
* [[26.2 Configuration & Interface|fr_fr-26.2-Configuration]]
* [[26.2 FAQ & Diagnostics|fr_fr-26.2-Troubleshooting-and-FAQ]]
