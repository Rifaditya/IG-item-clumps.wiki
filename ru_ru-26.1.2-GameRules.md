# Справочник игровых правил GameRules (MC 26.1.2)

В этом документе приведен полный справочник по всем правилам GameRules, зарегистрированным модом **Item Clumps** в **Minecraft 26.1.2**.

---

## 📊 Информационный блок категории GameRules

| Свойство | Значение |
| :--- | :--- |
| **Идентификатор категории** | `item_clumps:item_clumps` |
| **Локализованное название** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Метод регистрации** | `DynamicGameRuleManager.registerCategory(...)` (API DasikLibrary) |
| **Сохранение в мире** | Сохраняется в `level.dat` (`GameRules` CompoundTag) |

---

## 📋 Полная справочная таблица GameRules

| Идентификатор GameRule | Тип | По умолчанию | Допустимый диапазон | Описание и эффект |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Boolean | `true` | `true` / `false` | Главный переключатель. При `true` предметы на земле объединяются сверх лимита стака. |
| `item_clumps:max_clump_size` | Integer | `9999` | от `64` до `2147483647` | Максимальное число предметов в одной сущности на земле. |
| `item_clumps:render_labels` | Boolean | `true` | `true` / `false` | При `true` над мега-стаками отображается парящая бирка с числом (напр. `Камень x500`). |
| `item_clumps:merge_radius` | Integer | `1` | от `1` до `10` | Горизонтальный радиус поиска одинаковых предметов для объединения (в блоках). |

---

## 💻 Примеры управления через внутриигровой чат

### 1. Настройка радиуса поиска для объединения
```text
/gamerule item_clumps:merge_radius 3
```

### 2. Установка вместимости скопления
```text
/gamerule item_clumps:max_clump_size 50000
```

### 3. Переключение парящих меток количества
```text
/gamerule item_clumps:render_labels false
```

---

## 🔗 Связанная документация (MC 26.1.2)
* [[26.1.2 Команды и администрирование|ru_ru-26.1.2-Commands-and-Administration]]
* [[26.1.2 Конфигурация и интерфейс|ru_ru-26.1.2-Configuration]]
* [[26.1.2 Механика мега-стаков|ru_ru-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
