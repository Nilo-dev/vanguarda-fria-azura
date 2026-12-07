# Arquitetura de Vanguarda Fria: Azura

[Voltar ao README](README.md) · [English version](ARCHITECTURE.en.md)

Este documento descreve como o jogo é organizado, sem mostrar código (o código-fonte é privado).

<img src="docs/assets/architecture.svg" alt="Diagrama: entrada, simulação, estado e renderizador em sequência, com menu e meta, dados, testes e plataforma como apoio." width="100%">

## Ideia central

O jogo é dividido em duas metades que quase não se conhecem:

1. **A simulação** decide o que acontece: movimento, tiros, dano, ondas, eventos, recompensas. Não sabe que existe uma tela.
2. **O renderizador** só desenha o que a simulação produziu. Não decide nada.

A ponte entre os dois é um objeto de estado do mundo, em dados simples.

## O laço do jogo

A cada tick, em passo de tempo fixo:

1. O teclado, o mouse ou o toque viram **uma única estrutura de entrada** (para onde o herói anda, onde mira, se atira, o que constrói).
2. A simulação recebe o estado atual e essa entrada, e **devolve o próximo estado**, junto com os eventos do tick (um abate, uma explosão, uma onda concluída).
3. O renderizador lê o estado e os eventos e desenha o quadro. Os eventos alimentam os efeitos e os sons.

Como o passo é fixo e a aleatoriedade vem de uma semente, **a mesma semente e as mesmas entradas dão sempre o mesmo resultado**. O Desafio diário usa isso: todo mundo joga a mesma partida no mesmo dia.

## Camadas

| Camada | Responsabilidade |
|---|---|
| Entrada | Traduz teclado, mouse e toque (analógicos na tela) para a mesma estrutura de entrada. |
| Simulação | Regras do jogo: herói, inimigos, torres, projéteis, ondas, eventos climáticos, escolha de alvo. Função pura sobre o estado. |
| Dados | Tabelas de inimigos, armas, estruturas, melhorias e equipamentos. A lógica lê as tabelas, não números soltos. |
| Estado | O mundo do jogo como dados simples. É o contrato entre simulação e renderizador. |
| Renderizador | Desenho em Canvas 2D: terreno, sprites, efeitos de impacto e o HUD holográfico. |
| Menu e meta | Melhorias permanentes, créditos, equipamentos, bestiário e recordes. Salvos no navegador, com o armazenamento injetável para poder testar sem navegador. |
| Plataforma | PWA instalável, tradução PT/EN e controles próprios para toque. |

## Decisões e por quê

**Simulação pura e separada da tela.**
Dá três ganhos: testar sem navegador (rápido e confiável), poder trocar a tecnologia de desenho sem tocar nas regras e poder reproduzir uma partida a partir da semente e das entradas.

**Conteúdo em dados.**
Adicionar um inimigo ou ajustar o dano de uma arma é editar uma tabela. A lógica não muda, então o risco de quebrar outra coisa é menor.

**Aleatoriedade controlada.**
Os eventos climáticos usam uma fonte de aleatoriedade própria. Assim, ligar ou desligar eventos não altera a sequência em que os inimigos nascem, o que mantém partidas comparáveis.

**Escolha de alvo como módulo.**
Armas e torres escolhem alvo com prioridades configuráveis (mais próximo, atiradores, mais resistente, perto da célula, mais rápido). As torres miram à frente do alvo em movimento, em vez de no ponto onde ele está.

**Sem conexão obrigatória.**
O jogo roda local, com o progresso salvo no navegador. Qualquer serviço online seria uma camada opcional por cima, sem mexer na simulação.

**Terreno gerado uma vez.**
O terreno lunar e a névoa do perímetro são desenhados uma única vez em superfícies fora da tela, com semente fixa, e depois só copiados a cada quadro. Isso poupa trabalho do processador, principalmente no celular.

## Qualidade

- **TDD:** cada regra nova nasce com teste, em Vitest. A suíte cobre a simulação, os eventos climáticos e a progressão.
- **Bot de balanceamento:** um bot joga partidas simuladas com perfis de progressão diferentes e mede quantas ondas cada perfil aguenta. É a régua para calibrar dificuldade e economia.

## Organização do projeto (simplificada)

```text
src/
  sim/        simulação: mundo, dados, eventos, escolha de alvo
  render/     desenho: terreno, sprites, efeitos, HUD
  meta/       progressão e save
  input/      teclado, mouse e toque
  main        laço do jogo, menus, tela final
tests/        suíte Vitest e o bot de balanceamento
```

Os nomes são ilustrativos: mostram a divisão de responsabilidades, não a estrutura exata de pastas.
