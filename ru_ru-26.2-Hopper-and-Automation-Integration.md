# Интеграция с воронками и автоматизацией (MC 26.2)

Этот документ описывает механику извлечения воронками, соответствие скорости передачи, стабильность сортировщиков и работу с контейнерами в **Minecraft 26.2**.

---

## 📊 Информационный блок функции

| Свойство | Спецификация |
| :--- | :--- |
| **Имя системы** | Движок капельного извлечения в воронки |
| **Целевой класс** | `net.minecraft.world.level.block.entity.HopperBlockEntity` |
| **Метод извлечения** | `HopperBlockEntity.addItem(Container, ItemEntity)` |
| **Скорость извлечения** | $1\text{ предмет за } 8\text{ тиков}$ ($2.5\text{ предм/с}$) |
| **Стратегия уменьшения** | `originalStack.shrink(1)` с обновлением метаданных через `entity.setItem()` |
| **Совместимость с автоматизацией** | 100% совместимость с ванильными сортировщиками и фильтрами |

---

## ⚙️ Архитектура капельного извлечения в автоматизации

В ванильном Minecraft воронки втягивают сущность целиком, если размер стака $\le 64$ и в воронке есть место. Если бы воронка попыталась поглотить скопление из $5\,000$ предметов, это переполнило бы воронку или уничтожило тысячи предметов.

Item Clumps перехватывает метод `HopperBlockEntity.addItem`, обеспечивая **капельное извлечение**:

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
      │  baseItem = stack.copy(1) │     │ (Standard 1-item / stack) │
      └─────────────┬─────────────┘     └───────────────────────────┘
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

## ⏱️ Скорость передачи и соответствие редстоун-сортировщикам

Ванильные воронки в Minecraft имеют перезарядку в 8 тиков ($0.4\text{ с}$):

$$\text{Hopper Transfer Rate} = \frac{1\text{ item}}{8\text{ ticks}} = \frac{20\text{ ticks/s}}{8\text{ ticks}} = 2.5\text{ items/second}$$

Благодаря тому, что Item Clumps извлекает ровно по $1$ предмету за такт:
* **Стандартные сортировщики**: Воронки-фильтры (со схемой 41-1-1-1-1) опустошают скопления с точной штатной скоростью, не сбивая сигнал компаратора и не ломая соседние редстоун-цепи.
* **Сортировщики на водных потоках**: Большие скопления, плывущие над воронками, постепенно опустошаются без заторов и лишних коллизий сущностей.
* **Загрузочная вагонетка**: Забирает предметы из скоплений со стандартной скоростью вагонетки ($1$ предмет за $1$ тик = $20$ предм/с).

---

## 💻 Исходный код реализации на Java

Из `HopperBlockEntityMixin.java` в Minecraft 26.2:

```java
@Inject(method = "addItem(Lnet/minecraft/world/Container;Lnet/minecraft/world/entity/item/ItemEntity;)Z", at = @At("HEAD"), cancellable = true)
private static void item_clumps$customHopperExtract(Container container, ItemEntity entity, CallbackInfoReturnable<Boolean> cir) {
    ItemStack itemStack = entity.getItem();
    int count = itemStack.getCount();
    if (count > 1) {
        // Entity is a clump. Extract exactly 1 item slice.
        ItemStack baseItem = itemStack.copyWithCount(1);
        
        ItemStack result = HopperBlockEntity.addItem(null, container, baseItem, null);
        if (result.isEmpty()) {
            // Hopper successfully absorbed the 1 item. Shrink entity stack.
            ItemStack originalStack = entity.getItem().copy();
            originalStack.shrink(1);
            entity.setItem(originalStack); // Updates standard item tracker and custom name
            cir.setReturnValue(true);
        } else {
            // Hopper was full or couldn't accept item
            cir.setReturnValue(false);
        }
    }
}
```

---

## 🔗 Связанная документация (MC 26.2)
* [[26.2 Механика мега-стаков|ru_ru-26.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.2 Таймер исчезновения и возраст|ru_ru-26.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.2 Архитектура и Mixin|ru_ru-26.2-Architecture-and-Mixins]]
