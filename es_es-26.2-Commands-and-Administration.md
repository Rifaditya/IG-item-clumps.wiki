# Comandos y administración (MC 26.2)

Este documento detalla la administración del servidor, nodos de permisos, sintaxis de comandos y la verificación de la Política de ausencia para **Item Clumps** en **Minecraft 26.2**.

---

## 📊 Ficha técnica de administración

| Propiedad | Valor |
| :--- | :--- |
| **Motor de comandos** | Reglas de juego nativas de Minecraft Vanilla (`/gamerule`) |
| **Nivel de permiso requerido** | Nivel 2 (OP / Administrador del servidor / Trucos activados en un jugador) |
| **Subárboles personalizados de Brigadier** | **Ninguno** (Política de ausencia verificada: depende de `/gamerule` vanilla) |
| **Lado de ejecución** | Lado del servidor / Consola y chat del servidor integrado |
| **Sincronización en vivo** | Instantánea (cero reinicios del servidor requeridos) |

---

## 📜 Política de ausencia y aviso de arquitectura

> 📌 **Verificación de política de ausencia**: Item Clumps omite intencionalmente subárboles de comandos personalizados de Brigadier (por ejemplo, sin comando raíz `/itemclumps`). Todas las funciones administrativas están integradas al 100% en el motor nativo de `GameRules` de Minecraft. Esto garantiza la máxima compatibilidad con bloques de comandos de Vanilla, plugins de permisos (LuckPerms) y paneles de servidor nativos (Pterodactyl, AMP).

---

## 🛠️ Sintaxis de comandos y consultas

Los administradores pueden ver los valores actuales o aplicar cambios utilizando la sintaxis estándar:

### 1. Consulta de valores activos
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
/gamerule item_clumps:label_min_count
```

### 2. Modificación de valores
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
/gamerule item_clumps:label_min_count <integer (-1 to max)>
```

---

## 🖥️ Pantalla gráfica de reglas de juego

En mundos de un jugador o en red local (LAN):
1. Ve a **Menú del juego** $\rightarrow$ **Editar mundo** (o **Crear nuevo mundo** $\rightarrow$ **Reglas de juego**).
2. Desplázate hacia la categoría personalizada titulada **"Item Clumps"**.
3. Activa o desactiva booleanos con casillas de verificación o introduce límites numéricos directamente en los campos de texto.

---

## 🔗 Documentación relacionada (MC 26.2)
* [[26.2 Tabla de GameRules|es_es-26.2-GameRules]]
* [[26.2 Configuración e Interfaz|es_es-26.2-Configuration]]
* [[26.2 Preguntas Frecuentes y Diagnóstico|es_es-26.2-Troubleshooting-and-FAQ]]
