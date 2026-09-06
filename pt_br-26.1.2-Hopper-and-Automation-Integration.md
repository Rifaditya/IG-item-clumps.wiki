# Integração com Funis e Automação (MC 26.1.2)

Este documento detalha a mecânica de extração por funil, paridade de taxa de transferência, estabilidade de separadores de redstone e integração com recipientes do **Item Clumps** para **Minecraft 26.1.2**.

---

## 📊 Ficha Técnica do Recurso

| Propriedade | Especificação |
| :--- | :--- |
| **Nome do Sistema** | Motor de Extração por Gotejamento em Funis |
| **Classe Alvo** | `net.minecraft.world.level.block.entity.HopperBlockEntity` |
| **Método de Extração** | `HopperBlockEntity.addItem(Container, ItemEntity)` |
| **Taxa de Extração** | $1\text{ item a cada } 8\text{ ticks}$ ($2.5\text{ itens/segundo}$) |
| **Estratégia de Fatia de Item** | `baseItem.setCount(1)` |
| **Compatibilidade com Automação** | 100% compatível com separadores e filtros de itens de Redstone Vanilla |

---

## ⚙️ A Arquitetura de Extração por Gotejamento para Automação

No Minecraft Vanilla, os funis extraem instâncias inteiras de `ItemEntity` se o tamanho da pilha for $\le 64$ e o funil tiver espaço adequado. Se um mod permitisse cegamente que um funil absorvesse um mega-agrupamento com $5.000$ itens, isso transbordaria o funil instantaneamente ou apagaria milhares de itens.

O Item Clumps intercepta `HopperBlockEntity.addItem` para aplicar a **Extração por Gotejamento**:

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

## 💻 Implementação do Código-Fonte Java Real

De `HopperBlockEntityMixin.java` no Minecraft 26.1.2:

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

## 🔗 Documentação Relacionada (MC 26.1.2)
* [[26.1.2 Agrupamento em Mega-Pilhas|pt_br-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 Tempo de Desaparecimento & Idade|pt_br-26.1.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.1.2 Arquitetura & Mixins|pt_br-26.1.2-Architecture-and-Mixins]]
