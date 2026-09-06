# Referência de GameRules com Namespace (MC 26.2)

Este documento fornece uma referência completa de todas as GameRules com namespace registradas pelo **Item Clumps** no **Minecraft 26.2**.

---

## 📊 Ficha Técnica da Categoria de GameRules

| Propriedade | Valor |
| :--- | :--- |
| **Identificador da Categoria** | `item_clumps:item_clumps` |
| **Título Localizado** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Método de Registro** | `DynamicGameRuleManager.registerCategory(...)` (API da DasikLibrary) |
| **Persistência em Execução** | Salvo por mundo em `level.dat` (CompoundTag de `GameRules`) |
| **Autoridade de Rede** | Autoridade do lado do servidor (avaliado dinamicamente em ticks do servidor) |

---

## 📋 Tabela Completa de Referência de GameRules

| Identificador GameRule | Tipo | Padrão | Limites Válidos | Descrição e Efeito no Jogo |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Booleano | `true` | `true` / `false` | Alternador principal. Quando `true`, itens no chão se fundem além dos limites. Quando `false`, volta à fusão vanilla de 64 itens. |
| `item_clumps:max_clump_size` | Inteiro | `9999` | `64` a `2147483647` | Quantidade máxima total de itens em uma única entidade. *(Nota: Suprimido se o `stack-size-adjuster` estiver instalado)*. |
| `item_clumps:render_labels` | Booleano | `true` | `true` / `false` | Quando `true`, exibe uma etiqueta flutuante de quantidade (ex.: `Pedra x500`) sobre as mega-pilhas. |
| `item_clumps:merge_radius` | Inteiro | `1` | `1` a `10` | Raio horizontal de busca em blocos para encontrar itens idênticos e fundi-los. |
| `item_clumps:label_min_count` | Inteiro | `-1` | `-1` a `2147483647` | Quantidade mínima antes de exibir a etiqueta. `-1` usa o tamanho máximo de pilha vanilla ($> 64$ para pedra, $> 16$ para pérolas). |

---

## 💻 Exemplos de Administração pelo Chat no Jogo

Todas as GameRules são modificadas em tempo real sem necessidade de reiniciar o servidor:

### 1. Ajustando o Raio de Busca para Fusão
```text
/gamerule item_clumps:merge_radius 3
```
*Expande o raio de busca de itens para um perímetro horizontal de $3\text{ blocos}$.*

### 2. Definindo Capacidade Ultra Alta de Agrupamento
```text
/gamerule item_clumps:max_clump_size 50000
```
*Permite que entidades individuais no chão guardem até $50.000$ itens.*

### 3. Alternando Etiquetas Flutuantes de Quantidade
```text
/gamerule item_clumps:render_labels false
```
*Oculta todas as etiquetas flutuantes para manter a estética pura do vanilla.*

### 4. Personalizando o Limiar Mínimo da Etiqueta
```text
/gamerule item_clumps:label_min_count 100
```
*Mostra etiquetas apenas em agrupamentos contendo $101$ ou mais itens.*

---

## 🔗 Documentação Relacionada (MC 26.2)
* [[26.2 Comandos & Administração|pt_br-26.2-Commands-and-Administration]]
* [[26.2 Configuração & Interface|pt_br-26.2-Configuration]]
* [[26.2 Agrupamento em Mega-Pilhas|pt_br-26.2-Clumping-Mechanics-and-Mega-Stacks]]
