# Comandos e Administração (MC 26.1.2)

Este documento detalha a administração de servidores, nós de permissão, sintaxe de comandos e verificação da Política de Ausência para o **Item Clumps** no **Minecraft 26.1.2**.

---

## 📊 Ficha Técnica de Administração

| Propriedade | Valor |
| :--- | :--- |
| **Motor de Comandos** | Regras do jogo nativas do Minecraft Vanilla (`/gamerule`) |
| **Nível de Permissão Necessário** | Nível 2 (OP / Administrador de Servidor / Cheats Ativados em Um Jogador) |
| **Subárvores do Brigadier Personalizadas** | **Nenhuma** (Política de Ausência verificada: depende do `/gamerule` vanilla) |
| **Lado de Execução** | Lado do Servidor / Chat e Console do Servidor Integrado |

---

## 📜 Política de Ausência e Aviso de Arquitetura

> 📌 **Verificação da Política de Ausência**: O Item Clumps omite intencionalmente subárvores de comandos personalizados do Brigadier (ex.: sem comando raiz `/itemclumps`). Todos os recursos administrativos estão 100% integrados ao motor nativo de `GameRules` do Minecraft.

---

## 🛠️ Sintaxe de Comandos e Consultas

### 1. Consultando Valores Ativos
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. Modificando Valores
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 Documentação Relacionada (MC 26.1.2)
* [[26.1.2 Tabela de GameRules|pt_br-26.1.2-GameRules]]
* [[26.1.2 Configuração & Interface|pt_br-26.1.2-Configuration]]
* [[26.1.2 FAQ & Diagnósticos|pt_br-26.1.2-Troubleshooting-and-FAQ]]
