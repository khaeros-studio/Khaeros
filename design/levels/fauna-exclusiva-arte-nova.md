# Fauna exclusiva por reino — lista para a Arte

> **Data:** 2026-11-24 · **Autor:** level-designer (subagente) · **Status:** aprovado pelo usuário em 2026-11-24 (criaturas novas são [PROPOSTA] de cânone, `Canon level: Under Review`).
> **Regra do usuário (2026-11-24):** nenhum monstro aparece em mais de um reino: nem id, nem arte, nem variação recolorida, nem "família".
> **Pilar(es):** Identidade, Rejogabilidade — **Evidência de conclusão:** cada linha "nova" com atlas aprovado pelo art-director (checklist Art Bible §8.7) e nenhuma arte de fauna usada em dois reinos.
> **Origem:** emendas "(emenda fauna exclusiva, 2026-11-24)" nos 9 `design/levels/reino-*.md`.
> **Last Updated:** 2026-11-24 (emenda Alpha: entra o Pêndulo Cobrador, sai o Coro Fraturado; nova silhueta da Lacraia de Elos; seção de mudanças do Vigia e do Sineiro)

## Regras de arte que valem para todas as linhas

- Traço `#0D0E14`, legível em silhueta sólida a 48 px (Art Bible §3.1, §5.9).
- Magenta só no ponto emissor e no telégrafo. Dourado só na coroa de espinhos de elite (guardas).
- Fios e amarras cor de osso são só das Maldições: nunca em fauna selvagem.
- Personagens recebem no máximo 15% do tingimento da região (Art Bible §4.4).
- Nenhuma criatura nova usa a gramática dos Ecos (capuz vazio, metade inferior em fiapos): o Eco Perdido é o único Eco do Alpha.
- Os prompts de imagem descrevem forma, material e cor. Nunca citam obras nem artistas.

## Tabela

| Reino | Criatura (id proposto) | Nova ou reaproveitada | Descrição visual curta (silhueta · materiais · paleta do reino) | Animações necessárias |
|---|---|---|---|---|
| Limiar da Beira | **Fenda Errante** (`fenda_errante`; hoje roda como `corvo_sineiro`) | **reaproveitada**: atlas `assets/art/runtime/fenda_errante/` sai do Observatório e passa a ser só do Limiar (muda de reino; não é compartilhado) | rasgo negro em cunha flutuante, 6 estilhaços orbitais em simetria radial, linha central magenta · tinta e cristal · névoa cinza-azulada `#6F8494`, luz difusa `#B8C4CE` | conferir no atlas: idle orbitando, deslizar, preparo + Eco Duplo, preparo + Leque de Três, dano, morte |
| Floresta dos Sussurros | **Rastejador de Espinho** (`rastejador_espinho`) | **reaproveitada**: atlas `mal_rastejador_espinho`, já exclusivo da Floresta | corpo baixo e comprido de raiz trançada, dorso coberto de espinhos que deitam e eriçam · madeira escura, espinhos pálidos · musgo apagado `#3F4A3A`, sombra `#10150F`, nenhum verde vivo | conferir: idle oculto no musgo, rastejar, preparo (espinhos deitam) + Investida Rasteira, preparo (incha) + Espinhos Eriçados, dano, morte |
| Escarpas Suspensas | **Íbex de Basalto** ★ (`ibex_de_basalto`) | **nova** | quadrúpede alto de montanha, chifres de cristal facetado em espiral larga, cascos que ficam um instante no ar · basalto `#3A3C40` contra o ar lavanda `#7C7C90`, luz dura e lateral `#DCDDE6` · coroa de espinhos de elite no topo | idle, andar, preparo + Sacudida de Lascas, pisada + pedras flutuando + anel, cabeça baixa / raspar casco + chifrada lateral, dano, morte |
| Observatório Despedaçado | **Ponteiro Solto** (`ponteiro_solto`) | **nova** | agulha longa vertical, como o ponteiro de um instrumento celeste, girando sobre a ponta · bronze escurecido e cristal, ponta magenta · ar azul-noite `#3E4660`, luz fria zenital `#C6CEE2` | idle girando, deslizar, trava + tremor duplo + disparo, apontar para a laje + sumir/surgir (teleporte), dano, morte. Também é o lacaio do Credor (entrada por invocação) |
| Observatório Despedaçado | **Pêndulo Cobrador** ★ (`pendulo_cobrador`; hoje roda como `coro_fraturado`) (emenda Alpha, 2026-11-24) | **nova** | "Y invertido com bola": meio-arco de bronze partido (de esfera armilar) pairando no alto, corrente curta, e na ponta um peso de cristal facetado num aro de bronze, com rachaduras acesas por dentro; sem rosto nem membros · bronze escurecido e cristal azul-frio · ar azul-noite `#3E4660`, luz fria zenital `#C6CEE2` · coroa de espinhos de elite no topo do arco | idle balançando, deslizar, recuar ao alto do arco + Oscilação (varredura em arco), corrente esticada + Prumo (queda a prumo), arco girando + Contrapeso (volta inteira), dano, morte |
| Fendas Cinzentas | **Lacraia de Elos** (`lacraia_de_elos`) | **nova** | ~~centopeia longa e chata de elos de corrente partidos, patas de ferro, cabeça de argola com 2 cristais magenta~~ (emenda Alpha, 2026-11-24) centopeia **alta**: terço da frente erguido em gancho (contorno de "?"), corpo de argolas grossas e redondas sobre 6 pares de patas de ferro longas e finas, acima do chão; cabeça de argola com 2 cristais magenta. Não pode ler como o Rastejador de Espinho (baixo, sem patas, espinhos) · ferro escuro sobre chumbo `#4C4A48`, luz rasante branca-fria `#C9C9CB` | idle, andar alto (ondulação das argolas), encolher em mola + investida, impacto e exposto no monólito, ~~erguer + enrolar em espiral~~ cauda em gancho + Rabo de Argola (golpe para trás), dano, morte |
| Garganta da Beira | **Larva Pálida** (`larva_palida`) | **nova** | larva gorda e segmentada, anéis que se abrem ao escavar, mandíbulas de cristal pálido · areia-osso escurecida `#6E6450`, luz pálida de baixo `#D9D2C2` | idle, rastejar, sanfona + bote, enterrar, marca na areia (enterrada), emergir, dano, morte. Também é o lacaio do Pesadelo |

## O que sai de uso (não reaproveitar em nenhum reino)

- Arte e conceito do **Eco Fraturado** (Observatório) e do **Eco do Veio** (Garganta): eram variações do Eco Perdido.
- Conceito do **Espreitador da Névoa** (Floresta): repetia o Espreitador da Fenda, que fica no Veio com o atlas `espreitador_da_fenda` (decisão do usuário, 2026-11-24).
- Conceitos da **Sentinela de Basalto** (Escarpas) e do **Mastim dos Grilhões** (Fendas): repetiam a Sentinela do Pórtico e o Vulto Mudo do Limiar.
- Arte e conceito do **Coro Fraturado** (Observatório; atlas `coro_fraturado`): gramática de Eco (coro de vozes). Entra o Pêndulo Cobrador (emenda Alpha, 2026-11-24).

## Mudanças de silhueta e animação fora da tabela (emenda Alpha, 2026-11-24)

- **Vigia das Escarpas** (chefe, `vigia_coroa_partida`): deixa de ser sentinela de pedra
  humanoide. Vira um pedaço de escarpa arrancado que paira, mais largo no topo, seis olhos de
  cristal na face plana, quatro braços de basalto pendentes como raízes, sem pernas; leitura
  pela sombra. A arte atual do chefe precisa de revisão do art-director.
- **Sineiro Cego** (guarda da Garganta): a arte fica; entram 2 animações novas, Pancada do
  Badalo (sino inclina para trás, badalo no alto) e Zumbido na Areia (sino zune baixo, grãos
  vibram em anel); saem as de anel de projéteis e leque.

## Fora desta lista

As outras ~~31~~ 30 (emenda Alpha, 2026-11-24: o guarda do Observatório entrou na tabela) espécies não mudaram e são exclusivas do seu reino. **Não avaliado:** o estado
da arte delas além dos atlases que existem em `assets/art/runtime/` em 2026-11-24 (essa
contagem fica com a fila `design/art/asset-specs/fila-de-geracao-artes-faltantes.md`).
Os ids novos dependem de uma história de programação: `bioma_fauna.gd` não foi tocado.

> **Revisão de silhueta da Arte, confirmada pela aba de Design (2026-11-24):** as
> descrições do Pêndulo Cobrador e da Lacraia de Elos nas linhas acima ficam superadas
> pelos GDDs de reino e pela fila `design/art/asset-specs/fila-fauna-exclusiva-2026-11-24.md`
> (FE-01 a FE-09): Pêndulo com prumo cônico de cristal maior que o arco, inclinado ~25°,
> bronze oxidado verde-acinzentado; Lacraia com o terço da frente reto e inclinado, pinça
> de dois ganchos e patas grossas. Ajustes só de arte: Íbex mais alto que comprido com
> chifres grandes; Ponteiro largo e diagonal; Larva curta e larga; Rastejador com espinhos
> esparsos; Vigia em ângulos retos com braços como colunas.
