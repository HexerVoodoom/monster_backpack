# MONSTER BACKPACK
## Documento mestre de continuidade, design e implementação

> **Objetivo deste arquivo:** permitir que uma nova sessão de ChatGPT ou Claude continue o projeto sem depender do histórico da conversa. Leia este documento inteiro antes de propor mudanças ou escrever código.

**Versão:** 1.0  
**Data de referência:** 26/11/2026  
**Status:** pré-produção técnica; documentação consolidada; projeto Godot ainda não criado  
**Repositório:** https://github.com/HexerVoodoom/monster_backpack

---

# 1. Instruções para a próxima sessão

Você está assumindo a continuidade de **Monster Backpack**. Não trate este documento como uma ideia vaga: ele registra decisões tomadas, hipóteses ainda abertas e uma sequência de implementação.

## 1.1 Como trabalhar

1. Leia o documento antes de sugerir mudanças.
2. Preserve as decisões marcadas como **CONFIRMADA**. Não as reabra sem uma razão concreta ou pedido do usuário.
3. Diferencie sempre:
   - **Confirmado:** decisão explicitamente escolhida pelo usuário.
   - **Proposta:** recomendação discutida, mas ainda não aprovada.
   - **Em aberto:** precisa de decisão ou teste.
4. Não transforme números ilustrativos em requisitos definitivos.
5. Priorize um protótipo pequeno, jogável e testável. Evite construir toda a arquitetura antes de validar o loop.
6. Não misture este projeto com **Slotbound Evolution**. São conceitos separados.
7. O usuário pretende usar **Godot integrado + GDScript**, com ChatGPT para arquitetura/revisão e Claude Code para implementação/testes. Coordene as tarefas por documentos e commits claros.
8. Ao implementar, trabalhe em incrementos pequenos. Antes de alterar arquitetura, explique o impacto e proponha a menor solução viável.
9. Não afirme que funcionalidades existem até que estejam implementadas e testadas no repositório.

## 1.2 Primeira tarefa recomendada

Retomar a configuração local:
- extrair e executar o Godot já baixado;
- instalar/autenticar no GitHub Desktop, caso ainda não esteja instalado;
- clonar este repositório;
- criar o projeto Godot diretamente na pasta clonada;
- selecionar renderer Compatibility;
- executar o projeto vazio;
- fazer o primeiro commit do projeto funcional;
- iniciar o **Backpack Core Prototype** descrito na seção 16.

---

# 2. Visão do produto

## 2.1 Pitch

**Monster Backpack** é um roguelite 2D de gerenciamento espacial de mochila, coleção e experimentação de criaturas, construção de sinergias e combate automático. A mochila funciona como um laboratório portátil: a posição dos objetos, suas relações e suas interações programam parte do comportamento e das possibilidades do grupo.

## 2.2 Fantasia central

O jogador é um **coletor de aberrações**, naturalista e explorador de uma natureza transformada por um evento antigo e desconhecido. Ele investiga regiões distorcidas, encontra organismos anômalos, coleta amostras, captura criaturas e experimenta combinações biológicas.

O tom é de fantasia gótica com humor estranho e curiosidade científica. Macabro, mas não horror convencional.

## 2.3 Pilares

- Poucas regras capazes de gerar muitas situações interessantes.
- Decisões espaciais legíveis e relevantes.
- Criaturas com comportamento identificável.
- Sinergias e reações emergentes.
- RNG controlável, com risco e recompensa.
- Combates automáticos curtos, compreensíveis e satisfatórios.
- Sessões curtas, com alvo inicial de aproximadamente 5–15 minutos (hipótese de design).
- Fácil de entender, difícil de esgotar.

## 2.4 Público e viabilidade

O projeto deve ser viável para desenvolvimento solo com apoio de IA. Priorizar 2D, escopo contido, sistemas reutilizáveis e conteúdo orientado a dados. Evitar multiplayer, infraestrutura online obrigatória e produção de conteúdo excessivamente pesada.

A plataforma inicial ainda precisa ser confirmada. PC é a prioridade de UX e implementação neste momento; Steam foi considerada como possível primeira plataforma, mas a estratégia comercial final não está fechada. Mobile pode ser avaliado depois, sem comprometer a arquitetura.

---

# 3. Identidade, mundo e narrativa

## 3.1 Protagonista

O jogador escolhe entre:
- bruxa, mulher de 21 anos;
- feiticeiro, homem de 40 anos.

As duas opções têm as mesmas capacidades e regras de gameplay. Diferem em aparência, animações, expressões, voz/diálogo, roupas e cosméticos. Personalização básica gratuita; pacotes cosméticos pagos podem ser avaliados no futuro, sem vantagem competitiva.

## 3.2 Mundo

Regiões naturais foram alteradas por um acontecimento antigo. Cada região possui ecologia própria, organismos, riscos, recursos e uma anomalia central. A narrativa deve ser apresentada principalmente por bestiário, cadernos de campo, objetos, encontros e NPCs, sem depender de longas cutscenes.

## 3.3 NPCs sugeridos (PROPOSTA)

- Naturalista ancião que orienta o protagonista.
- Comerciante de relíquias e materiais.
- Coletor rival com filosofia oposta.
- Familiar/mascote.

Esses personagens ainda precisam de desenvolvimento narrativo.

---

# 4. Loop principal

1. Preparar equipe, equipamentos e módulos.
2. Entrar em uma expedição regional.
3. Explorar um mapa de encontros ramificados.
4. Encontrar criaturas, materiais, eventos, comerciantes e laboratórios.
5. Organizar objetos na mochila e criar interações.
6. Capturar, estudar, enfrentar ou coletar amostras de organismos.
7. Construir sinergias e preparar o grupo.
8. Resolver combates automáticos.
9. Escolher recompensas e decidir se continua ou extrai.
10. Concluir a expedição no guardião ou sofrer derrota/retirada.
11. Consolidar descobertas e recursos permanentes.
12. Pesquisar, experimentar, evoluir criaturas e melhorar o refúgio.
13. Preparar a próxima expedição.

O núcleo de diversão deve vir das decisões de preparação e das consequências observáveis durante o combate.

---

# 5. Mochila e inventário

## 5.1 Grade

- **CONFIRMADA:** grade-base fixa de **5 × 4**, totalizando 20 células.
- **CONFIRMADA:** adjacência ortogonal por arestas compartilhadas. Diagonais não contam.
- **CONFIRMADA:** módulos podem adicionar células.
- **CONFIRMADA:** objetos têm footprint; rotação é permitida apenas quando a definição do objeto permitir.
- **CONFIRMADA:** sem sobreposição.
- **CONFIRMADA:** materiais podem empilhar quando forem compatíveis e respeitarem limite de stack.
- **CONFIRMADA:** equipamentos, criaturas e artefatos não empilham.

## 5.2 Tipos de objeto

Modelo híbrido:
- Equipamentos podem ser atribuídos diretamente às criaturas.
- Artefatos e objetos especiais ocupam células da mochila e podem produzir efeitos locais ou globais.
- Materiais e organismos podem participar de receitas, experimentos e mutações.
- Algumas entidades biológicas podem exigir recipientes especiais, se o design justificar.

Todo objeto transportado deve ter representação física coerente na interface.

## 5.3 Regras de interação

O motor de interação usa quatro conceitos:
- **Trigger:** quando a regra pode disparar.
- **Condition:** o que precisa ser verdadeiro.
- **Target:** quais entidades são afetadas.
- **Effect:** o que acontece.

Triggers iniciais:
- `ON_PLACED`
- `ON_ADJACENCY_CHANGED`
- `ON_BATTLE_START`

Outros triggers podem ser adicionados conforme necessidade.

Categorias de efeitos previstas:
- atributo;
- estado;
- energia;
- recurso;
- habilidade;
- comportamento;
- consumo/transformação.

## 5.4 Transações e reações

Uma interação deve ser atômica:
1. validar condições;
2. reservar os objetos envolvidos;
3. aplicar efeitos;
4. consumir ou transformar objetos, quando aplicável;
5. confirmar a transação;
6. atualizar relações espaciais.

Se a validação falhar, nada deve ser consumido ou parcialmente aplicado.

Reações em cadeia devem ter prioridade definida, evitar disparos duplicados, excluir objetos já consumidos e possuir limite configurável. Um limite inicial de três níveis foi sugerido, mas ainda não confirmado.

## 5.5 UX da mochila

A interface deve:
- permitir drag-and-drop, rotação e pré-visualização;
- oferecer também seleção de objeto + seleção de destino como alternativa;
- destacar células válidas e inválidas;
- mostrar compatibilidades e efeitos previstos;
- indicar objetos que serão consumidos;
- mostrar efeitos negativos e conflitos;
- comunicar claramente o resultado antes da confirmação.

---

# 6. Criaturas

## 6.1 Definição e instância

Separar:
- **CreatureDefinition:** dados-base compartilhados da espécie.
- **CreatureInstance:** criatura individual do jogador, com ID, XP, estado, evolução, mutações, equipamento e histórico.

Alterar uma instância nunca pode modificar outra instância ou a definição original.

## 6.2 Atributos propostos

Conjunto enxuto inicial (PROPOSTA):
- Vitalidade
- Força
- Resistência
- Velocidade
- Energia

Atributos derivados devem ser calculados, não duplicados como fonte independente de verdade.

## 6.3 Traços, habilidades e instintos

São conceitos diferentes:
- **Traços:** propriedades biológicas e passivas.
- **Habilidades:** ações que a criatura pode executar.
- **Instintos:** regras de comportamento e decisão.

Instintos devem ser determinísticos e legíveis. Cada instinto deve possuir condição, comportamento, resultado e limitação explícitos.

Exemplos propostos:
- Territorial
- Ganancioso
- Parasita
- Necrófago
- Instável
- Protetor
- Predador
- Acumulador

## 6.4 Equipe

- **CONFIRMADA:** 3 criaturas ativas.
- **CONFIRMADA:** existem reservas.
- **CONFIRMADA:** formação fixa durante o combate.
- **EM ABERTO:** quantidade exata de reservas. Duas foram sugeridas, mas não aprovadas.
- Reservas não agem nem recebem dano durante o combate.
- Trocas acontecem na preparação ou em nós seguros, não no meio do combate.
- Equipamentos permanecem atribuídos à criatura.

## 6.5 XP, evolução e mutações

- **CONFIRMADA:** XP individual.
- Criaturas que participam do combate recebem XP; reservas não.
- **CONFIRMADA:** evolução natural ramificada. XP desbloqueia caminhos e o jogador escolhe a evolução.
- Nem toda espécie precisa ter três estágios.
- Critérios naturais podem combinar XP, marcos de uso e condições biológicas.
- **CONFIRMADA:** mutações experimentais são separadas da evolução natural.
- **CONFIRMADA:** mutações podem ser removidas/substituídas mediante custo.
- Mutações podem alterar aparência, atributos, habilidades, instintos, traços e interações.
- **EM ABERTO:** número máximo de slots de mutação.

## 6.6 Incapacitação

- **CONFIRMADA:** criaturas não morrem permanentemente em combate.
- Ao chegar a 0 de vitalidade, ficam incapacitadas até o fim da batalha.
- Recuperam-se após o combate.
- A quantidade de vitalidade com que retornam ainda precisa ser definida.
- Nenhuma criatura, mutação ou equipamento deve ser perdido permanentemente por derrota comum.

## 6.7 Coleção e duplicatas

- **CONFIRMADA:** coleção permanente, sem limite rígido inicial.
- **CONFIRMADA:** duplicatas ficam sob escolha do jogador, sem fusão forçada.
- Opções possíveis: manter separada, usar em experimento, extrair amostra ou converter em recursos.
- Custos, resultados e valor especial devem ser mostrados antes da decisão.

## 6.8 Captura e experimentação

Captura descobre espécies existentes; experimentação cria ou modifica variantes.

Captura deve depender de condições biológicas observáveis, não de uma rolagem aleatória obscura como regra principal.

Exemplos:
- resfriar uma Salamandra;
- oferecer matéria orgânica ao Fungurso;
- descarregar a energia do Crystalino.

Experimentação:
- organismo-base;
- amostra biológica;
- catalisador;
- processo.

Mutações durante expedições podem ser temporárias. Criações e modificações permanentes ocorrem no refúgio. Começar com modificações e poucas mutações; organismos artificiais complexos ficam para depois.

## 6.9 Espécies de exemplo (PROPOSTA)

- **Salamandra:** fogo, anfíbio, orgânico, absorção de calor.
- **Fungurso:** fungo, orgânico, tóxico, regeneração.
- **Crystalino:** cristal, mineral, energia, armazenamento/reflexão.

Esses nomes e propriedades são exemplos de design, não conteúdo final.

---

# 7. Combate automático

## 7.1 Regras escolhidas

- **CONFIRMADA:** combate totalmente automático.
- **CONFIRMADA:** ritmo híbrido, com resolução discreta e apresentação temporal.
- **CONFIRMADA:** formação fixa.
- **CONFIRMADA:** seleção de alvo híbrida, combinando instintos, prioridades do jogador e requisitos das habilidades.
- **CONFIRMADA:** cooldown híbrido, usando energia e cooldown quando apropriado.
- **CONFIRMADA:** duas velocidades de apresentação: normal e acelerada.
- A velocidade de apresentação nunca pode alterar o resultado da simulação.
- Incapacitação é temporária e recuperada após a batalha.

## 7.2 Responsabilidade dos módulos

- `BattleManager`: coordena a batalha.
- `BattleInitializer`: cria o estado inicial.
- `TurnScheduler`: agenda ticks/ações.
- `TargetSelector`: escolhe alvos.
- `ActionResolver`: resolve ações.
- `EffectResolver`: aplica efeitos.
- `BattleLogger`: registra eventos explicáveis.
- `BattleResultProcessor`: consolida resultado, XP, recuperação e recompensas.

## 7.3 Requisitos de legibilidade

O jogador precisa entender:
- vitalidade e estados;
- cooldowns e energia;
- formação;
- ação executada;
- alvo escolhido;
- reação e efeitos;
- por que uma criatura foi incapacitada;
- log de eventos.

O combate deve ser curto, causal e satisfatório. A estratégia está na preparação, não em comandos em tempo real.

## 7.4 Testes essenciais

- mesma seed + mesmos dados = mesmo resultado;
- acelerar a apresentação não altera o resultado;
- reservas não recebem XP;
- criaturas incapacitadas não agem;
- energia e cooldowns respeitam as regras.

---

# 8. Expedições

## 8.1 Mapa e estrutura

- **CONFIRMADA:** mapa regional ramificado, com geração procedural controlada.
- **CONFIRMADA:** mapa inteiro visível desde o início.
- **CONFIRMADA:** detalhes dos encontros e recompensas são revelados progressivamente.
- **CONFIRMADA:** expedição normalmente termina em um guardião.
- **CONFIRMADA:** cada mapa precisa garantir uma rota válida até o guardião.
- **CONFIRMADA:** recuperação híbrida, com nós, consumíveis e habilidades.
- **CONFIRMADA:** extração híbrida, com pontos específicos e oportunidades especiais.
- **CONFIRMADA:** autosave em transições e eventos importantes.

Tipos de nós:
- combate;
- encontro com criatura;
- recurso;
- evento;
- comerciante;
- laboratório;
- elite;
- guardião.

Riscos:
- seguro;
- instável;
- perigoso.

## 8.2 Guardião

O guardião representa a mecânica central da região, não apenas um inimigo com muitos pontos de vida. Sua luta deve testar a compreensão da ecologia e das regras locais.

## 8.3 Retirada e derrota

- **CONFIRMADA:** retirada tem penalidade.
- Descobertas permanentes, registros de espécies, receitas e XP são preservados.
- Recursos e moeda temporários da expedição são perdidos.
- Recompensas ainda não consolidadas/seguras são perdidas.
- Derrota também preserva descobertas permanentes e XP, mas perde recursos temporários.
- A extração só é permitida em pontos ou oportunidades definidos.

## 8.4 Captura

Captura depende de condição biológica clara e comunicada ao jogador. O jogador pode capturar, estudar, lutar ou coletar amostra, conforme a situação.

## 8.5 Desbloqueio regional

- **CONFIRMADA:** modelo híbrido.
- Vencer o guardião e cumprir requisitos de pesquisa/descoberta pode desbloquear novas regiões.
- Regiões antigas podem receber desafios opcionais.
- Não haverá escalonamento automático de dificuldade como regra geral.

## 8.6 Geração controlada

A geração usa seed e regras de composição. A aleatoriedade não pode produzir mapas impossíveis ou sem caminho ao guardião.

Números preliminares discutidos (NÃO CONFIRMADOS): expedição com cerca de 7–10 encontros; um rascunho de distribuição sugeria 7 nós e alguns tipos específicos. Não usar esses números como requisito até validar o ritmo.

## 8.7 Persistência

Estado de expedição deve registrar:
- região;
- seed;
- grafo de nós;
- nó atual;
- nós visitados/concluídos;
- recursos temporários;
- descobertas;
- risco;
- estado de conclusão, retirada ou derrota.

Autosave precisa ser transacional e idempotente, evitando recompensas duplicadas.

---

# 9. Progressão, pesquisa e economia

## 9.1 Três tipos de moeda

**CONFIRMADA:** economia com três categorias. Os nomes finais ainda não foram escolhidos.

1. **Moeda operacional:** temporária, obtida durante expedição, usada em comerciantes, serviços de campo e consumíveis.
2. **Moeda científica:** permanente, obtida por pesquisa, estudos e descobertas; usada em projetos, análise e tecnologia.
3. **Moeda de desenvolvimento:** permanente, obtida por conquistas, guardiões e expedições concluídas; usada em melhorias do refúgio, módulos e infraestrutura.

Materiais de crafting são distintos de moedas.

## 9.2 Pesquisa

- **CONFIRMADA:** modelo híbrido de descobertas, materiais e moeda científica.
- Sem timers de espera.
- Pesquisa deve desbloquear conhecimento, espécies, receitas, tecnologias e opções de experimentação.

## 9.3 Recompensas

Estrutura sugerida:
- recompensa-base garantida;
- loot variável;
- recompensa especial condicional;
- descoberta rara.

O jogador deve sempre receber algo útil. Progresso crítico não pode depender de uma única rolagem rara.

## 9.4 Receitas

- receitas documentadas;
- receitas sugeridas por pistas;
- experimentação guiada.

Combinações inválidas não podem consumir ingredientes silenciosamente. O jogo deve comunicar por que a combinação não funciona.

## 9.5 Raridade

Raridade indica disponibilidade e condições de obtenção, não poder bruto:
- Comum
- Incomum
- Raro
- Exótico
- Único

## 9.6 Refúgio

- **CONFIRMADA:** refúgio híbrido, com instalações funcionais e personalização visual.
- **CONFIRMADA:** acesso direto por interface; não é necessário caminhar entre instalações.
- Módulos de mochila têm slots limitados e podem ser trocados no refúgio.
- Módulos podem ter incompatibilidades.
- Instalações, módulos e cosméticos devem ter custos e efeitos claros.

---

# 10. UX e interface

## 10.1 Direção escolhida

- **CONFIRMADA:** PC como prioridade de UX.
- **CONFIRMADA:** perspectiva híbrida.
- **CONFIRMADA:** direção visual híbrida.
- **CONFIRMADA:** interação híbrida na mochila.
- **CONFIRMADA:** tutorial progressivo.

Interface funcional, legível e direta, com identidade de naturalista ocultista e detalhes orgânicos ilustrados. Ambientes e refúgio podem usar profundidade/camadas 2D; mochila e sistemas usam UI plana.

## 10.2 Navegação principal

- Refúgio
- Expedição
- Bestiário
- Coleção
- Laboratório

## 10.3 Telas e responsabilidades

Preparação:
- 3 criaturas ativas + reservas;
- formação;
- vitalidade;
- equipamentos;
- grade da mochila;
- slots de módulos;
- iniciar expedição.

Mochila:
- células válidas;
- compatibilidade;
- preview de reação;
- efeitos negativos;
- objetos consumidos.

Coleção:
- filtros;
- comparação;
- detalhes;
- histórico.

Evolução/mutações:
- caminhos disponíveis;
- custos;
- resultado;
- reversibilidade.

Bestiário:
- estágios de conhecimento;
- espécies;
- descobertas e pistas.

Mapa:
- tipo de nó;
- risco;
- recompensas conhecidas;
- características ambientais;
- pontos de retirada.

Combate:
- vitalidade;
- estados;
- cooldown;
- formação;
- ações e reações;
- log;
- velocidade de reprodução.

Resultados:
- resultado do encontro;
- consolidação da expedição em etapa separada.

## 10.4 Princípios de UX

- Toda decisão importante mostra custo, consequência e reversibilidade.
- Não comunicar informação apenas por cor.
- Ícones consistentes e texto legível.
- Mouse/teclado primeiro.
- Permitir pausar/inspecionar o log.
- Velocidade de combate ajustável.
- Tutorial curto inicial, seguido de ensino contextual.

---

# 11. Direção de arte e áudio

## 11.1 Direção visual

2D estilizado, silhuetas claras, criaturas expressivas e feedback forte para fusões, reações, dano e vitória. Identidade gótica/naturalista, com estranheza biológica e humor.

Priorizar legibilidade sobre ornamento. A interface pode ser funcional com detalhes ilustrados orgânicos.

## 11.2 Escopo de produção

- reutilizar rigs, efeitos e componentes quando possível;
- começar com poucas criaturas visualmente distintas;
- animações curtas e expressivas;
- efeitos visuais claros para interações;
- evitar exigir grande volume de animações únicas no protótipo.

Áudio e direção musical ainda precisam de definição.

---

# 12. Monetização e lançamento

Hipóteses a avaliar, não decisões finais:
- Steam premium como uma possibilidade;
- demo para validar interesse e gerar wishlists;
- Early Access somente com conteúdo e estabilidade suficientes;
- cosméticos e DLC temáticos como expansão;
- mobile posteriormente, se o loop se adaptar;
- sem pay-to-win;
- sem probabilidades pagas opacas.

Não inventar métricas de mercado. Pesquisas futuras devem separar dados verificados, inferências e hipóteses.

---

# 13. Arquitetura técnica

## 13.1 Stack escolhida

- **CONFIRMADA:** Godot 4.x.
- **CONFIRMADA:** GDScript nativo.
- **CONFIRMADA:** renderer Compatibility.
- **CONFIRMADA:** modelo de dados híbrido: Godot Resources para definições e JSON para tabelas/configuração/intercâmbio.
- **CONFIRMADA:** save local primário, preparado arquiteturalmente para cloud sync futuro.
- **CONFIRMADA:** arquitetura modular monolítica.
- **CONFIRMADA:** simulação híbrida: ticks discretos + apresentação temporal.
- **CONFIRMADA:** grade fixa na base.
- **CONFIRMADA:** testes automatizados.

Durante a produção, fixar uma versão estável específica do Godot 4.x e registrar a versão no README/Project Settings.

## 13.2 Camadas

- **Presentation:** cenas, UI, animação, áudio e input.
- **Application:** coordenação de casos de uso e fluxos.
- **Domain:** regras puras de criaturas, inventário, interações, combate e expedição.
- **Data/Infrastructure:** Resources, JSON, save/load, filesystem e integrações.

Manter autoloads enxutos. Eles não devem virar depósitos de lógica de gameplay.

## 13.3 Autoloads propostos

- `GameManager`
- `SceneManager`
- `EventBus`
- `SaveManager`
- `DataRegistry`
- `AudioManager`

São propostas de organização. Criar apenas quando houver necessidade real. Preferir chamadas explícitas e eventos tipados/claros; não usar EventBus global para tudo.

## 13.4 Definições e instâncias

Definições são dados compartilhados e imutáveis durante o gameplay. Instâncias guardam estado individual. A mesma regra vale para criaturas, itens, habilidades, regiões e encontros.

## 13.5 Determinismo

- Simulação independente da apresentação.
- RNG com seed explícita.
- Fluxos RNG independentes por subsistema quando necessário.
- Ordem de resolução estável.
- Log de eventos reproduzível.
- Mesma seed e mesmos dados devem gerar o mesmo resultado.

## 13.6 Persistência

Grupos de save propostos:
- `ProfileSave`
- `CollectionSave`
- `SanctuarySave`
- `ExpeditionSave`

Requisitos:
- versionamento;
- migração de dados;
- backup;
- autosave em transições e eventos críticos;
- escrita atômica;
- proteção contra recompensas duplicadas.

## 13.7 Ferramentas internas futuras

Não construir todas no primeiro protótipo. Quando o volume de conteúdo justificar:
- Creature Editor
- Item Editor
- Interaction Editor
- Recipe Editor
- Region Editor
- Encounter Editor
- Loot Editor
- Simulation Tester

Validadores automatizados devem detectar IDs duplicados, referências quebradas, receitas impossíveis, footprints inválidos e regras inconsistentes.

---

# 14. Organização proposta do projeto Godot

Criar dentro da raiz do repositório, sem criar uma pasta de projeto duplicada:

```text
monster_backpack/
├── .gitignore
├── README.md
├── project.godot
├── scenes/
├── scripts/
├── data/
├── assets/
├── tests/
├── design/
└── tools/
```

Estrutura interna pode evoluir por domínio, por exemplo:
- `scripts/core/`
- `scripts/creatures/`
- `scripts/inventory/`
- `scripts/combat/`
- `scripts/expedition/`
- `scripts/ui/`

Não criar diretórios vazios sem uso. O `.gitignore` do repositório já ignora cache do Godot e arquivos locais comuns.

---

# 15. Núcleo técnico: módulos e ordem de construção

## 15.1 Framework central

Módulos conceituais:
1. Entity & ID
2. Definition & Instance
3. Tag & Trait
4. Condition & Effect
5. Inventory Grid
6. Simulation Engine
7. Save Data Model

Ordem recomendada:
1. Foundation
2. Biological Data
3. Interaction Engine
4. Inventory Grid
5. Simulation Engine
6. Persistence

Essa ordem é um mapa arquitetural, não uma exigência para implementar todos os módulos antes do primeiro protótipo.

## 15.2 Inventário: scripts conceituais

- `inventory_grid.gd`
- `grid_cell.gd`
- `inventory_item.gd`
- `placement_validator.gd`
- `adjacency_engine.gd`
- `interaction_engine.gd`
- `interaction_rule.gd`
- `effect_executor.gd`
- `chain_reaction_resolver.gd`
- `inventory_state.gd`

## 15.3 Criaturas: scripts conceituais

- `creature_definition.gd`
- `creature_instance.gd`
- `creature_stats.gd`
- `creature_state.gd`
- `creature_progression.gd`
- `creature_evolution.gd`
- `creature_mutation.gd`
- `creature_ability.gd`
- `creature_instinct.gd`
- `creature_trait.gd`
- `creature_equipment.gd`
- `creature_collection.gd`

## 15.4 Expedição: scripts conceituais

- `expedition_manager.gd`
- `expedition_state.gd`
- `expedition_generator.gd`
- `expedition_seed.gd`
- `region_definition.gd`
- `node_definition.gd`
- `node_instance.gd`
- `node_graph.gd`
- `encounter_manager.gd`
- `creature_encounter.gd`
- `capture_resolver.gd`
- `resource_collector.gd`
- `event_resolver.gd`
- `risk_manager.gd`
- `extraction_manager.gd`
- `guardian_manager.gd`
- `expedition_result.gd`

## 15.5 UI: módulos conceituais

- `NavigationManager`
- `PreparationUI`
- `BackpackUI`
- `CreatureCollectionUI`
- `CreatureDetailUI`
- `BestiaryUI`
- `ExpeditionMapUI`
- `BattleUI`
- `ResearchUI`
- `LaboratoryUI`
- `SanctuaryUI`
- `RewardUI`

Os nomes são referências. Não é necessário criar um script por conceito se isso aumentar complexidade sem benefício.

---

# 16. Primeiro marco: Backpack Core Prototype

**Este é o primeiro objetivo jogável.** Não implementar expedições, progressão, economia completa ou UI final antes de validar o núcleo.

## 16.1 Objetivo

Demonstrar que organizar criaturas e objetos numa grade limitada cria decisões espaciais interessantes e uma interação legível.

## 16.2 Escopo mínimo

- Grade 5 × 4.
- Posicionamento de objetos com footprint.
- Rotação para pelo menos um objeto rotacionável.
- Validação de limites e sobreposição.
- Adjacência ortogonal.
- Uma criatura.
- Um artefato.
- Uma regra de interação simples entre eles.
- Preview da interação antes de confirmar.
- Um resultado visual/log claro.

Conteúdo inicial do briefing mais amplo sugeria 8–12 itens, 3–5 criaturas, 2–3 inimigos e um combate automático. Para o primeiro **Backpack Core Prototype**, reduzir ainda mais: validar primeiro a grade e uma reação; adicionar combate em um segundo incremento.

## 16.3 Exemplo mínimo de regra

Uma criatura com tag `ORGANIC` recebe um efeito ao ficar ortogonalmente adjacente a um artefato compatível. O efeito pode ser um bônus temporário de atributo ou energia.

A regra concreta deve ser escolhida para provar o motor, não para definir o balanceamento final.

## 16.4 Critérios de aceitação

- O jogo inicia sem erros.
- A grade mostra exatamente 20 células.
- Um objeto pode ser colocado em células válidas.
- Um objeto não pode ultrapassar os limites.
- Objetos não podem se sobrepor.
- Rotação altera footprint corretamente quando permitida.
- Diagonais não ativam adjacência.
- Compartilhar uma aresta ativa adjacência.
- Preview mostra o efeito esperado.
- Confirmar aplica o efeito uma única vez.
- Colocação inválida não altera o estado.
- Testes automatizados cobrem ocupação, rotação, adjacência e interação.

## 16.5 Fora de escopo

- Mapa de expedição.
- Captura.
- Evolução.
- Mutação permanente.
- Economia completa.
- Refúgio.
- Multiplayer/cloud.
- Conteúdo extenso.
- Arte final.
- Reações em cadeia complexas.

---

# 17. Roadmap de produção

1. **Setup e Foundation:** projeto Godot, estrutura mínima, IDs, dados e testes.
2. **Backpack Core Prototype:** grade, footprint, rotação, adjacência e interação.
3. **Combat Prototype:** equipe mínima, simulação determinística, log e apresentação.
4. **Expedition Slice:** mapa pequeno, encontros, recursos, retirada e guardião.
5. **Meta Progression:** coleção, pesquisa, refúgio, evolução e experimentação.
6. **Content Production:** espécies, itens, regiões, eventos e arte.
7. **Alpha & Balance:** telemetria local/testes, balanceamento, UX e acessibilidade.
8. **Release Preparation:** demo, estabilidade, store page, lançamento e estratégia comercial.

A ordem pode ser ajustada por evidência do protótipo, não por expansão antecipada de escopo.

---

# 18. Processo de produção com IA

Papéis sugeridos:
- **Orchestrator:** organiza tarefas, mantém consistência e define sequência.
- **Systems Architect:** revisa arquitetura e contratos entre sistemas.
- **Gameplay Engineer:** implementa sistemas e lógica.
- **Content Designer:** define criaturas, itens, receitas e encontros.
- **UX/UI Designer:** fluxos e interface.
- **QA Agent:** testes, casos-limite e regressões.
- **Art Pipeline Agent:** especificações e integração de assets.

Fluxo:
1. Especificar tarefa e critérios de aceitação.
2. Identificar arquivos/módulos afetados.
3. Implementar uma mudança pequena.
4. Executar testes e validações.
5. Revisar diff.
6. Atualizar documentação.
7. Commit com mensagem descritiva.

Não permitir que agentes inventem regras de jogo para preencher lacunas sem marcar a proposta e pedir validação.

## 18.1 Modelo de tarefa

Toda tarefa de implementação deve conter:
- objetivo;
- contexto;
- comportamento esperado;
- arquivos/sistemas envolvidos;
- restrições;
- critérios de aceitação;
- testes necessários;
- o que explicitamente não deve ser alterado.

---

# 19. Riscos e guardrails

- Não sobreengenheirar antes de validar o loop.
- Não criar microserviços.
- Não transformar EventBus em sistema genérico opaco.
- Não misturar simulação com animação.
- Não permitir RNG não determinístico.
- Não adicionar sistemas só porque são possíveis.
- Não criar conteúdo que dependa de arte/animação cara antes de validar mecânicas.
- Não esconder custos, consequências ou consumo.
- Não fazer progressão crítica depender de drop raro único.
- Não sacrificar criaturas permanentemente.
- Não misturar Monster Backpack com Slotbound Evolution.
- Não confundir hipótese de mercado com dado verificado.

---

# 20. Registro de decisões e pendências

## Confirmadas

- Godot 4.x, GDScript, Compatibility.
- Arquitetura modular monolítica.
- Dados híbridos: Resources + JSON.
- Save local, preparado para cloud futuro.
- Testes automatizados.
- Simulação híbrida por ticks e apresentação temporal.
- Mochila fixa 5 × 4; módulos expandem.
- Adjacência ortogonal, sem diagonais.
- Materiais empilham; criaturas/equipamentos/artefatos não.
- Interações por Trigger, Condition, Target, Effect.
- Combate automático, ritmo híbrido, formação fixa.
- 3 criaturas ativas + reservas.
- Seleção de alvo híbrida.
- Cooldowns híbridos.
- Velocidade normal e acelerada.
- Incapacitação temporária.
- XP individual; reservas não recebem XP.
- Evolução natural ramificada, escolha do jogador.
- Mutações reversíveis com custo.
- Coleção permanente sem limite rígido inicial.
- Duplicatas sob escolha do jogador.
- Expedição com geração procedural controlada e guardião final.
- Mapa todo visível, detalhes revelados progressivamente.
- Retirada com penalidade.
- Captura por condições biológicas.
- Economia de três moedas.
- Pesquisa híbrida, sem timers.
- Refúgio com instalações funcionais e personalização, acesso direto por UI.
- Módulos limitados e trocáveis no refúgio.
- PC como prioridade de UX, perspectiva e arte híbridas.
- Drag-and-drop + alternativa de seleção/destino.
- Tutorial progressivo.

## Em aberto

- Plataforma comercial inicial (Steam/PC é hipótese forte, não decisão final).
- Quantidade exata de reservas.
- Quantidade máxima de slots de mutação.
- Vitalidade após recuperação de batalha.
- Nomes finais das três moedas.
- Limite inicial de reações em cadeia.
- Números finais de nós e duração da expedição.
- Framework de testes Godot (GUT ou alternativa).
- Versão exata do Godot 4.x a fixar.
- Conteúdo e balanceamento das espécies iniciais.
- Direção de áudio.
- Modelo final de monetização/preço.
- Detalhes de save migration e formato final.

---

# 21. Estado do ambiente e do repositório

## 21.1 Estado confirmado em 26/11/2026

- Repositório GitHub: `HexerVoodoom/monster_backpack`.
- Branch padrão: `main`.
- GitHub Desktop foi utilizado para sincronizar e publicar as alterações.
- Godot foi extraído e o editor integrado foi utilizado para criar o projeto.
- Projeto Godot inicializado diretamente na raiz do repositório, sem pasta duplicada.
- Configuração publicada em `project.godot`: Godot **4.7**, renderer **GL Compatibility**.
- Cena principal publicada em `scenes/main/main.tscn`.
- A cena principal é um nó `Node2D` chamado `Main`.
- `project.godot` aponta para a cena principal por UID: `uid://brembxb7ra8w3`.
- O usuário concluiu o checklist inicial de setup e informou que terminou a organização da cena. O checklist incluía executar o projeto sem erros; a confirmação foi dada na conversa, mas não há log automatizado de execução armazenado no repositório.
- Nenhum código de gameplay foi implementado.
- Nenhum sistema do Backpack Core foi implementado.
- A estrutura ainda é mínima. Pastas de sistemas como `scripts/`, `data/`, `assets/` e `tests/` devem ser criadas quando o primeiro incremento precisar delas.

## 21.2 Caminhos sugeridos (não confirmados como existentes)

- Projeto local: `C:\Projects\monster_backpack`
- Godot: `C:\Tools\Godot\Godot.exe`

O caminho pode ser ajustado ao ambiente real. Não afirmar que esses diretórios já existem.

## 21.3 Setup concluído e próximo passo

O setup inicial foi concluído. A raiz do repositório contém `project.godot`, e a cena principal está organizada em `scenes/main/main.tscn`.

Configuração observada diretamente nos arquivos publicados:
- `config/name="Monster Backpack"`
- `config/features=PackedStringArray("4.7", "GL Compatibility")`
- `renderer/rendering_method="gl_compatibility"`
- `run/main_scene="uid://brembxb7ra8w3"`
- Cena: `scenes/main/main.tscn`, nó raiz `Main` do tipo `Node2D`.

Próxima sequência:
1. Na nova sessão, conferir se a cópia local está sincronizada com `main`.
2. Confirmar no editor a versão instalada do Godot (o projeto publicado foi configurado com Godot 4.7).
3. Abrir o projeto e verificar a cena principal.
4. Começar o **Backpack Core Prototype**: grade 5 × 4, footprints, posicionamento, rotação permitida, validação de limites/ocupação, adjacência ortogonal e uma interação simples entre criatura e artefato.
5. Criar testes automatizados para as regras centrais antes de ampliar o escopo.

Não iniciar combate, expedições ou progressão completa antes de validar o protótipo da mochila.

---

# 22. Como uma nova sessão deve retomar

Ao fornecer o link deste repositório em uma nova sessão, use a seguinte instrução:

> Leia o README e o documento `docs/PROJECT_HANDOFF.md` do repositório https://github.com/HexerVoodoom/monster_backpack. Esse documento é a fonte de continuidade do projeto. Resuma o estado atual, preserve as decisões confirmadas, separe propostas e pendências, e continue a partir da próxima tarefa concreta. Não presuma que o projeto Godot já foi criado. Primeiro confirme comigo o estado do setup local e então me conduza passo a passo. Não misture com Slotbound Evolution.

**Fonte canônica de continuidade:** este documento. Atualize-o quando decisões relevantes forem confirmadas ou quando a arquitetura/estado de implementação mudar. Sempre registre a data e mantenha explícito o que está implementado, testado, pendente ou apenas proposto.
