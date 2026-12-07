<div align="center">

<img src="docs/assets/hero.svg" alt="Vanguarda Fria: Azura, tower defense espacial com ação em terceira pessoa, em beta aberto." width="100%">

**[▸ Jogar agora (beta aberto)](https://vanguardafriaazura.morphsys.com.br/)** · [Arquitetura](ARCHITECTURE.md) · [English version](README.en.md)

</div>

> Este repositório é a **vitrine** do jogo: apresentação, capturas e decisões técnicas. **O código-fonte é privado.**

## O que é

Vanguardas exploram os astros do sistema Azura para colonizar e estabelecer novas bases. Na lua hostil de Limes, você começa a bordo da nave, em órbita: lança a cápsula, recolhe sucata, ergue defesas e protege a célula de fusão fria, o brilho que atrai as ondas de criaturas nativas.

É um tower defense com ação em terceira pessoa, no navegador (PC e celular, instalável como app). Você controla um herói que atira e constrói ao mesmo tempo, então as torres sozinhas não resolvem e o herói sozinho também não.

**Para quem é.** Este não é um jogo casual. Tem curva de aprendizado e é voltado a quem gosta de jogos, especialmente de tower defense e ação. Para algo mais leve, tenho o [Seis Fases](https://seisfases.com.br/), que qualquer pessoa joga.

## Em ação

**Do menu ao desembarque**

![Do menu ao lançamento da cápsula e à chegada na lua](docs/media/menu-lancamento.gif)

**Preparação, construção e combate**

![Preparação, modo construção e a primeira onda](docs/media/partida.gif)

**Fim de onda e escolha de melhoria**

![Tela de onda concluída e escolha de uma melhoria para o resto da partida](docs/media/melhoria.gif)

## Capturas

| | |
|---|---|
| ![Menu com a loja de melhorias permanentes](docs/screenshots/01-menu-melhorias.jpg) | ![Seleção de destino no sistema de Azura](docs/screenshots/02-destino.jpg) |
| ![Partida em andamento, com HUD, estruturas e armas](docs/screenshots/03-partida.jpg) | ![Onda concluída: escolha de uma melhoria](docs/screenshots/04-onda-concluida.jpg) |

## Como se joga

- **Herói:** move, mira e atira. Cinco armas: submetralhadora, dispersor, rifle, sniper e lançador de granadas.
- **Defesas:** onze estruturas, de torretas, canhão, tesla e Gauss a morteiro, mina, torre de gelo, posto de cura, extrator de sucata e muros.
- **Inimigos:** enxames, cuspidores, brutamontes, caçadores que flanqueiam, aríetes que derrubam muros, chefes e hordas. Drones avisam de que lado vem cada grupo antes da onda.
- **Eventos climáticos:** meteoros, raios e tornados mudam o campo de batalha.
- **Progressão:** a cada run você ganha créditos para melhorias permanentes e para equipamentos novos. Há também um bestiário, com atributos e dicas de cada inimigo.
- **Modos:** Sobrevivência (infinito, com melhorias), Roguelike, Desafio diário (igual para todos no dia) e Campanha (em testes, com mapas de lanes e relevo).
- **Controles:** WASD move, mouse mira e atira, botão direito vende, ESPAÇO inicia a onda e P ou ESC pausa. No celular, analógicos na tela.

## Tecnologia

`TypeScript` · `Vite` · `Canvas 2D` · `Vitest` · `PWA` · `PT/EN`

Sem engine de jogo e sem bibliotecas de renderização: o jogo é desenhado direto em Canvas 2D, com um HUD holográfico próprio.

## Decisões que valem destacar

- **Simulação separada da tela.** As regras do jogo são uma função pura, em passo de tempo fixo e com semente: dado um estado e uma entrada, devolve o próximo estado. Isso permite testar tudo sem navegador, trocar o renderizador no futuro e reproduzir uma partida. Detalhes em [ARCHITECTURE.md](ARCHITECTURE.md).
- **Conteúdo em dados.** Inimigos, armas e estruturas vivem em tabelas, então balancear ou adicionar algo não mexe na lógica.
- **Cada regra nasce com teste (TDD).** A suíte em Vitest cobre a simulação, os eventos climáticos e a progressão.
- **Um bot joga para calibrar a dificuldade.** Com perfis de progressão diferentes, ele mede quantas ondas cada perfil aguenta, para o balanceamento não ser só achismo.
- **Desempenho no celular.** O terreno é gerado uma única vez, fora da tela, e só copiado a cada quadro. O jogo também tem HUD e controles próprios para toque.

## Como eu faço

Programo com IA todos os dias (Claude Code). Eu defino o que o jogo é, as regras e a arquitetura, reviso cada mudança, testo jogando e aprovo o que vai ao ar, com testes automatizados no caminho. A IA acelera a escrita; as decisões e a responsabilidade são minhas.

## Próximos passos

Sem datas, só a direção:

- Campanha com mapas de lanes e relevo, e marcos para avançar entre planetas.
- Novos destinos no sistema de Azura, como Ignis e Caligo.
- Mais otimização para celulares e hordas grandes.

## Status e código

O jogo está em **beta aberto**, versão 0.31. Feedback é muito bem-vindo, de bugs a balanceamento.

O código é privado e todos os direitos sobre o jogo, a arte e este material são reservados. As capturas e os GIFs deste repositório são do próprio jogo.

---

Feito por [Danilo Machado de Souza](https://github.com/Nilo-dev) · [LinkedIn](https://www.linkedin.com/in/danilo-machado-de-souza) · Parte da [Morph Systems](https://morphsys.com.br/)
