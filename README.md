# Monster Backpack

**Monster Backpack** é um roguelite 2D de gerenciamento espacial de mochila, coleção de criaturas, experimentação biológica e combate automático.

O projeto Godot já foi inicializado na raiz deste repositório. A implementação do gameplay ainda não começou. O primeiro marco é um protótipo jogável da mochila (grade 5 × 4), com posicionamento, rotação, validação de ocupação, adjacência ortogonal e uma interação entre uma criatura e um artefato.

## Comece por aqui

- **[Documento mestre de continuidade e implementação](docs/PROJECT_HANDOFF.md)**: conceito, decisões confirmadas, propostas em aberto, arquitetura, roadmap, escopo do primeiro protótipo e estado atualizado do ambiente.
- **[Cena principal](scenes/main/main.tscn)**
- **[Configuração do projeto](project.godot)**

## Estado atual

- Projeto Godot inicializado e versionado neste repositório.
- Versão registrada nas configurações do projeto: Godot 4.7.
- Renderer: GL Compatibility.
- Linguagem: GDScript.
- Cena principal: `scenes/main/main.tscn`.
- Cena inicial: nó `Node2D` chamado `Main`.
- Gameplay: ainda não implementado.
- Próximo marco: Backpack Core Prototype.

## Próximo passo

Leia `docs/PROJECT_HANDOFF.md` e continue pelo escopo do Backpack Core Prototype. Confirme a versão do editor local e a execução da cena antes de começar a implementação.

**Importante:** não confunda a inicialização do projeto Godot com a implementação do jogo. O repositório contém a estrutura inicial e a documentação; os sistemas de gameplay ainda precisam ser desenvolvidos.
