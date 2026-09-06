# Команды и администрирование (MC 26.1.2)

Этот документ описывает администрирование сервера, узлы разрешений, синтаксис команд и проверку политики отсутствия для **Item Clumps** в **Minecraft 26.1.2**.

---

## 📊 Информационный блок администрирования

| Свойство | Значение |
| :--- | :--- |
| **Движок команд** | Стандартные правила Minecraft (`/gamerule`) |
| **Требуемый уровень прав** | Уровень 2 (OP / Администратор / Читы в одиночной игре) |
| **Команды Brigadier** | **Нет** (согласно политике: только ванильный `/gamerule`) |
| **Сторона выполнения** | Серверная / консоль и чат встроенного сервера |

---

## 📜 Политика отсутствия и архитектурное уведомление

> 📌 **Проверка политики отсутствия**: Item Clumps намеренно исключает отдельные ветки команд Brigadier (нет команды `/itemclumps`). Все функции управления полностью интегрированы в нативную систему `GameRules` Minecraft.

---

## 🛠️ Синтаксис команд и запросы

### 1. Запрос текущих значений
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. Изменение значений
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 Связанная документация (MC 26.1.2)
* [[26.1.2 Справочник GameRules|ru_ru-26.1.2-GameRules]]
* [[26.1.2 Конфигурация и интерфейс|ru_ru-26.1.2-Configuration]]
* [[26.1.2 FAQ и диагностика|ru_ru-26.1.2-Troubleshooting-and-FAQ]]
