# Item Clumps Wiki

🌐 **Languages**: [[🇺🇸 English|es_es-Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

---


Bienvenido a la documentación técnica y de juego oficial de **Item Clumps** (Colección Instant Gratification), desarrollada por **Dasik (Rifaditya)**.

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes aún no publicadas o características en desarrollo antes de las compilaciones públicas en CurseForge y Modrinth.

---

## 🧭 Portal de conmutación multiversión

Item Clumps está diseñado en versiones de lanzamiento dedicadas de Minecraft. Selecciona tu versión de destino a continuación para ingresar a su documentación dedicada y aislada:

| Versión de Minecraft | Era de lanzamiento | Compilación soportada | Nivel de Java | Cadena Loom | Entrada de Wiki |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Minecraft 26.2** | Era Soberana Moderna | `1.0.23+26.2` | Java 25 | Loom 1.15.2 | [[👉 Entrar a la Wiki de MC 26.2|es_es-26.2-Home]] |
| **Minecraft 26.1.2** | Era Soberana Moderna | `1.0.4+26.1.2` | Java 25 | Loom 1.15.2 | [[👉 Entrar a la Wiki de MC 26.1.2|es_es-26.1.2-Home]] |

---

## ⚡ Filosofía central y arquitectura

Item Clumps pertenece a la línea de diseño **Instant Gratification (IG)**. Su mandato exclusivo es **"Rendimiento Primero. Cero Fricción."**

```
+-------------------------------------------------------------------------+
|                       VANILLA ITEM BEHAVIOR                             |
|  6,400 Cobblestone dropped = 100 Item Entities = Severe Server/FPS Lag  |
+-------------------------------------------------------------------------+
                                     │
                                     ▼ (Item Clumps Transformation)
+-------------------------------------------------------------------------+
|                         ITEM CLUMPS BEHAVIOR                            |
|  6,400 Cobblestone dropped = 1 Mega-Stack Entity = 0 Entity Lag         |
|  - Floating Label: "Cobblestone x6400" (Vanilla Name Tag rendering)    |
|  - Smart Pickup: Feeds into player inventory in standard 64x stacks     |
|  - Hopper Drip: Transfers 1 item per 8 ticks (Vanilla automation parity)|
+-------------------------------------------------------------------------+
```

### Pilares arquitectónicos clave
1. **Agregación agresiva de mega-stacks**: Se eliminan los límites fijos de 64 objetos en el suelo. Miles de objetos caídos se condensan en entidades individuales, eliminando la sobrecarga de ticks y renderizado de entidades.
2. **Arquitectura exclusiva del servidor**: Opera al 100% en el servidor lógico. Totalmente compatible con clientes Vanilla sin modificar y no requiere instalaciones de mods en el cliente.
3. **Distribución inteligente de inventario**: Cuando los jugadores caminan sobre grupos, los objetos se transfieren de forma segura al inventario del jugador en tamaños de pila limpios y estándar (ej. 64) con **cero contaminación de etiquetas o NBT personalizados**.
4. **Paridad de automatización y tolvas**: Las tolvas extraen objetos de mega-grupos a las velocidades de transferencia estándar de Vanilla ($2.5\text{ objetos/s}$ / $1\text{ objeto cada } 8\text{ ticks}$), evitando desequilibrios en sistemas automáticos.
5. **Protección de desaparición por edad más reciente**: Las entidades agrupadas heredan la edad del objeto más nuevo ($\min(\text{age}_A, \text{age}_B)$), lo que previene la pérdida prematura de objetos en granjas activas.
6. **Compatibilidad entre mods**: Totalmente integrado con el mod **Magnet** y **Stack Size Adjuster**.

---

## 📚 Navegación global y recursos

* [[Matriz de Compatibilidad de Versiones|es_es-Version-Compatibility]]
* [[Centro de documentación de MC 26.2|es_es-26.2-Home]]
* [[Centro de documentación de MC 26.1.2|es_es-26.1.2-Home]]
* [Página de la plataforma CurseForge](https://curseforge.com/minecraft/mc-mods/item-clumps)
* [Página de la plataforma Modrinth](https://modrinth.com/mod/item-clumps)
* [Repositorio de código fuente en GitHub](https://github.com/Rifaditya/IG-item-clumps)
