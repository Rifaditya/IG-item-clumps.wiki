# Solución de problemas y preguntas frecuentes (MC 26.2)

Este documento aborda preguntas frecuentes, situaciones comunes de resolución de problemas y diagnósticos de rendimiento para **Item Clumps** en **Minecraft 26.2**.

---

## ❓ Preguntas frecuentes

### P1: ¿Los jugadores que se conectan a mi servidor necesitan instalar este mod?
**No.** Item Clumps es **100% solo del lado del servidor**. Los clientes de Minecraft Vanilla sin modificar pueden conectarse sin necesidad de mods ni paquetes de recursos adicionales. Las etiquetas flotantes se renderizan de forma nativa utilizando las etiquetas de nombre de entidades de Vanilla.

---

### P2: ¿Por qué mis objetos no se acumulan hasta 9,999 dentro de mi cofre o inventario?
**Esto es intencional.** Item Clumps está diseñado estrictamente como un mod de optimización de rendimiento de entidades en el suelo. Evita intencionalmente modificar el inventario del jugador o los límites de apilamiento en contenedores para asegurar cero contaminación de inventario, cero errores de crafteo y 100% de compatibilidad con las mecánicas vanilla.

---

### P3: ¿Las granjas de monstruos de alto rendimiento causarán la desaparición de objetos?
**No.** Item Clumps implementa la **Herencia de la edad más reciente** ($\min(\text{age}_A, \text{age}_B)$). Cada vez que un nuevo objeto caído se fusiona con un mega-grupo existente, el temporizador de desaparición de todo el grupo se reinicia a `0`. Mientras tu granja produzca objetos activamente, tus objetos nunca desaparecerán.

---

### P4: ¿Cuándo desaparecen los grupos inactivos?
Una vez que la granja deja de producir y un grupo permanece inactivo sin que nuevos objetos se fusionen en él, el temporizador estándar de desaparición de 5 minutos de Vanilla ($6,000\text{ ticks} = 300\text{s}$) realiza la cuenta regresiva normal y elimina el grupo para prevenir el sobrepeso del archivo guardado del mundo a largo plazo.

---

### P5: ¿Cómo oculto las etiquetas de recuento flotantes?
Ejecuta el siguiente comando en el juego:
```text
/gamerule item_clumps:render_labels false
```

---

### P6: ¿Puedo cambiar la distancia necesaria para que los objetos se fusionen?
¡Sí! Utiliza la GameRule `item_clumps:merge_radius` (rango válido de $1\text{ a }10\text{ bloques}$):
```text
/gamerule item_clumps:merge_radius 3
```

---

## 🛠️ Matriz de diagnóstico

| Problema | Causa raíz | Solución |
| :--- | :--- | :--- |
| **Objetos no se agrupan** | `item_clumps:enable_clumping` está en `false` | Ejecuta `/gamerule item_clumps:enable_clumping true` |
| **Etiquetas no visibles** | Cantidad del grupo inferior al stack máximo o `label_min_count` | Ajusta `/gamerule item_clumps:label_min_count -1` |
| **Tolva no extrae** | Contenedor de la tolva lleno | Libera espacio en el inventario de la tolva |
| **Objetos no se fusionan en vuelo** | El mod Magnet está atrayendo objetos | Comportamiento esperado para evitar saltos en la trayectoria visual |

---

## 🔗 Documentación relacionada (MC 26.2)
* [[26.2 Tabla de GameRules|es_es-26.2-GameRules]]
* [[26.2 Temporizador de Desaparición y Edad|es_es-26.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.2 Configuración e Interfaz|es_es-26.2-Configuration]]
