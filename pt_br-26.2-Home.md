# Central de Documentação do Minecraft 26.2

Bem-vindo ao conjunto dedicado de documentação do **Item Clumps** no **Minecraft 26.2** (`1.0.23+26.2`), desenvolvido por **Dasik (Rifaditya)**.

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação nesta Wiki reflete o **estado atual do código-fonte no repositório**, que pode incluir commits recentes ainda não lançados ou recursos em desenvolvimento antes das compilações públicas no CurseForge e Modrinth.

---

## 📊 Ficha Técnica da Versão

| Propriedade | Valor |
| :--- | :--- |
| **Versão Alvo do Jogo** | Minecraft `26.2` (`>=26.2-`) |
| **Versão do Mod** | `1.0.23+26.2` |
| **ID do Mod** | `item_clumps` |
| **Trilha de Lançamento** | Instant Gratification (IG) |
| **Ambiente** | Exclusivo do Servidor (`environment: *`) |
| **Requisito de Java** | Java 25+ (`release = 25`) |
| **Dependências Obrigatórias** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **Provedores de GUI Opcionais** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **Caminho de Configuração** | `config/item-clumps.json` |

---

## ⚡ Navegação Rápida de Recursos (MC 26.2)

Explore os sistemas técnicos e de jogabilidade completos no lançamento 26.2:

### 🎮 Jogabilidade e Mecânicas
* [[26.2 Agrupamento em Mega-Pilhas|pt_br-26.2-Clumping-Mechanics-and-Mega-Stacks]] — Agregação agressiva de itens, expansão de caixa delimitadora, proteção de transbordamento de 64 bits e matemática sem alocação em heap.
* [[26.2 Coleta Inteligente|pt_br-26.2-Smart-Pickup-and-Inventory-Distribution]] — Entrada nativa no inventário em lote único, simulação de capacidade e criação de pilhas limpas vanilla.
* [[26.2 Integração com Funis|pt_br-26.2-Hopper-and-Automation-Integration]] — Extração por gotejamento de 1 item ($2.5\text{ itens/s}$) preservando tempos de automação vanilla.
* [[26.2 Tempo de Desaparecimento & Idade|pt_br-26.2-Despawn-Timer-and-Age-Inheritance]] — Herança da idade mais jovem ($\min(\text{age}_A, \text{age}_B)$) protegendo farms de alta produção.
* [[26.2 Etiquetas Holográficas & Limiares|pt_br-26.2-Holographic-Labels-and-Thresholds]] — Renderização nativa de etiquetas personalizadas vanilla, formatação de contagem e controle de limiar `label_min_count`.
* [[26.2 Compatibilidade de Mods|pt_br-26.2-Compatibility-and-Integrations]] — Proteção em voo para o mod Magnet, sincronização dinâmica com Stack Size Adjuster e suporte a farms de monstros.

### ⚙️ Administração e Configuração
* [[26.2 Tabela de GameRules|pt_br-26.2-GameRules]] — Tabela completa de referência das 5 GameRules com namespace, valores padrão, limites e títulos localizados.
* [[26.2 Comandos & Administração|pt_br-26.2-Commands-and-Administration]] — Administração via comandos padrão `/gamerule` e interface de Regras do Jogo (verificação da Política de Ausência).
* [[26.2 Conquistas & Estatísticas|pt_br-26.2-Advancements]] — Rastreamento nativo de estatísticas do Minecraft via `Stats.ITEM_PICKED_UP` (verificação da Política de Ausência).
* [[26.2 Configuração & Interface|pt_br-26.2-Configuration]] — Esquema JSON, integração de interface gráfica YACL v3 e valores padrão para novos mundos.

### 💻 Desenvolvimento e Engenharia
* [[26.2 Segurança ModVersionGuard|pt_br-26.2-ModVersionGuard-and-Safety]] — Resolução em tempo de execução do Knot ClassLoader e proteções de segurança de bytecode.
* [[26.2 Arquitetura & Mixins|pt_br-26.2-Architecture-and-Mixins]] — Hierarquia de pacotes, alvos de Mixin (`ItemEntityMixin`, `HopperBlockEntityMixin`) e pontos de injeção.
* [[26.2 Configuração & Compilação Loom|pt_br-26.2-Developer-Setup-and-Building]] — Configuração de JDK 25, comandos de compilação Loom Gradle (`./gradlew build --no-daemon`) e publicação no Maven local.
* [[26.2 API & Integração de Addons|pt_br-26.2-API-and-Addon-Integration]] — Padrões de extensão e integração com API da DasikLibrary.
* [[26.2 FAQ & Diagnósticos|pt_br-26.2-Troubleshooting-and-FAQ]] — Passos de diagnóstico, perguntas frequentes sobre despawn e testes de desempenho.

---

## 🧭 Retornar ao Hub Central
* [[🏠 Retornar ao Portal Central|pt_br-Home]]
* [[📋 Ver Matriz de Versões Multiera|pt_br-Version-Compatibility]]
