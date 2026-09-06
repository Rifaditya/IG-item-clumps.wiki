# Умный подбор и распределение по инвентарю (MC 26.1.2)

Этот документ описывает порционный подбор в инвентарь, симуляцию вместимости, создание ванильных стаков и предотвращение засорения NBT в **Minecraft 26.1.2**.

---

## 📊 Информационный блок функции

| Свойство | Спецификация |
| :--- | :--- |
| **Имя системы** | Диспетчер порционного перемещения в инвентарь |
| **Целевой класс** | `net.minecraft.world.entity.item.ItemEntity` |
| **Лимиты инвентаря** | Строгое соответствие ванильным лимитам ($64$ для обычных, $16$ для жемчуга/яиц) |
| **Чистота данных** | $100\%\text{ чистые ванильные стаки}$ (без загрязнения NBT и тегами) |
| **Цикл подбора** | Порционная итерация (`Math.min(count, maxStack)`) |
| **Учет статистики** | Вызывает ванильный `Stats.ITEM_PICKED_UP.get(item)` |

---

## 🎒 Архитектура порционного цикла подбора

В Minecraft 26.1.2 Item Clumps передает предметы в инвентарь игрока порционным циклом while, деля большие объемы на безопасные ванильные стаки (например, по 64 за раз):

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

## 💻 Исходный код реализации на Java

Из `ItemEntityMixin.java` в Minecraft 26.1.2:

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

## 🔗 Связанная документация (MC 26.1.2)
* [[26.1.2 Механика мега-стаков|ru_ru-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 Интеграция с воронками|ru_ru-26.1.2-Hopper-and-Automation-Integration]]
* [[26.1.2 Архитектура и Mixin|ru_ru-26.1.2-Architecture-and-Mixins]]
