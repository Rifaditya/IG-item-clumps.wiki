# Centro de documentación de Minecraft 26.1.2

Bienvenido al conjunto de documentación dedicado para **Item Clumps** en **Minecraft 26.1.2** (`1.0.4+26.1.2`), diseñado por **Dasik (Rifaditya)**.

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes aún no publicadas o características en desarrollo antes de las compilaciones públicas en CurseForge y Modrinth.

---

## 📊 Ficha técnica de versión

| Propiedad | Valor |
| :--- | :--- |
| **Versión de juego objetivo** | Minecraft `26.1.2` (`>=26.1.2`) |
| **Versión del mod** | `1.0.4+26.1.2` |
| **ID del mod** | `item_clumps` |
| **Línea de lanzamiento** | Instant Gratification (IG) |
| **Entorno** | Solo servidor (`environment: *`) |
| **Requisito de Java** | Java 25+ (`release = 25`) |
| **Dependencias requeridas** | `fabricloader >=0.19.1`, `fabric-api >=0.145.4+26.1.2`, `dasik-library >=1.6.9+build.22` |
| **Proveedores GUI opcionales** | `cloth-config *` (Cloth Config v2), `modmenu *` |
| **Ruta de configuración** | `config/item-clumps.json` |

---

## ⚡ Navegación rápida por características (MC 26.1.2)

Explora los sistemas técnicos y de juego completos en la versión 26.1.2:

### 🎮 Jugabilidad y mecánicas
* [[26.1.2 Agrupación en Mega-Pilas|es_es-26.1.2-Clumping-Mechanics-and-Mega-Stacks]] — Agregación de objetos en el suelo, expansión de cuadro delimitador y matemáticas de fusión.
* [[26.1.2 Recogida Inteligente|es_es-26.1.2-Smart-Pickup-and-Inventory-Distribution]] — Recogida iterativa por fragmentos en inventario, simulación de capacidad y creación de pilas limpias vanilla.
* [[26.1.2 Integración con Tolvas|es_es-26.1.2-Hopper-and-Automation-Integration]] — Extracción por goteo de 1 objeto ($2.5\text{ objetos/s}$) preservando tiempos de automatización vanilla.
* [[26.1.2 Temporizador de Desaparición y Edad|es_es-26.1.2-Despawn-Timer-and-Age-Inheritance]] — Herencia de edad más reciente ($\min(\text{age}_A, \text{age}_B)$) protegiendo granjas de alta producción.
* [[26.1.2 Etiquetas Holográficas|es_es-26.1.2-Holographic-Labels]] — Renderizado de etiquetas personalizadas vanilla y formateo de recuento.

### ⚙️ Administración y configuración
* [[26.1.2 Tabla de GameRules|es_es-26.1.2-GameRules]] — Tabla de referencia completa de las 4 GameRules con espacio de nombres, valores por defecto, límites y títulos localizados.
* [[26.1.2 Comandos y Administración|es_es-26.1.2-Commands-and-Administration]] — Administración mediante comandos `/gamerule` estándar e interfaz de usuario de Reglas de Juego (verificación de política de ausencia).
* [[26.1.2 Progresos y Estadísticas|es_es-26.1.2-Advancements]] — Seguimiento de estadísticas nativo de Minecraft mediante `Stats.ITEM_PICKED_UP` (verificación de política de ausencia).
* [[26.1.2 Configuración e Interfaz|es_es-26.1.2-Configuration]] — Esquema JSON, integración de interfaz gráfica Cloth Config v2 y valores por defecto para mundos nuevos.

### 💻 Desarrollo e ingeniería
* [[26.1.2 Arquitectura y Mixins|es_es-26.1.2-Architecture-and-Mixins]] — Jerarquía de paquetes, objetivos de Mixin (`ItemEntityMixin`, `HopperBlockEntityMixin`) y puntos de inyección.
* [[26.1.2 Configuración y Compilación Loom|es_es-26.1.2-Developer-Setup-and-Building]] — Configuración de JDK 25, comandos de compilación Loom Gradle (`./gradlew build --no-daemon`) y publicación en Maven local.
* [[26.1.2 API e Integración de Addons|es_es-26.1.2-API-and-Addon-Integration]] — Patrones de extensión e integración de API de DasikLibrary.
* [[26.1.2 Preguntas Frecuentes y Diagnóstico|es_es-26.1.2-Troubleshooting-and-FAQ]] — Pasos de diagnóstico, preguntas frecuentes sobre desaparición y pruebas de rendimiento.

---

## 🧭 Volver al portal central
* [[🏠 Volver al portal central|es_es-Home]]
* [[📋 Ver matriz de versiones multiera|es_es-Version-Compatibility]]
