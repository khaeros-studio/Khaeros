# Reino 6 — Observatório Despedaçado

> **Status**: Designed (marco A2)
> **Author**: level-designer (subagente), 2026-11-22, a pedido da aba de Produção (tarefas 48–49)
> **Last Updated**: 2026-11-22 (criação; regra mecânica nova, porque o código não tem mecânica para este reino) · 2026-11-24 (emenda Alpha: Coro Fraturado sai e entra o guarda **Pêndulo Cobrador**; `ponteiro_solto` nos Dados e como lacaio; id `observatorio_despedacado`; não pactuável (decisão 3); Vida fechada (decisão 1); "Altar do Preço"; §9.1 Fórmulas; playtest com número de jogadores)
> **Canon level**: Under Review — toda invenção deste documento é **[PROPOSTA]**; nomes aprovados em `design/narrative/proposta-nomes-9-reinos.md` (§1–§3).
> **Ordem na árvore**: 6 · `d` 4 · `t` 3 · `a` 0 (nó obrigatório) · Profundidade 7 · filho: reino 7
> **Id no código**: ~~`santuario_partido` (mantido, Conteúdo R2-A; "Santuário" sai do texto exibido)~~ **Id de dado**: `observatorio_despedacado` (emenda Alpha, 2026-11-24, decisão 6; `santuario_partido` vira migração na story-015)
> **Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada (salas 0–6 e arena) + playtest com veredito (~~"o jogador explica a Cobrança com as próprias palavras" em ≥ 2 de 3~~ ≥ 3 jogadores sem tutorial; ≥ 2 de 3 explicam a Cobrança com as próprias palavras e o tempo médio em laje fica entre 30% e 60% do combate, AC-R6-10 — emenda Alpha, 2026-11-24) + revisão do CD + Lore Freeze OK.

---

## Summary

O Observatório Despedaçado é a ruína de uma tentativa sem autor de impor um **Domínio**
sobre uma Zona de Beira inteira. O empréstimo venceu. A regra do reino é o **Empréstimo**:
lajes de cristal emprestam força a quem pisa nelas, mas toda laje **cobra** depois de um
tempo. O chefe é o **Credor da Fenda**, o que restou desse Domínio vencido.

## Overview

O reino 6 é o primeiro nó do tier 3 e passagem obrigatória: toda run vencedora entra
nele. Hoje o código não tem mecânica para ele (`chefes.md` R13-A.7, aviso CH10). Este GDD
propõe a regra. Ela nasce do Inviolável IV (*"A realidade pode ser reescrita por um
instante — mas nunca é dada, apenas emprestada, e todo empréstimo vence"*, compilado
mestre) e do Nº 018 §6 ("tentativas de reforçar ou terminar a contenção, nenhuma
documentada com nome").

A regra é **risco com prazo**. O jogador escolhe quando pegar força emprestada e quando
sair antes de pagar. Isso é profundidade que só faz sentido em Khaeros: o mesmo preço que
o Iniciado paga na Expansão de Domínio aparece no chão.

**Alternativa considerada e não adotada:** o "Ambiente Ativo" do Bestiário (ressonância
de Fluxo, fendas entre lajes, refração nas bordas, pilares sintonizáveis) tem quatro
regras soltas e nenhuma cobra nada. Fica dele só o visual das lajes de cristal e dos
pilares. A refração de projéteis nas bordas fica como OQ 3.

---

## 1. Identidade e regra mecânica própria

**Dica de entrada [PROPOSTA]:** "Toda força aqui é emprestada. Saia da laje antes que ela cobre."

**Regra: Empréstimo [PROPOSTA].**

1. **Lajes de Empréstimo (zona contínua).** Toda sala de combate tem
   `lajes_por_sala` (2 em `atrio` e `emboscada`, 3 em `combate_denso` e `elite_guarda`)
   lajes circulares de cristal, raio `laje_raio_px` (150). Âncoras fixas, em frações da
   sala: (0,35; 0,55), (0,65; 0,55), (0,50; 0,32); a ordem de uso sai do fluxo `sala`.
   Uma laje nunca fica a menos de `margem_seguranca_px` (180) da entrada ou das portas
   (WV13). Lajes são chão: não bloqueiam corpos nem projéteis.
2. **Empréstimo.** Com o centro do jogador dentro de uma laje **acesa**: dano causado
   × `emprestimo_mult_dano` (1,20) e Fluxo por acerto × `emprestimo_mult_fluxo` (1,25).
   Um inimigo dentro de uma laje acesa também causa dano × 1,20 (o empréstimo é de quem
   pisa).
3. **Dívida.** Cada passo do jogador numa laje acesa soma 1 à dívida dela. Fora dela, a
   dívida cai 1 por passo. Ao chegar a `divida_vencimento` (180 passos = 3,0 s), a laje
   **vence**.
4. **Cobrança (evento).** A laje vencida mostra um anel que cresce da borda para o centro
   por `cobranca_preparo_s` (0,60 s), canal ambiental (cristal partido, L* ≤ 45, nunca o
   magenta de ataque) e som de vidro tensionado. Depois, a laje **se fecha**: todo corpo
   dentro dela (jogador e inimigos) recebe `dano_cobranca` e a laje fica **apagada** por
   `laje_apagada_s` (8,0 s). Volta acesa com dívida 0.
   - `dano_cobranca = round(dano_ref_chefe × fator_cobranca × dmg_mult(r))` =
     `round(16 × 0,9 × 1,76)` = **25** no reino 6. No inimigo, o mesmo número antes da
     armadura.
   - A Cobrança **não empurra** e não interrompe preparo de inimigo (só dano).
5. **Relógio.** Dívida só conta em combate. Hitstop, pausa e Transição congelam a dívida.
   Sala limpa apaga todas as lajes (sem Cobrança).

**Leitura para o jogador:** a laje acesa brilha em cristal azul-frio; a dívida aparece
como **rachaduras que crescem** do centro para a borda (0% a 100%), visíveis no chão,
sem número no HUD. Com 70% de dívida, a laje começa a soar.

**Pilar(es): Profundidade, Identidade — Evidência de conclusão:** teste gdUnit da dívida
(soma, queda, vencimento em 180 passos, Cobrança de 36 passos, 25 de dano, 480 passos
apagada) verde; captura das rachaduras em 0/50/100%; playtest em que o tempo médio do
jogador em laje fica entre 30% e 60% do combate (nem ignorada, nem obrigatória).

---

## 2. Fauna e encontros

| Espécie (id) | Papel | Custo de onda | Padrão 1 (código) | Padrão 2 [PROPOSTA] | Padrão 3 (guarda) [PROPOSTA] | Liga com a regra |
|---|---|---|---|---|---|---|
| ~~**Eco Fraturado** (`fenda_errante`)~~ | ~~comum~~ | ~~enxame 1,0 (família dos Ecos)~~ | — | — | — | sai: era variação do Eco Perdido do Limiar e usava id e arte da Fenda Errante (emenda fauna exclusiva, 2026-11-24) |
| **Ponteiro Solto** (`ponteiro_solto` · hoje `fenda_errante`) [PROPOSTA] (emenda fauna exclusiva, 2026-11-24) | comum | enxame 1,0 | **Tique Duplo** (`eco_duplo`, 2 disparos, P 0,66 s): o ponteiro trava e treme duas vezes antes de disparar | **Salto de Hora**: teleporte curto de 180 px para dentro de uma laje acesa, se houver (P 0,50 s; sinal: aponta para a laje alvo durante o preparo) | — | busca o empréstimo; o jogador o pune com a Cobrança |
| **Astrolábio Errante** (`acolito_fraturado`) | comum | **pesado 2,0** [PROPOSTA: Vida base 48 → 72, velocidade 162 → 130] | Leque (leque → setor, P 0,66 s) | **Anel de Refração**: circulo r 140, `perto` 160 px, P 0,75 s (substitui o "círculo de selo" da IA: "selo" é reservado) | — | lento: fica na laje até a Cobrança pegá-lo, se o jogador o prender lá |
| **Prisma Partido** (`serafim_estilhacado`) | comum | atirador 1,5 | Leque (leque → setor, P 0,66 s) | **Espiral Curta**: anel de 8 projéteis, P 0,80 s | — | dispara de fora das lajes (a IA evita laje) |
| ~~**Coro Fraturado** ★ (`coro_fraturado`)~~ | ~~guarda~~ | ~~fora do orçamento~~ | ~~Anel de 6 (ring_6 → anel, P 0,82 s)~~ | ~~Leque (setor, P 0,85 s)~~ | ~~**O Eco que Não Concorda**: 3 anéis sucessivos (interno → médio → externo, P 1,00 s); cada anel que passa por uma laje acesa soma 30 passos à dívida dela~~ | sai: gramática de Eco (coro de vozes, "Eco que Não Concorda"), família do Eco Perdido do Limiar (decisão 16, emenda Alpha, 2026-11-24) |
| **Pêndulo Cobrador** ★ (`pendulo_cobrador` · hoje `coro_fraturado`) [PROPOSTA] (emenda Alpha, 2026-11-24) | guarda | fora do orçamento | **Oscilação**: varredura em arco, setor 140°, r 300 px, P 0,85 s; telégrafo: o peso recua até o alto do arco e para no ar; a trajetória acende no canal de telégrafo | **Prumo**: o peso cai a prumo num ponto, circulo r 130 px, `longe` 220 px, P 0,95 s; telégrafo: a corrente estica e range, a sombra cresce no chão. Mira primeiro uma laje acesa com o jogador dentro, se houver | **Contrapeso**: o arco gira e o peso dá uma volta inteira, anel 120–260 px em volta do guarda, P 1,05 s; telégrafo: o arco gira 90° devagar e as lajes no alcance tremem | o Prumo que cai numa laje acesa a faz **vencer na hora** (Cobrança normal, preparo 0,60 s); o Contrapeso soma `pendulo_divida_por_volta` (30 passos) a cada laje acesa que cruza. Pune quem fica emprestando |

- **Padrões novos:** Salto de Hora (Ponteiro), Prumo e Contrapeso (Pêndulo) valem como na tabela — decidido por recomendação (2026-11-24).
- **Classes:** enxame, atirador e pesado (WV12 OK).
- ~~**IA10:** Coro com dois anéis (P 0,82 e 1,00, `|ΔP|` 0,18): OK.~~ **IA10 (emenda Alpha, 2026-11-24):** o Pêndulo tem setor, círculo e anel, três formas diferentes; nenhum par de mesma forma: OK. Todos os telégrafos ≥ 0,85 s (≥ 0,4 s).
- ~~**Epíteto do Coro:** "o Eco que Não Concorda" (proposta de nomes §3). Sai "Cinco Vozes".~~
- **Pêndulo Cobrador — identidade (emenda Alpha, 2026-11-24) [PROPOSTA].** **Nome (Lore
  Freeze):** "Pêndulo" é instrumento de medir, como o Ponteiro, o Astrolábio e o Prisma;
  "Cobrador" é função, não pessoa, e liga o guarda à Cobrança do reino. Sem "selo", "cinco",
  "altar", "santuário", "Ordem", culto ou autor; não é Eco nem voz. **Silhueta:** vertical e
~~pesada embaixo. Um **meio-arco de bronze** partido (de uma esfera armilar) paira no alto e
  dele desce uma **corrente curta**; na ponta, o **peso**: uma esfera de cristal facetado
  presa num aro de bronze, com rachaduras de dívida acesas por dentro. Sem rosto, sem
  membros. Lê-se pela forma de "Y invertido com bola": nada parecido com a Sentinela do
  Pórtico (humanoide), o Ponteiro (agulha), o Astrolábio (discos) ou o Prisma (facetas).~~
  **(emenda Alpha, 2026-11-24, revisão de silhueta da Arte):** vertical e pesada embaixo, **inclinada ~25° mesmo parada**. Um meio-arco partido de **bronze oxidado verde-acinzentado** (nunca dourado) paira no alto; dele desce uma corrente curta e, na ponta, um **prumo cônico de cristal maior que o arco**, com rachaduras de dívida acesas por dentro. Sem rosto, sem membros, sem esfera (a bola lia como letra ou lustre e repetia a do Flagelado de Ferro e o anel do Credor). Mecânica sem mudança.
  **Pilar(es): Identidade, Profundidade — Evidência de conclusão:** AC-R6-11 verde; revisão
  de silhueta pelo art-director; grep de "Eco", "Coro" e "vozes" no texto exibido do guarda
  dá 0.
- **Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** O **Ponteiro Solto** é uma agulha
  longa de bronze escurecido e cristal, ponteiro de um instrumento celeste do observatório que
  ganhou movimento; gira na vertical, com a ponta magenta. Fecha o trio de instrumentos com o
  Astrolábio e o Prisma. O id `fenda_errante` e o atlas `fenda_errante` voltam a ser só da
  Fenda Errante do Limiar (história de programação). **Lacaio do Credor** (§3, *Convocação dos
  Ecos*, e OQ 5): leia **Ponteiro Solto**. O código que hoje invoca Ecos Perdidos (reino 0)
  fere a regra e vira história de programação; o nome do golpe fica para o narrative-director.
  Pilar(es): Identidade — Evidência de conclusão: nenhum Eco nem arte do Limiar em onda ou
  invocação do Observatório.
- **Ondas por orçamento (Câmaras F1-A, `d` 4, `t` 3):**

| Sala | `p` | Orçamento por onda | Ondas | Inimigos típicos (custo médio 1,5) |
|---|---|---|---|---|
| `atrio` | 0 | (3 + 0 + 2) × 1,00 = **5,0** | 1 | 3 |
| `emboscada` | 3 | (3 + 2,7 + 2) × 0,75 = **5,78** | 3 | 3–4 |
| `combate_denso` | 6 | (3 + 5,4 + 2) × 1,30 = **13,52** | 3 | 8–9 |
| `elite_guarda` | 9 | 13,1 × 0,80 = **10,48** (2 ondas) + guarda + 13,1 × 0,50 = **6,55** | 3 | 7, depois guarda + 4 |

---

## 3. Chefe — Credor da Fenda

- **Id:** `arconte_da_fenda` (código). Nome na tela: **Credor da Fenda**. Patamar 4 —
  Chefe de Zona. Levitante, alongado, cortado no torso por uma fenda vertical, seis
  cristais em órbita. "Arconte" e "régio" saem; é **o que restou do empréstimo, não uma
  pessoa**.
- **Pactuável:** **não** ~~na opção B da R9-A (recomendada). Na opção C, sim (com
  `CurseDef` Primordial). Decisão dos Chefes **[a confirmar]**.~~ (decisão 3, emenda Alpha,
  2026-11-24: pactuáveis são só os chefes dos reinos 0, 2 e 5).
- **Vida:** Chefes F8-A, `hp_mult` 3,28 → 2 296 (`vida_rel` 1,00). **Limiares:** `[0,50]`. Fechado pela decisão 1 (emenda Alpha, 2026-11-24).

**4 padrões próprios (Chefes R5-A; nomes de tela [PROPOSTA]):**

| # | Nome na tela | Id | Forma | `exec` | Preparo | Recarga | `dano_mult` | Proj F1→F2 | Leitura |
|---|---|---|---|---|---|---|---|---|---|
| 0 | **Leque do Prazo** | `leque_cinco_juizos` | setor 520 | leque_proj | 0,56 | 1,10 | 1,05 | 5→7 | cinco cristais se alinham à frente |
| 1 | **Sexteto Orbital** (Fase 2: **Cântico da Fenda**) | `sexteto_orbital` | anel 340 | anel_proj | 0,62 | 1,15 | 1,10 | 6→12 | os seis cristais se abrem em hexágono e giram |
| 2 | **Dobra da Laje** | `dobra_altar` | retangulo 115 × 740 | investida_linha | 0,60 | 1,15 | 1,15 | 3→6 | os cristais formam uma cruz; **padrão de arena** (abaixo) |
| 3 | **Convocação dos Ecos** (nome de tela [PROPOSTA] **Convocação dos Ponteiros**, emenda Alpha, 2026-11-24; confirmar com o narrative-director) | `convocacao_ecos` | circulo 280 | invocar_adds | 0,72 | 1,30 | 1,10 | lacaio: ~~Eco Fraturado~~ Ponteiro Solto (`ponteiro_solto`) | os cristais formam um círculo baixo |

- "Cinco Juízos", "Altar", "Reescrita do Santuário" e "Cinco Filosofias" saem do texto
  exibido (Lore Freeze: "cinco" sugere uma das Seis Vozes perdida; "altar" pressupõe culto).
- **Padrão de arena (R13-A.5):** se o retângulo da Dobra da Laje cruzar uma laje acesa,
  a dívida dela vai a 100% e a Cobrança dispara **quando o Credor entra em
  `Recuperacao`** (R13-A.2: sem dois telégrafos de fontes diferentes ao mesmo tempo).
- **Ponto fraco (R13-A.6):** o Credor dentro de uma laje no instante em que ela fecha →
  `exposto` 1,5 s, dano × 1,25, recarga 12 s. O jogador aprende a deixar a dívida subir e
  atrair o chefe para a laje: o devedor vira o cobrador.
- **Fase 2 (≤ 50%):** `TransicaoFase` de 30 passos; a fenda do torso se alarga. Recargas
  × 0,60, andar × 1,15, `variante_f2` (projéteis da coluna F1→F2). `laje_apagada_s` da
  arena × `fator_intervalo_f2` (0,75) = 6,0 s. Preparo nunca encurta.
- **Arena (`ArenaDef`, forma `circular`) [PROPOSTA]:** 2880 × 1620 px (dentro do limite da
  Cena), zoom 1,00. Jogador em (0,50; 0,86); Credor em (0,50; 0,30). **4 Pilares de
  Cristal** (obstáculos r 56) em (0,30; 0,40), (0,70; 0,40), (0,30; 0,70), (0,70; 0,70).
  **4 Lajes de Empréstimo** r 170 em (0,50; 0,55), (0,18; 0,55), (0,82; 0,55) e (0,50;
  0,72). A mais perto do jogador fica a 0,14 × 1620 ≈ 227 px dele, e a central a ≈ 405 px
  do Credor (WV13 pede ≥ 180 px).
  Mecânicas: `lajes_de_emprestimo` (contínua) e `cobranca_laje` (evento, preparo 0,60).

```
  +--------------------------------------------------------------+
  |                     [ PORTAL NORTE ]                         |
  |                  CREDOR (0,50; 0,30)                         |
  |        [P1]                                  [P2]            |
  |                                                              |
  |  (L2)             (L1 central)               (L3)            |
  |                                                              |
  |        [P3]          (L4)                    [P4]            |
  |                                                              |
  |                  JOGADOR (0,50; 0,86)                        |
  +--------------------------------------------------------------+
  [P] Pilar de Cristal (bloqueia)   (L) Laje de Empréstimo (chão)
```

---

## 4. Atmosfera e camadas

Matiz [PROPOSTA] (Art Bible 4.4): ar **azul-gelo apagado** `#6C7F92`, luz-chave
**zenital fria** `#CFE3F0` vinda de uma cúpula aberta que não existe mais, sombra
`#121722`, contraste **médio-alto**, acentos: cristal azul-frio nas lajes acesas e o
magenta da fenda do Credor (L* ≤ 70). Distinção do Limiar (também azulado): aqui o valor
é mais escuro e a luz tem direção (zenital); no Limiar é difusa.

| # | Camada | Conteúdo |
|---|---|---|
| 1 | Fundo / teto de névoa | 3 faixas chapadas; arcos de cúpula partidos contra um céu parado |
| 2 | Névoa distante | anéis de instrumentos gigantes, inclinados e imóveis, sem marcas legíveis |
| 3 | Parede e borda traseira | paredes curvas de pedra com encaixes vazios onde havia cristais; nichos sem nada |
| 4 | Chão de combate | pedra polida plana; lajes de cristal com borda fina; rachaduras da dívida só dentro das lajes |
| 5 | Objetos | pilares de cristal (3 px), anéis de bronze caídos (1,5 px, flanco) |
| 8 | Primeiro plano | lascas de cristal penduradas nos cantos superiores, desfocadas |

**Partículas:** pó que flutua em círculos lentos sobre as lajes acesas; lascas que caem
quando uma laje fecha. Cada sala mais funda escurece um passo.

---

## 5. Música e ambiência

- **Ambiente:** zumbido de cristal em nota sustentada; rangido de metal de anéis que
  ainda tentam girar.
- **Combate:** pulso de 100 BPM em sinos graves e cordas em harmônicos; sem coro com
  texto.
- **Empréstimo:** pisar numa laje acesa abre um filtro (o som fica mais brilhante); com
  70% de dívida entra um tique de vidro em colcheias, que acelera até o vencimento. É o
  aviso sonoro da Cobrança (acessibilidade).
- **Cobrança:** vidro que se fecha seco; silêncio de 0,2 s depois.
- **Chefe:** o Cântico da Fenda (Fase 2) entra como camada de vozes **sem palavras e
  desafinadas entre si** — ~~eco do "Eco que Não Concorda",~~ sem número de vozes definido (emenda Alpha, 2026-11-24: o Coro saiu).
- **Pêndulo Cobrador (emenda Alpha, 2026-11-24):** tique-taque grave de metal no ritmo da Oscilação; no Prumo, a corrente range e o tique para.
- **Pós-chefe:** o zumbido de cristal para pela primeira vez no reino.

---

## 6. Eventos e segredos

| # | Nome [PROPOSTA] | Tipo | Onde | Regra | Recompensa |
|---|---|---|---|---|---|
| 1 | **Prazo Curto** | evento de sala | `emboscada` (50% das seeds, fluxo `sala`) | as lajes começam com 50% de dívida | aprende-se a não entrar por reflexo |
| 2 | **Instrumento Parado** | segredo | `santuario_cura` | um anel de bronze no flanco; interagir 3 vezes o alinha com a luz zenital; uma faixa de luz aponta para um nicho vazio da parede | registro de Codex "Instrumento sem dono" |
| 3 | **Laje que Já Cobrou** | evento | `altar_preco` | uma laje apagada no centro, sem efeito; ao lado, ~~o altar de pacto~~ o **Altar do Preço** (Portas R14-A; decisão 2, emenda Alpha, 2026-11-24) — leitura: o preço já foi pago por alguém | narrativa ambiental, sem recompensa |
| 3b | **Altar do Preço no Observatório** — decidido por recomendação (2026-11-24) | regra de sala | `altar_preco` | só a barganha comum (Portas R14-A: −15% da Vida máxima por bênção Rara). **Nenhuma laje ativa**: sem Empréstimo, dívida nem Cobrança; a laje apagada é decoração. Motivo: a dívida só conta em combate (§1.5) e a sala é pacífica | a da R14-A |
| 4 | **Eco do Observatório** | monólito de eco | `atrio`, `santuario_cura`, `altar_preco` | os 3 ecos do reino | registro de Codex |
| 5 | **Dívida Herdada** | evento de elite | `elite_guarda` | ao entrar, a laje mais perto do guarda já está a 70% | o jogador pode atrair ~~o Coro~~ o Pêndulo Cobrador (emenda Alpha, 2026-11-24) para ela |

- **Pilar(es): Rejogabilidade, Profundidade — Evidência de conclusão:** evento 1 aparece
  em ≈ 50% de 20 seeds; ≥ 1 de 3 jogadores acha o segredo 2 sem dica.

---

## 7. Layout e pacing

| Sala | Vestimenta do reino [PROPOSTA] | Lajes | Intensidade | Tempo-alvo |
|---|---|---|---|---|
| 0 `atrio` | salão de cúpula partida; 2 lajes longe da entrada | 2 | 2 | 10–25 s |
| 1 `emboscada` | galeria estreita de instrumentos caídos; Prazo Curto | 2 | 3 | 15–35 s |
| 1 `santuario_cura` | nicho de observação; Instrumento Parado | 0 | 0–1 | 5–20 s |
| 2 `combate_denso` | anel central de instrumentos | 3 | 4 | 25–60 s |
| 2 `altar_preco` | Laje que Já Cobrou | 0 (decorativa) | 0–1 | 5–20 s |
| 3 `elite_guarda` | plataforma ~~do Coro~~ do Pêndulo (emenda Alpha, 2026-11-24); Dívida Herdada | 3 | 4 | 30–60 s |
| 4 `camara_chefe` | arena circular, 4 pilares, 4 lajes | 4 | 5 | 60–150 s |

**Flow:** lajes em diagonal em relação à linha entrada → portas, para que o caminho
natural passe **perto** delas, nunca dentro (entrar é escolha). A luz zenital cai nas
lajes acesas: elas são o ponto mais claro do chão e puxam o olho.

```
5 |                                   ######
4 |                 ####   #####      ######
3 |        ####     ####   #####      ######
2 | ####   ####     ####   #####      ######
  +--------------------------------------------
    átrio  embosc.  denso  elite      chefe  -> portal (reino 7)
```

**Tempo estimado do reino:** 3–5 min sem o chefe; 4,5–7,5 min com ele.

---

## 8. Narrativa ambiental (Lore Freeze)

**Mostra:** um lugar construído para olhar e medir, inteiro voltado para cima; instrumentos
parados no meio do movimento; encaixes vazios; lajes de cristal com rachaduras que se
repetem em todas as salas, como se o mesmo preço tivesse sido cobrado muitas vezes.

**Proibido aqui:**
- **sem autor:** nenhuma Ordem, Mestre, Doutrina, nome, assinatura ou "ambição" de alguém
  (proposta de nomes §1 reino 6). A tentativa existiu; quem tentou, não se diz;
- nada de "Santuário" no texto exibido (no cânone, Santuário é nó de alívio);
- nada de "cinco" vozes, filosofias ou domínios (Inviolável V); nada de sexta voz raspada;
- o gancho do Bestiário "lascas que refletem o que há além do quarto círculo" **sai**: a
  Garganta é o fim do que se mostra e nada aponta para além dela;
- nenhum texto legível nos instrumentos; marcas só como desgaste.

**Linha de cânone:** *Observatório Despedaçado — Zona de Beira — ruína de uma tentativa
sem autor de impor um Domínio sobre a Beira; o empréstimo venceu.* `Canon level: Under
Review`. **Resposta verdadeira (interna):** a tentativa usou o lugar como foco para
estender um Domínio por tempo indefinido; o prazo venceu para o lugar inteiro, e as lajes
repetem a devolução sem fim. O Credor é a forma que essa devolução tomou.

---

## 9. Dados (`RegionDef`)

| Campo | Valor | Fonte |
|---|---|---|
| `id` | ~~`santuario_partido`~~ `observatorio_despedacado` (emenda Alpha, 2026-11-24, decisão 6) | Conteúdo R2-A |
| `ordem` / `tier` / `d` / `a` | 6 / 3 / 4 / 0 | Run R10-A |
| `conexoes` | [`fendas_cinzentas`] | Run R10-A |
| `hp_mult` / `dmg_mult` | 3,28 / 1,76 | Run F4-A (código 3,30 / 1,75) |
| `fragmentos_chefe` | ~~2~~ **1** | ~~Run F2-A~~ Economia F3-A (corrigido em 2026-11-29) |
| `comuns` | ~~`fenda_errante`~~ `ponteiro_solto`, `acolito_fraturado`, `serafim_estilhacado` (emenda Alpha, 2026-11-24) | §2 |
| `guarda` | ~~`coro_fraturado`~~ `pendulo_cobrador` (emenda Alpha, 2026-11-24) | §2 |
| `chefe` / `arena_chefe` | `arconte_da_fenda` / `arena_observatorio` [PROPOSTA] | §3 |
| `mecanicas` | `lajes_de_emprestimo` (contínua), `cobranca_laje` (evento, preparo 0,60) [PROPOSTA] | §1 |
| `camera_zoom_sala` | 1,00 (código usa 1,12 nas regiões antigas: OQ 4) | Câmera R13-A |
| `arena_escala` | 1,00 | Câmaras F7-A |
| `paleta` | `paleta_observatorio` (névoa `#6C7F92`, luz `#CFE3F0`, sombra `#121722`; demais do código) | §4 |
| `props` | anel de bronze caído, pedestal vazio, lasca de cristal | Câmaras R5b-A |
| `posicao_arvore` | (0,50; 0,30) | código |
| chaves | `REGION_SANTUARIO_PARTIDO_NAME/SUBTITLE/HINT`; subtítulo [PROPOSTA] "A Cúpula Sem Céu" (sai "Observatório Estrelado") | Conteúdo R7-A |

**Tuning knobs [PROPOSTA]:**

| Knob | Inicial | Faixa | Efeito / risco |
|---|---|---|---|
| `laje_raio_px` | 150 (arena 170) | 120–200 | < 120: não cabe um combate dentro |
| `emprestimo_mult_dano` | 1,20 | 1,10–1,35 | > 1,35: a sala vira "ficar na laje" |
| `emprestimo_mult_fluxo` | 1,25 | 1,00–1,50 | conversa com o Selo F8 (Ultimate não ganha carga: só círculos) |
| `divida_vencimento` | 180 passos | 120–300 | < 120: impossível lutar dentro |
| `cobranca_preparo_s` | 0,60 | 0,60–0,90 | < 0,60 viola R13-A.3 |
| `fator_cobranca` | 0,9 | 0,6–1,2 | > 1,2: Cobrança mais forte que golpe de chefe |
| `laje_apagada_s` | 8,0 | 6–12 | < 6: sem respiro |
| ~~`coro_divida_por_anel`~~ | ~~30 passos~~ | ~~15–60~~ | ~~> 60: Coro força Cobrança imediata~~ — sai com o Coro (emenda Alpha, 2026-11-24) |
| `pendulo_divida_por_volta` (emenda Alpha, 2026-11-24) | 30 passos | 15–60 | > 60: o Contrapeso força Cobrança imediata em toda laje |
| `pendulo_prumo_vence_laje` (emenda Alpha, 2026-11-24) | `true` | `true`/`false` | `false`: o Prumo perde a ligação com a regra (só dano) |

### 9.1 Fórmulas (emenda Alpha, 2026-11-24)

Regras numéricas que este GDD já define, juntas num lugar. Passo = 1/60 s.

**F-R6-1. Dívida.** Por passo: `divida = divida + 1` com o centro do jogador na laje
acesa; `divida = max(0, divida − 1)` fora dela. Vence em `divida ≥ divida_vencimento`
(180). Exemplo: 120 de dívida, 60 passos fora → 60; vence 120 passos depois (AC-R6-02).

**F-R6-2. Empréstimo.** `dano_final = dano × emprestimo_mult_dano` (1,20) e
`fluxo_final = fluxo × emprestimo_mult_fluxo` (1,25), um só por fonte, antes dos outros
modificadores. Exemplo: 20 → 24 (AC-R6-03).

**F-R6-3. Cobrança.** `dano_cobranca = round(dano_ref_chefe × fator_cobranca ×
dmg_mult(r))` = `round(16 × 0,9 × 1,76)` = **25**. Preparo: `cobranca_preparo_s × 60` =
36 passos. Apagada: `laje_apagada_s × 60` = 480 passos (arena na Fase 2: × 0,75 = 360).

**F-R6-4. Pêndulo Cobrador.** Contrapeso: `divida = min(divida_vencimento, divida +
pendulo_divida_por_volta)` por laje acesa cruzada. Prumo numa laje acesa:
`divida = divida_vencimento` (vence no passo do impacto).

**F-R6-5. Orçamento de onda.** Câmaras F1-A com `d` 4, `t` 3 (tabela do §2):
`orcamento = (3 + 0,9 × p + 2) × k_modelo`. Exemplo: `combate_denso`, `p` 6 →
`(3 + 5,4 + 2) × 1,30 = 13,52`.

**F-R6-6. Vida do chefe.** `vida_chefe = round(700 × vida_rel × hp_mult(6))` =
`round(700 × 1,00 × 3,28)` = **2 296** (decisão 1).

**F-R6-7. Ponto fraco.** `exposto` = 90 passos, dano × 1,25, recarga 720 passos.

**F-R6-8. Fragmento do chefe.** `frag_chefe = base_chefe` = **1** (corrigido em 2026-11-29) (Economia
F3-A, citada pela Run).

---

## Edge Cases

- **Jogador entre duas lajes que se tocam:** só a laje que contém o centro do jogador
  conta (as âncoras impedem sobreposição; a validação recusa lajes sobrepostas).
- **Esquiva durante a Cobrança:** a invulnerabilidade da esquiva evita o dano (P3).
- **Laje vence com o jogador fora:** a Cobrança acontece mesmo assim e pode pegar
  inimigos (é a jogada de isca).
- **Inimigo nasce sobre laje:** permitido; o candidato de nascimento não testa laje.
- **Sala limpa com laje em Cobrança:** a Cobrança é cancelada sem dano.
- **Chefe em `TransicaoFase` dentro da laje que fecha:** sem `exposto` (R13-A.6); dano
  ignorado pela invulnerabilidade da transição.
- **Duas Cobranças ao mesmo tempo (duas lajes vencidas):** permitido nas salas comuns;
  na arena, a segunda espera o fim da primeira (um telégrafo ambiental por vez).
- **Bônus de dano empilhado com bênçãos:** o `emprestimo_mult_dano` entra como
  multiplicador de fonte ambiental no Modificadores (um só por fonte; não empilha com outra laje).

## Dependencies

| Sistema | Direção | O quê |
|---|---|---|
| `chefes.md` | pede | fecha a linha `chefe_reino_6` da tabela R13-A (mecânica, padrão de arena, ponto fraco); ~~R9-A define pactuável~~ não pactuável (decisão 3, emenda Alpha, 2026-11-24) |
| `camaras-e-ondas.md` | pede | âncoras de laje no fluxo `sala`, sem mover pilares (R5-A) |
| `ia-de-inimigos-e-elites.md` | pede | padrões 2 e 3 (§2), Astrolábio pesado, IA que procura/evita laje; **guarda novo `pendulo_cobrador`** com Oscilação, Prumo (mira laje acesa) e Contrapeso (emenda Alpha, 2026-11-24) |
| `design/levels/fauna-exclusiva-arte-nova.md` | pede | conceito e atlas do Pêndulo Cobrador (emenda Alpha, 2026-11-24) |
| `modificadores-e-atributos.md` | pede | fonte ambiental de dano e de Fluxo |
| `selo-e-fluxo.md` | conversa | Fluxo × 1,25 em laje não toca a Carga do Selo |
| `conteudo-orientado-a-dados.md` | pede | ids `lajes_de_emprestimo`, `cobranca_laje`, `ArenaDef arena_observatorio` |
| `run-e-regioes.md` | depende | `d`, `t`, multiplicadores |
| narrativa / Bestiário | pede | retirar "Ordem", "cinco filosofias", "sexta voz" e o gancho além do quarto círculo |

## Acceptance Criteria

- **AC-R6-01:** **GIVEN** o jogador numa laje acesa, **WHEN** fica 180 passos, **THEN** a
  laje vence, telegrafa 36 passos e fecha causando 25 de dano a todos dentro.
- **AC-R6-02:** **GIVEN** 120 de dívida, **WHEN** o jogador sai por 60 passos e volta,
  **THEN** a dívida é 60 e a laje vence 120 passos depois.
- **AC-R6-03:** **GIVEN** um golpe de 20 dentro da laje acesa, **WHEN** acerta, **THEN**
  causa 24 antes dos outros modificadores.
- **AC-R6-04:** **GIVEN** a laje fechada, **WHEN** passam 480 passos, **THEN** volta acesa
  com dívida 0.
- **AC-R6-05:** **GIVEN** o Credor dentro de uma laje que fecha fora de `TransicaoFase`,
  **WHEN** a Cobrança resolve, **THEN** fica `exposto` 90 passos e recebe dano × 1,25.
- **AC-R6-06:** **GIVEN** a Dobra da Laje cruzando uma laje acesa, **WHEN** o Credor entra
  em `Recuperacao`, **THEN** a Cobrança dispara nesse passo, não antes.
- **AC-R6-07:** **GIVEN** a catalogação, **WHEN** valida, **THEN** CH10 não avisa mais
  para o reino 6; WV12, IA9, IA10 com 0 erros.
- **AC-R6-08 (visual):** captura das rachaduras de dívida em 0/50/100% e de cada sala.
- **AC-R6-09 (Lore):** texto exibido do reino sem "Santuário", "Arconte", "Ordem",
  "cinco" ou "Serafim" ~~.~~, "Coro" ou "Eco Fraturado" (emenda Alpha, 2026-11-24).
- **AC-R6-10 (Playtest; emenda Alpha, 2026-11-24):** **GIVEN** 3 jogadores sem tutorial,
  **WHEN** terminam o Observatório, **THEN** ≥ 2 de 3 explicam a Cobrança com as próprias
  palavras e o tempo médio em laje fica entre 30% e 60% do combate.
- **AC-R6-11 (F-R6-4; emenda Alpha, 2026-11-24):** **GIVEN** o Pêndulo Cobrador e uma laje
  acesa com 40 de dívida, **WHEN** o Prumo cai nela, **THEN** a dívida vai a 180 e a
  Cobrança telegrafa 36 passos; **WHEN** o Contrapeso cruza outra laje com 40, **THEN** ela
  vai a 70. Todos os preparos do guarda ≥ 0,85 s.

## Open Questions

1. A regra do Empréstimo é nova: **precisa de validação do usuário** antes da produção
   (é a primeira regra do reino que não vem do código).
2. ~~Pactuável: depende da R9-A (B: não; C: sim).~~ **Fechada:** não pactuável (decisão 3, emenda Alpha, 2026-11-24).
3. Refração de projéteis nas bordas (Bestiário): entra como evento raro ou sai?
4. `camera_zoom_sala` 1,00 contra 1,12 das regiões antigas do código.
5. **Fechada — decidido por recomendação (2026-11-24):** id definitivo `ponteiro_solto`. Lacaio do Credor = ~~Eco Fraturado~~ Ponteiro Solto (1º comum; emenda Alpha, 2026-11-24); o código invoca "Ecos Perdidos" (reino 0) e vira história de programação.
6. **Pêndulo Cobrador (emenda Alpha, 2026-11-24):** nome e silhueta [PROPOSTA] pedem o aval do usuário (Lore Freeze) e do art-director.
