# Referencia de GameRules con espacio de nombres (MC 26.1.2)

Este documento proporciona una referencia completa de todas las GameRules registradas con espacio de nombres por **Item Clumps** en **Minecraft 26.1.2**.

---

## 📊 Ficha técnica de categoría GameRules

| Propiedad | Valor |
| :--- | :--- |
| **Identificador de categoría** | `item_clumps:item_clumps` |
| **Título localizado** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Método de registro** | `DynamicGameRuleManager.registerCategory(...)` (API de DasikLibrary) |
| **Persistencia en ejecución** | Guardado por mundo en `level.dat` (CompoundTag de `GameRules`) |

---

## 📋 Tabla de referencia completa de GameRules

| Identificador GameRule | Tipo | Predeterminado | Límites válidos | Descripción y efecto en juego |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Booleano | `true` | `true` / `false` | Alternador maestro. Si es `true`, los objetos en el suelo se fusionan más allá de los límites normales de apilamiento. |
| `item_clumps:max_clump_size` | Entero | `9999` | `64` a `2147483647` | Cantidad total máxima de objetos en una sola entidad en el suelo. |
| `item_clumps:render_labels` | Booleano | `true` | `true` / `false` | Si es `true`, muestra una etiqueta flotante con la cantidad (ej. `Piedra x500`) sobre los mega-stacks. |
| `item_clumps:merge_radius` | Entero | `1` | `1` a `10` | Radio de búsqueda horizontal en bloques para encontrar objetos idénticos y fusionarlos. |

---

## 💻 Ejemplos de administración por chat en el juego

### 1. Ajuste del radio de búsqueda para fusión
```text
/gamerule item_clumps:merge_radius 3
```

### 2. Configuración de capacidad del grupo
```text
/gamerule item_clumps:max_clump_size 50000
```

### 3. Alternar etiquetas flotantes de recuento
```text
/gamerule item_clumps:render_labels false
```

---

## 🔗 Documentación relacionada (MC 26.1.2)
* [[26.1.2 Comandos y Administración|es_es-26.1.2-Commands-and-Administration]]
* [[26.1.2 Configuración e Interfaz|es_es-26.1.2-Configuration]]
* [[26.1.2 Agrupación en Mega-Pilas|es_es-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
