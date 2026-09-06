# Integración con tolvas y automatización (MC 26.1.2)

Este documento detalla las mecánicas de extracción de tolvas, paridad de tasa de transferencia, estabilidad de clasificadores de redstone e integración con contenedores de **Item Clumps** para **Minecraft 26.1.2**.

---

## 📊 Ficha técnica de características

| Propiedad | Especificación |
| :--- | :--- |
| **Nombre del sistema** | Motor de extracción por goteo de tolva |
| **Clase objetivo** | `net.minecraft.world.level.block.entity.HopperBlockEntity` |
| **Método de extracción** | `HopperBlockEntity.addItem(Container, ItemEntity)` |
| **Tasa de extracción** | $1\text{ objeto cada } 8\text{ ticks}$ ($2.5\text{ objetos/segundo}$) |
| **Estrategia de corte de objetos** | `baseItem.setCount(1)` |
| **Compatibilidad de automatización** | 100% compatible con clasificadores y filtros de objetos Redstone Vanilla |

---

## ⚙️ Arquitectura de extracción por goteo para automatización

En Minecraft Vanilla, las tolvas extraen instancias completas de `ItemEntity` si el tamaño de su pila es $\le 64$ y la tolva tiene espacio adecuado. Si un mod permitiera ciegamente que una tolva absorbiera un mega-grupo con $5,000$ objetos, desbordaría al instante la tolva o borraría miles de objetos.

Item Clumps intercepta `HopperBlockEntity.addItem` para aplicar la **Extracción por goteo**:

```
                       ┌────────────────────────────┐
                       │     Hopper Tick Cycle      │
                       │     (Every 8 Game Ticks)   │
                       └─────────────┬──────────────┘
                                     │
                                     ▼
                       ┌────────────────────────────┐
                       │  Is Item Entity Count > 1? │
                       └─────────────┬──────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                    │ (Yes)                           │ (No)
                    ▼                                 ▼
      ┌───────────────────────────┐     ┌───────────────────────────┐
      │ Clone Single Item Slice   │     │ Native Vanilla Extraction │
      │  baseItem = stack.copy()  │     │ (Standard 1-item / stack) │
      │  baseItem.setCount(1)     │     └───────────────────────────┘
      └─────────────┬─────────────┘
                    │
                    ▼
      ┌───────────────────────────┐
      │  Try Insert Into Hopper   │
      │ HopperBlockEntity.addItem │
      └─────────────┬─────────────┘
                    │
           ┌────────┴────────┐
           │                 │
      (Success)           (Failed / Full)
           │                 │
           ▼                 ▼
 ┌───────────────────┐ ┌───────────────┐
 │ Shrink Ground     │ │ Abort Transfer│
 │ Clump by 1;       │ │ Entity Retains│
 │ Refresh Name Tag. │ │ Full Count.   │
 └───────────────────┘ └───────────────┘
```

---

## 💻 Implementación del código fuente Java real

De `HopperBlockEntityMixin.java` en Minecraft 26.1.2:

```java
@Inject(method = "addItem(Lnet/minecraft/world/Container;Lnet/minecraft/world/entity/item/ItemEntity;)Z", at = @At("HEAD"), cancellable = true)
private static void item_clumps$customHopperExtract(Container container, ItemEntity entity, CallbackInfoReturnable<Boolean> cir) {
    ItemStack itemStack = entity.getItem();
    int count = itemStack.getCount();
    if (count > 1) {
        // Entity is a clump. Extract exactly 1 item.
        ItemStack baseItem = itemStack.copy();
        baseItem.setCount(1);
        
        ItemStack result = HopperBlockEntity.addItem(null, container, baseItem, null);
        if (result.isEmpty()) {
            // Hopper successfully absorbed the 1 item. Shrink entity stack.
            ItemStack originalStack = entity.getItem();
            originalStack.shrink(1);
            entity.setItem(originalStack); // Updates standard item tracker and custom name
            cir.setReturnValue(true);
        } else {
            // Hopper was full or couldn't take it
            cir.setReturnValue(false);
        }
    }
}
```

---

## 🔗 Documentación relacionada (MC 26.1.2)
* [[26.1.2 Agrupación en Mega-Pilas|es_es-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 Temporizador de Desaparición y Edad|es_es-26.1.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.1.2 Arquitectura y Mixins|es_es-26.1.2-Architecture-and-Mixins]]
