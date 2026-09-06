# Coleta Inteligente e Distribuição no Inventário (MC 26.1.2)

Este documento detalha a entrada iterativa no inventário em lotes, simulação de capacidade, criação de pilhas vanilla e arquitetura com zero poluição de NBT do **Item Clumps** para **Minecraft 26.1.2**.

---

## 📊 Ficha Técnica do Recurso

| Propriedade | Especificação |
| :--- | :--- |
| **Nome do Sistema** | Despachante de Inventário em Lotes |
| **Classe Alvo** | `net.minecraft.world.entity.item.ItemEntity` |
| **Limites de Inventário** | Conformidade rígida com vanilla ($64\text{ para itens comuns}$, $16\text{ para pérolas/ovos}$) |
| **Limpeza de Dados** | $100\%\text{ ItemStacks Vanilla Puros}$ (Zero poluição de tags ou NBT) |
| **Loop de Coleta** | Iteração em lotes (`Math.min(count, maxStack)`) |
| **Rastreamento de Estatísticas** | Dispara o `Stats.ITEM_PICKED_UP.get(item)` vanilla |

---

## 🎒 Arquitetura de Loop de Coleta em Lotes

No Minecraft 26.1.2, o Item Clumps insere mega-agrupamentos no inventário do jogador usando um loop while em lotes que divide grandes quantidades em pilhas seguras do tamanho vanilla (ex.: 64 por vez):

```
                ┌──────────────────────────────────────────────┐
                │ Player Collides with Ground Clump (e.g. 500x)│
                └──────────────────────┬───────────────────────┘
                                       │
                                       ▼
                ┌──────────────────────────────────────────────┐
                │        Pickup Validity & Target Check        │
                │     - pickupDelay == 0?                      │
                │     - target == null || target == player?    │
                └──────────────────────┬───────────────────────┘
                                       │ (Pass)
                                       ▼
                ┌──────────────────────────────────────────────┐
                │         Iterative Chunked Loop               │
                │  toTake = Math.min(count, maxStackSize)      │
                │  player.getInventory().add(chunk)            │
                └──────────────────────┬───────────────────────┘
                                       │
                     ┌─────────────────┴─────────────────┐
                     │                                   │
              Inventory Has Space                Inventory Becomes Full
                     │                                   │
                     ▼                                   ▼
        ┌─────────────────────────┐         ┌─────────────────────────┐
        │  Entire Clump Absorbed  │         │     Partial Pickup      │
        │ - 500 items transferred │         │ - Transferred what fits │
        │ - Clump entity removed  │         │ - Remaining items stay  │
        │ - Sound & particles play│         │   in ground clump       │
        └─────────────────────────┘         └─────────────────────────┘
```

---

## 💻 Implementação do Código-Fonte Java Real

De `ItemEntityMixin.java` no Minecraft 26.1.2:

```java
@Inject(method = "playerTouch", at = @At("HEAD"), cancellable = true)
private void item_clumps$smartPickup(Player player, CallbackInfo ci) {
    if (!DynamicGameRuleManager.getBoolean(this.level(), ItemClumpsFabric.ENABLE_CLUMPING) || 
        this.level().isClientSide()) return;

    int count = this.getItem().getCount();
    if (count <= 1) return; // Allow vanilla to handle normal 1-count items

    ItemStack baseItem = this.getItem().copy();
    baseItem.setCount(1); // Ensure base count is 1 for simulation

    if (this.pickupDelay == 0 && (this.target == null || this.target.equals(player.getUUID()))) {
        int originalCount = count;
        int maxStack = baseItem.getMaxStackSize();
        
        while (count > 0) {
            int toTake = Math.min(count, maxStack);
            ItemStack chunk = baseItem.copy();
            chunk.setCount(toTake);

            player.getInventory().add(chunk);
            int added = toTake - chunk.getCount();

            if (added > 0) {
                count -= added;
                player.take(this, added);
                player.awardStat(net.minecraft.stats.Stats.ITEM_PICKED_UP.get(baseItem.getItem()), added);
            }

            if (!chunk.isEmpty()) {
                // Player inventory is full
                break;
            }
        }

        if (count != originalCount) {
            ItemStack stack = this.getItem();
            stack.setCount(count);
            this.setItem(stack);
            if (count <= 0) {
                player.onItemPickup((ItemEntity) (Object) this);
            }
        }
        ci.cancel(); // Prevent vanilla pickup interference
    }
}
```

---

## 🔗 Documentação Relacionada (MC 26.1.2)
* [[26.1.2 Agrupamento em Mega-Pilhas|pt_br-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 Integração com Funis|pt_br-26.1.2-Hopper-and-Automation-Integration]]
* [[26.1.2 Arquitetura & Mixins|pt_br-26.1.2-Architecture-and-Mixins]]
