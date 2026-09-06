# Solução de Problemas e Perguntas Frequentes (MC 26.2)

Este documento aborda perguntas frequentes, cenários comuns de solução de problemas e diagnósticos de desempenho para o **Item Clumps** no **Minecraft 26.2**.

---

## ❓ Perguntas Frequentes

### P1: Os jogadores que conectam ao meu servidor precisam instalar este mod?
**Não.** O Item Clumps é **100% exclusivo do servidor**. Clientes de Minecraft Vanilla sem mods podem se conectar sem instalar mods extras ou pacotes de recursos. As etiquetas flutuantes renderizam de forma nativa usando etiquetas de nome de entidades vanilla.

---

### P2: Por que meus itens não acumulam até 9.999 dentro do meu baú ou inventário?
**Isso é intencional.** O Item Clumps foi desenvolvido estritamente como um mod de otimização de desempenho para entidades no chão. Ele evita propositalmente alterar limites de pilhas de inventário ou baús para garantir zero poluição de inventário, zero falhas de criação e 100% de compatibilidade com mecânicas vanilla.

---

### P3: Farms de monstros de alto rendimento farão os itens sumirem (despawn)?
**Não.** O Item Clumps implementa a **Herança da Idade Mais Recente** ($\min(\text{age}_A, \text{age}_B)$). Toda vez que um novo item caído se funde a um mega-agrupamento existente, o temporizador de despawn de todo o agrupamento reinicia para `0`. Enquanto sua farm estiver gerando itens, eles nunca sumirão.

---

### P4: Quando os agrupamentos ociosos somem?
Quando uma farm para de produzir e um agrupamento permanece ocioso sem que novos itens se fundam a ele, o temporizador padrão de despawn de 5 minutos do vanilla ($6.000\text{ ticks} = 300\text{s}$) faz a contagem regressiva normal e remove o agrupamento para evitar inchaço do mundo a longo prazo.

---

### P5: Como oculto as etiquetas flutuantes de quantidade?
Execute o seguinte comando no jogo:
```text
/gamerule item_clumps:render_labels false
```

---

### P6: Posso alterar a proximidade necessária para os itens se fundirem?
Sim! Use a GameRule `item_clumps:merge_radius` (intervalo válido de $1\text{ a }10\text{ blocos}$):
```text
/gamerule item_clumps:merge_radius 3
```

---

## 🛠️ Matriz de Diagnóstico

| Problema | Causa Raiz | Solução |
| :--- | :--- | :--- |
| **Itens não se agrupam** | `item_clumps:enable_clumping` está como `false` | Execute `/gamerule item_clumps:enable_clumping true` |
| **Etiquetas não visíveis** | Contagem do agrupamento abaixo da pilha máxima ou `label_min_count` | Ajuste `/gamerule item_clumps:label_min_count -1` |
| **Funil não drena** | O inventário do funil está cheio | Libere espaço dentro do inventário do funil |
| **Itens ignoram fusão em voo** | O mod Magnet está puxando os itens | Comportamento esperado para evitar quebras visuais na trajetória |

---

## 🔗 Documentação Relacionada (MC 26.2)
* [[26.2 Tabela de GameRules|pt_br-26.2-GameRules]]
* [[26.2 Tempo de Desaparecimento & Idade|pt_br-26.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.2 Configuração & Interface|pt_br-26.2-Configuration]]
