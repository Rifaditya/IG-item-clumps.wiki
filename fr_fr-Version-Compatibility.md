# Matrice de Compatibilité des Versions

Ce document fournit une vue d'ensemble complète des versions cibles de Minecraft, environnements d'exécution, chaînes d'outils et limites de compatibilité pour **Item Clumps**.

> 📌 **Avertissement sur le Code Source du Dépôt** : La documentation de ce Wiki reflète l'**état actuel du code source dans le dépôt**, pouvant inclure des commits récents non publiés ou des fonctionnalités en cours de développement avant les publications officielles sur CurseForge et Modrinth.

---

## 🧭 Matrice de Cycle de Vie Multi-Ères

| Version Ancrée | Ère de Sortie | Tag SemVer | Version Java | Fabric Loader | Fabric API | DasikLibrary | Fournisseur GUI |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | Ère Moderne Sovereign | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (Universel) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | Ère Moderne Sovereign | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ Spécifications d'Environnement & Chaîne de Compilation

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Chemin du Projet Gradle** : `Item Clumps v26.2/Item Clumps 26.2`
* **Version de Loom** : `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper** : `8.12` / `9.x`
* **Niveau Java Cible** : Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **Bornes de Dépendances dans `fabric.mod.json`** :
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
* **Gardien de Version à l'Exécution** : `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Chemin du Projet Gradle** : `Item Clumps v26.1/Item Clumps 26.1`
* **Version de Loom** : `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper** : `8.12` / `9.x`
* **Niveau Java Cible** : Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **Bornes de Dépendances dans `fabric.mod.json`** :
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

## 🏛️ Règle « 1 Jar, 1 Version » & Structure d'Archive

Conformément à nos exigences de modularité, chaque version ciblée de Minecraft constitue un sous-projet isolé générant son propre JAR étiqueté :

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

## 🔗 Hubs de Documentation Dédiés par Version

Pour explorer les mécaniques, GameRules et guides de configuration spécifiques à une version :
* [[👉 Hub de Documentation Minecraft 26.2|fr_fr-26.2-Home]]
* [[👉 Hub de Documentation Minecraft 26.1.2|fr_fr-26.1.2-Home]]
