# Detalhamento de Arquitetura e Mixins (MC 26.2)

Este documento detalha a estrutura interna de pacotes, hierarquia de classes, alvos de Mixin, membros shadow e pontos de injeção para o **Item Clumps** no **Minecraft 26.2**.

---

## 🌳 Hierarquia de Pacotes e Diagrama de Classes

```
net.instantgratification.item_clumps
│
├── ItemClumpsFabric.java                   [Main Entrypoint / GameRules Registration]
│
├── config/
│   ├── ItemClumpsConfig.java               [Configuration POJO / ConfigHelper Persistence]
│   ├── ModMenuIntegration.java             [ModMenuApi Provider / Safe GUI Factory]
│   └── YaclScreenHelper.java               [YetAnotherConfigLib v3 Screen Factory]
│
├── mixin/
│   ├── HopperBlockEntityMixin.java         [Hopper Drip Extraction Mixin]
│   └── ItemEntityMixin.java                [Mega-Stack Aggregation & Smart Pickup Mixin]
│
└── util/
    └── ModVersionGuard.java                [Knot ClassLoader Runtime Safety Guard]
```

---

## 🛠️ Alvos Completos de Mixin e Detalhamento de Injeções

### 1. `ItemEntityMixin.java`
* **Classe Alvo**: `net.minecraft.world.entity.item.ItemEntity`
* **Extensão de Superclasse**: `extends net.minecraft.world.entity.Entity`

| Membro / Método | Anotação | Ponto de Injeção | Finalidade |
| :--- | :---: | :---: | :--- |
| `getItem()` | `@Shadow` | N/D | Acessa a pilha de itens. |
| `setItem(ItemStack)` | `@Shadow` | N/D | Altera a pilha de itens e atualiza os dados do rastreador. |
| `target` | `@Shadow` | N/D | UUID do jogador alvo (para segurança de arremesso). |
| `pickupDelay` | `@Shadow` | N/D | Ticks do temporizador de atraso de coleta. |
| `age` | `@Shadow` | N/D | Ticks do temporizador de idade de despawn ($0\text{ a }6000$). |
| `setItem` | `@Inject` | `@At("TAIL")` | Aciona a atualização da etiqueta quando a quantidade muda. |
| `isMergable` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Substitui verificação de pilha máxima pela GameRule `max_clump_size`. |
| `mergeWithNeighbours` | `@Redirect` | `INVOKE -> AABB.inflate(DDD)` | Expansão sem alocação de memória do raio de busca horizontal ($r \in [1, 10]$). |
| `tryToMerge` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Executa cálculo de soma de 64 bits, herança de idade e verificação de ímã. |
| `playerTouch` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Despacha entrada no inventário em lote único em pilhas vanilla limpas. |

---

### 2. `HopperBlockEntityMixin.java`
* **Classe Alvo**: `net.minecraft.world.level.block.entity.HopperBlockEntity`

| Método | Anotação | Ponto de Injeção | Finalidade |
| :--- | :---: | :---: | :--- |
| `addItem(Container, ItemEntity)` | `@Inject` | `@At("HEAD")`, `cancellable = true` | Extrai fatias de 1 item de mega-agrupamentos ($2.5\text{ itens/s}$) para funis. |

---

## 📄 Configuração de Mixin (`item-clumps.mixins.json`)

```json
{
    "required": true,
    "package": "net.instantgratification.item_clumps.mixin",
    "compatibilityLevel": "JAVA_25",
    "refmap": "item-clumps-refmap.json",
    "mixins": [
        "HopperBlockEntityMixin",
        "ItemEntityMixin"
    ],
    "injectors": {
        "defaultRequire": 1
    }
}
```

---

## 🔗 Documentação Relacionada (MC 26.2)
* [[26.2 Agrupamento em Mega-Pilhas|pt_br-26.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.2 Integração com Funis|pt_br-26.2-Hopper-and-Automation-Integration]]
* [[26.2 Configuração & Compilação Loom|pt_br-26.2-Developer-Setup-and-Building]]
