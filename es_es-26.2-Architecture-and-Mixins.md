# Desglose de arquitectura y Mixins (MC 26.2)

Este documento detalla el diseño interno de paquetes, la jerarquía de clases, el desglose de objetivos Mixin, miembros shadow y puntos de inyección para **Item Clumps** en **Minecraft 26.2**.

---

## 🌳 Jerarquía de paquetes y diagrama de clases

```
net.instantgratification.item_clumps
│
├── ItemClumpsFabric.java                   [Main Entrypoint / GameRules Registration]
│
├── config/
│   ├── ItemClumpsConfig.java               [Configuration POJO / ConfigHelper Persistence]
│   ├── ModMenuIntegration.java             [ModMenuApi Provider / Safe GUI Factory]
│   └── YaclScreenHelper.java               [YetAnotherConfigLib v3 Screen Factory]
│
├── mixin/
│   ├── HopperBlockEntityMixin.java         [Hopper Drip Extraction Mixin]
│   └── ItemEntityMixin.java                [Mega-Stack Aggregation & Smart Pickup Mixin]
│
└── util/
    └── ModVersionGuard.java                [Knot ClassLoader Runtime Safety Guard]
```

---

## 🛠️ Objetivos completos de Mixin y desglose de inyecciones

### 1. `ItemEntityMixin.java`
* **Clase objetivo**: `net.minecraft.world.entity.item.ItemEntity`
* **Extensión de superclase**: `extends net.minecraft.world.entity.Entity`

| Miembro / Método | Anotación | Punto de inyección | Propósito |
| :--- | :---: | :---: | :--- |
| `getItem()` | `@Shadow` | N/A | Accede a la pila de objetos. |
| `setItem(ItemStack)` | `@Shadow` | N/A | Modifica la pila de objetos y actualiza los datos del rastreador. |
| `target` | `@Shadow` | N/A | UUID del jugador objetivo (para seguridad de lanzamiento). |
| `pickupDelay` | `@Shadow` | N/A | Ticks del temporizador de enfriamiento de recogida. |
| `age` | `@Shadow` | N/A | Ticks del temporizador de desaparición ($0\text{ a }6000$). |
| `setItem` | `@Inject` | `@At("TAIL")` | Activa la actualización de la etiqueta de nombre cuando cambia la cantidad de la pila. |
| `isMergable` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Anula la verificación de stack máximo con la GameRule `max_clump_size`. |
| `mergeWithNeighbours` | `@Redirect` | `INVOKE -> AABB.inflate(DDD)` | Expansión sin asignación de memoria del radio de búsqueda horizontal ($r \in [1, 10]$). |
| `tryToMerge` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Ejecuta cálculo de suma de 64 bits, herencia de edad más reciente y verificación de imán. |
| `playerTouch` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Despacha la absorción de inventario en lote único en pilas vanilla limpias. |

---

### 2. `HopperBlockEntityMixin.java`
* **Clase objetivo**: `net.minecraft.world.level.block.entity.HopperBlockEntity`

| Método | Anotación | Punto de inyección | Propósito |
| :--- | :---: | :---: | :--- |
| `addItem(Container, ItemEntity)` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Extrae porciones de 1 objeto de mega-grupos ($2.5\text{ objetos/s}$) a contenedores de tolva. |

---

## 📄 Configuración de Mixin (`item-clumps.mixins.json`)

```json
{
    "required": true,
    "package": "net.instantgratification.item_clumps.mixin",
    "compatibilityLevel": "JAVA_25",
    "refmap": "item-clumps-refmap.json",
    "mixins": [
        "HopperBlockEntityMixin",
        "ItemEntityMixin"
    ],
    "injectors": {
        "defaultRequire": 1
    }
}
```

---

## 🔗 Documentación relacionada (MC 26.2)
* [[26.2 Agrupación en Mega-Pilas|es_es-26.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.2 Integración con Tolvas|es_es-26.2-Hopper-and-Automation-Integration]]
* [[26.2 Configuración y Compilación Loom|es_es-26.2-Developer-Setup-and-Building]]
