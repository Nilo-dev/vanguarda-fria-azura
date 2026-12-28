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

**Da abertura ao desembarque**

![Abertura, mapa das missões e chegada da cápsula à lua](docs/media/menu-lancamento.gif)

**Preparação, construção e combate**

![Construção de morteiro e lança-chamas, seguida do combate contra as hordas](docs/media/partida.gif)

**Minibosses**

![Cutscene de apresentação da Matriz e a luta contra ela](docs/media/miniboss.gif)

**Personagens e ultimates**

![Chamado Aéreo do Jax, Salva-4 do Dorn e drones da Brigid](docs/media/ultimates.gif)

## Capturas

| | |
|---|---|
| ![Escolha de personagem, modo e mapa](docs/screenshots/04-personagens.jpg) | ![Mapa com as 10 missões da Campanha](docs/screenshots/02-destino.jpg) |
| ![Combate com torres de várias categorias e o HUD](docs/screenshots/03-partida.jpg) | ![Apresentação de um miniboss, a Matriz](docs/screenshots/05-miniboss.jpg) |

## Como se joga

- **Personagens:** quatro, cada um com quatro armas, uma ultimate e um perfil próprio. Jax é o soldado versátil, Vesper é a atiradora de precisão, Brigid é a engenheira que fortalece as torres e Dorn é o especialista em armas pesadas.
- **Defesas:** 27 estruturas em cinco categorias: cinético, perfurante, explosivo, plasma e suporte. Vão de torretas, Gauss e morteiro a lança-chamas, tesla, torre de gelo, drones de reparo e muros.
- **Inimigos:** enxames, cuspidores, voadores, escudeiros, caçadores que flanqueiam e aríetes que derrubam muros, além de hordas e chefes. Cinco minibosses têm mecânica própria, como a Matriz, invulnerável enquanto houver casulos. Drones avisam de que lado vem cada grupo antes da onda.
- **Eventos climáticos:** seis, que mudam o campo de batalha: meteoros, raios, tornados, tempestade de areia, vento polar e chuva ácida.
- **Campanha:** 10 missões em mapas com relevo e rotas definidas, com cutscenes de miniboss, registros de lore para encontrar e um chefe final. Dá para jogar do começo ao fim, mas o modo segue marcado como "em testes", porque o equilíbrio ainda muda.
- **Outros modos:** Sobrevivência (infinito, com melhorias permanentes), Roguelike (do zero a cada partida) e Desafio diário (igual para todos no dia).
- **Progressão:** as partidas rendem créditos para personagens, equipamentos e melhorias. O bestiário reúne atributos e dicas de cada inimigo e dá pistas da próxima ameaça. Também dá para salvar a partida e continuar depois.
- **Feedback:** bugs, ideias e recados podem ser enviados de dentro do jogo, com um código para acompanhar a resposta.

**Controles no PC**

| Ação | Tecla |
|---|---|
| Mover | WASD |
| Mirar e atirar | Mouse |
| Trocar de arma | 1, 2, 3 e Q |
| Ultimate | E |
| Alternar entre lutar e construir | B |
| Escolher estrutura | 1 a 5 para a categoria, depois o número do item |
| Vender | X ou botão direito |
| Tiro automático | F |
| Iniciar a onda | Espaço |
| Pausar | P ou Esc |

As teclas de ação podem ser trocadas nas opções. No celular, os controles são analógicos na tela.

## Tecnologia

`TypeScript` · `Vite` · `Canvas 2D` · `Vitest` · `PWA` · `Cloudflare Workers` · `D1` · `PT/EN`

Sem engine de jogo e sem bibliotecas de renderização: o jogo é desenhado direto em Canvas 2D, com um HUD holográfico próprio.

O envio de feedback usa uma API em Cloudflare Workers com banco D1. É uma camada à parte: a partida roda no navegador e não depende dela.

## Decisões que valem destacar

- **Simulação separada da tela.** As regras do jogo são uma função pura, em passo de tempo fixo e com semente: dado um estado e uma entrada, devolve o próximo estado. Isso permite testar tudo sem navegador, trocar o renderizador no futuro e reproduzir uma partida. Detalhes em [ARCHITECTURE.md](ARCHITECTURE.md).
- **Conteúdo em dados.** Inimigos, armas e estruturas vivem em tabelas, então balancear ou adicionar algo não mexe na lógica.
- **Cada regra nasce com teste (TDD).** A suíte em Vitest cobre a simulação, os eventos climáticos e a progressão.
- **Um bot joga para calibrar a dificuldade.** Com perfis de progressão diferentes, ele mede quantas ondas cada perfil aguenta, para o balanceamento não ser só achismo.
- **Desempenho no celular.** O terreno é gerado uma única vez, fora da tela, e só copiado a cada quadro. O jogo também tem HUD e controles próprios para toque.

## Como eu faço

Programo com IA todos os dias (Claude Code). Eu defino o que o jogo é, as regras e a arquitetura, reviso cada mudança, testo jogando e aprovo o que vai ao ar, com testes automatizados no caminho. A IA acelera a escrita; as decisões e a responsabilidade são minhas.

As mudanças maiores passam por um pipeline no GitHub Actions com três agentes separados:

1. **Testes primeiro.** Um agente lê a issue e escreve só os testes, que precisam falhar pelo motivo certo. Eu reviso esses testes antes de seguir.
2. **Implementação.** Outro agente escreve o código até os testes passarem. Se ele alterar algum teste, a execução é reprovada.
3. **Revisão.** Um terceiro agente revisa o PR sem o contexto de quem implementou. Ele só comenta, sem permissão para escrever no código.

No fim, eu jogo, avalio o que teste nenhum mede e decido o merge. O deploy é automático a cada merge.

## Próximos passos

Sem datas, só a direção:

- Equilíbrio da Campanha, para tirar o modo de testes.
- Endgame, para quem terminar a Campanha.
- Novos destinos no sistema de Azura, como Ignis, Caligo, Cryos e Nox Aeterna.
- Mais otimização para celulares e hordas grandes.

## Status e código

O jogo está em **beta aberto**, versão 0.93. Feedback é muito bem-vindo, de bugs a balanceamento.

O código é privado e todos os direitos sobre o jogo, a arte e este material são reservados. As capturas e os GIFs deste repositório são do próprio jogo.

---

Feito por [Danilo Machado de Souza](https://github.com/Nilo-dev) · [LinkedIn](https://www.linkedin.com/in/danilo-machado-de-souza) · Parte da [Morph Systems](https://morphsys.com.br/)
