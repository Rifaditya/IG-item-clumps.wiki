# Dépannage & FAQ (MC 26.2)

Ce document traite des questions fréquentes, scénarios de dépannage courants et diagnostics de performances pour **Item Clumps** sur **Minecraft 26.2**.

---

## ❓ Foire Aux Questions (FAQ)

### Q1 : Les joueurs se connectant à mon serveur doivent-ils installer ce mod ?
**Non.** Item Clumps fonctionne **100 % côté serveur**. Les joueurs avec un client Minecraft Vanilla non modifié peuvent se connecter sans aucun mod ni pack de ressources. Les étiquettes sont affichées nativement via les étiquettes de noms vanilla.

---

### Q2 : Pourquoi mes items ne s'empilent-ils pas jusqu'à 9 999 dans mes coffres ou mon inventaire ?
**C'est délibéré.** Item Clumps est conçu exclusivement pour optimiser les performances des entités au sol. Il évite scrupuleusement de toucher aux limites d'inventaire ou de coffres afin d'éviter toute pollution, bogue de fabrication ou incompatibilité avec le jeu d'origine.

---

### Q3 : Les usines à monstres à fort rendement feront-elles disparaître les items ?
**Non.** Item Clumps implémente l'**Héritage de l'Âge le Plus Récent** ($\min(\text{age}_A, \text{age}_B)$). Chaque fois qu'un nouvel item fusionne avec un méga-amas existant, le minuteur de disparition de tout l'amas retombe à `0`. Tant que votre usine génère des items, ils ne disparaîtront jamais.

---

### Q4 : Quand les amas inactifs disparaissent-ils (despawn) ?
Dès qu'une usine cesse de produire et qu'un amas reste inactif sans nouvelle fusion, le minuteur vanilla standard de 5 minutes ($6\,000\text{ ticks} = 300\text{s}$) s'écoule normalement et supprime l'amas pour éviter de surcharger la sauvegarde du monde.

---

### Q5 : Comment masquer les étiquettes flottantes de quantité ?
Exécutez la commande suivante en jeu :
```text
/gamerule item_clumps:render_labels false
```

---

### Q6 : Puis-je modifier la distance requise pour que les items fusionnent ?
Oui ! Utilisez la GameRule `item_clumps:merge_radius` (plage valide de $1\text{ à }10\text{ blocs}$) :
```text
/gamerule item_clumps:merge_radius 3
```

---

## 🛠️ Matrice de Diagnostic

| Problème | Cause Racine | Solution |
| :--- | :--- | :--- |
| **Les items ne fusionnent pas** | `item_clumps:enable_clumping` est à `false` | Exécutez `/gamerule item_clumps:enable_clumping true` |
| **Étiquettes non visibles** | Quantité inférieure au stack max ou à `label_min_count` | Ajustez `/gamerule item_clumps:label_min_count -1` |
| **L'entonnoir n'aspire pas** | Le conteneur de l'entonnoir est plein | Libérez de l'espace dans l'entonnoir |
| **Les items ne fusionnent pas en vol** | Un mod d'aimant attire les items | Comportement prévu pour éviter des sauts visuels de trajectoire |

---

## 🔗 Documentation Associée (MC 26.2)
* [[26.2 Table des GameRules|fr_fr-26.2-GameRules]]
* [[26.2 Minuteur de Disparition & Âge|fr_fr-26.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.2 Configuration & Interface|fr_fr-26.2-Configuration]]
