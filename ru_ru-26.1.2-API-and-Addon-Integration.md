# Интеграция API и аддонов (MC 26.1.2)

Этот документ содержит сведения о точках интеграции сторонних модов, взаимодействии с API DasikLibrary и программных запросах скоплений в **Minecraft 26.1.2**.

---

## 📊 Информационный блок интеграции

| Свойство | Значение |
| :--- | :--- |
| **Архитектура API** | Нативные ванильные API `ItemEntity` и `ItemStack` |
| **Протокол хранения данных** | Прямой `ItemStack.getCount()` (`VarInt` / 32-битный Integer) |
| **API GameRule** | `DynamicGameRuleManager` (API DasikLibrary) |

---

## 🔌 Программные запросы к скоплениям для разработчиков аддонов

Поскольку Item Clumps хранит размер скопления непосредственно в стандартном объекте `ItemStack`, разработчикам аддонов не требуются специальные фасады для чтения или изменения количества:

### 1. Чтение количества предметов в скоплении
```java
// Standard ItemEntity instance
ItemEntity entity = ...;

// Native vanilla getter returns true mega-count (e.g. 5000)
int trueCount = entity.getItem().getCount();
```

### 2. Проверка возможности объединения
```java
// Queries Item Clumps customIsMergable logic
boolean canMerge = entity.isMergable();
```

### 3. Безопасное изменение количества в скоплении
```java
// When mutating item entity counts, always update the stack object:
ItemStack stack = entity.getItem().copy();
stack.setCount(newCount);
entity.setItem(stack); // Triggers custom name tag update automatically!
```

---

## 🔗 Связанная документация (MC 26.1.2)
* [[26.1.2 Архитектура и Mixin|ru_ru-26.1.2-Architecture-and-Mixins]]
* [[26.1.2 Настройка среды и сборка|ru_ru-26.1.2-Developer-Setup-and-Building]]
