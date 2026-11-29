# Portas e recompensas

> **Status**: Approved (emenda Alpha aprovada pelo usuário em 2026-11-22)
> **Status anterior**: Approved (2026-11-11; emenda Pactos aprovada pelo usuário em 2026-11-16)
> **Author**: usuário + Claude (design-system, modo Lean; emenda Alpha: level-designer, 2026-11-22)
> **Last Updated**: 2026-11-24 (emenda Alpha, revisão final: `orcamento_portas_run` 4 na `RewardTable` com regra e AC-PR-50; `fragmentos_por_urna` sai (dono é a Economia); altar vira **Altar do Preço** (`altar_preco`), a porta mostra só o símbolo, OQ 13 e 15 fechadas; ícone de cura = broto de duas folhas; pool de bênçãos pela decisão 4, OQ 14 fechada); 2026-11-22 (emenda Alpha, tarefas 30–33: portas pelo grafo e portais de reino, o que a porta mostra por tipo de sala, revelação do grafo e contrato com o HUD, urnas proibidas e altar na `RewardTable`); 2026-11-18 (consolidação de decisões aprovadas em 2026-11-16); 2026-11-15 (emenda Pactos: R1-P, R2-P passo 2b, R6-P, R9-P, R12-P, F1-P, F3-P, Edge Cases, Dependencies e AC-PR-26 a AC-PR-37)
> **Last Verified**: 2026-11-11
> **Implements Pillar**: P2 *A Beira cobra* (escolher uma porta custa as outras); P4

> **Nota (2026-11-11, Economia de Fragmentos):** pendente: `creditar(porta, n)` devolve o efetivo; Portas segue dona de `fragmentos_base`/`fragmentos_passo_prof`. ("Morte vence a limpeza" feito em 2026-11-12, R2 e AC-PR-23.)

> **Nota (2026-11-11, Bênçãos):** pendente: R3 passa a pedir com `pedir_oferta(região, índice_câmara)`, trata `oferta_ja_aberta` e `sem_bencao`, e consulta `restantes()` para tirar o peso da porta de bênção com pool 0; "3 ofertas" significa 3 cartas.

> **Nota (2026-11-11, Telemetria local):** pendente: evento de porta escolhida com `tipo` e `opcoes` (tipos oferecidos).

> **Nota (2026-11-13):** Provação > 0 como erro agora é a regra PV7 (validação da `RewardTable`).

> **Decisões do usuário (2026-11-12) aplicadas:** ~~a câmara de índice 5 do Limiar não dá recompensa (só a vitória, Run R4); a porta depois do índice 4 é forçada `ultima`;~~ (substituído pela emenda Pactos, ver R1-P); 3 escolhas livres (depois dos índices 0, 1 e 3); recompensas concedidas nos índices 1, 2 e 4; o `p_max` é das Câmaras (R3).

## Summary

**Portas e recompensas** decide o que cada câmara dá ao ser limpa (bênção, 2 ou 3
Fragmentos, ou 30% de cura) e quais portas aparecem depois: 2 ou 3 portas de tipos
**distintos**, cada uma mostrando a recompensa da próxima câmara. A primeira câmara
da run dá uma bênção. Entrar numa porta custa as outras (P2). Dona da `RewardTable`,
do fluxo `portas` (consumo fixo) e da curva de Fragmentos por porta.

**(emenda Alpha, 2026-11-22)** Na árvore, ~~2 ou 3 portas~~ o número de portas vem do
**grafo de salas** (1 ou 2) e a sala do chefe abre **1 ou 2 portais de reino** (R6-A).
A porta mostra o **tipo da sala** de destino e, se ela for de combate, a recompensa
sorteada (R8-A). As Portas passam a ser donas da **revelação do grafo** e do contrato
`estado_grafo()` com o HUD (R13-A). Urnas não dão Fragmentos; o altar entra na
`RewardTable` como barganha (R14-A).

> **Quick reference** — Layer: `Feature` · Priority: `MVP` · Key deps: `Câmaras e ondas, RNG com seed, Conteúdo orientado a dados`

## Overview

> `game-designer` e `economy-designer` não consultados nesta seção: modo Lean.

**Portas e recompensas** decide o que cada câmara dá ao ser limpa e quais portas
o jogador vê depois. A porta mostra a **recompensa da próxima câmara** (Hades): o
jogador escolhe um destino e, ao limpá-lo, recebe o que a porta prometia. No MVP
há três tipos: **bênção** (3 ofertas de Tradição), **Fragmentos** (2 ou 3) e
**cura** (30% da Vida máxima). A primeira câmara da run sempre dá uma bênção.

- **Quantas portas:** 2 (70%) ou 3 (30%); só 1 antes do santuário (cura), do
  chefe (bênção) e da última câmara jogável (`ultima`, sem recompensa).
- **Quais:** tipos **distintos** na mesma escolha (sorteio ponderado 3/2/1 sem
  reposição); com 3 portas, os três tipos aparecem.
- **Ordem ao limpar:** a recompensa da câmara, depois a Bênção (se for o caso),
  depois as portas.
- **Dono dos números:** a `RewardTable` (pesos, chance de 3 portas, Fragmentos e
  cura por porta). As Câmaras cuidam do estado, da posição e da interação das
  portas.

A **fantasia** é a de escolher o próprio destino com o preço à vista: cada porta
promete uma coisa, e entrar numa delas é abrir mão das outras (P2). Quem precisa
de Vida entra pela cura; quem quer ficar mais forte, pela bênção; quem poupa,
pelos Fragmentos.

As regras seguem o cânone (`engine.ts:394–416`, `:467–508`, `:231`), convertido,
com três decisões do usuário (2026-11-11): tipos distintos na mesma escolha
(fecha a D-N2); a primeira câmara dá uma bênção; o Altar de Provação fica
fora do MVP (Câmaras OQ 5). Sem este sistema a run não teria recompensa nem
escolha de caminho.

> **→ vira ADR:** como a recompensa pendente e as portas são guardadas no estado
> da run, e a integração com a Tela de bênção (pausa do mundo e retorno).

## Detailed Design

### Core Rules

> `game-designer` e `economy-designer` não consultados nesta seção: modo Lean. As
> regras seguem o cânone (`engine.ts:231`, `:394–416`, `:467–533`), com a
> profundidade p das Câmaras (só combate, Câmaras R3).

**R1. Tipos de recompensa** (tokens do Conteúdo R8): `bencao`, `fragmentos` e
`cura`; `provacao` é **reservado** (Alpha, Câmaras OQ 5). Cada câmara de combate
tem **uma** recompensa, que é a da porta escolhida na câmara anterior; a **primeira
câmara da run** tem `bencao` (decisão do usuário, 2026-11-11; cânone). **Exceção
(decisão do usuário, 2026-11-12):** a última câmara jogável da região (no Limiar, a de
índice 5) **não dá recompensa**: limpá-la só dá a vitória (+15 Fragmentos,
`fragmentos_vitoria`, Economia; Run R4).

**R2. Conceder** (ao receber `camara_limpa(p, tipo)` das Câmaras, fase Limpa). Em
ordem:
0. **morte vence a limpeza:** se `jogador_morreu` e `camara_limpa` chegam no mesmo
   passo, as Portas **não creditam** nada (nem recompensa, nem Fragmentos, nem
   pedido de oferta); a Run encerra com morte;
1. se o tipo da câmara é `santuario`: nenhuma recompensa (a cura de 40% já foi
   dada na entrada; Câmaras R12); vai ao passo 3;
1b. se a câmara é a última jogável da região (índice 5 no Limiar): nenhuma
   recompensa; a Run responde `fim_da_run` (vitória, +15) e **não há porta**
   (Run R4);
2. concede a recompensa da câmara (R3 a R5), emitindo `recompensa(tipo,
   quantidade)`; se for bênção, as Portas chamam `pedir_oferta(região, índice da
   câmara limpa)` na Bênçãos e **não abrem a tela** (a Bênçãos e a Tela de bênção
   abrem, e o mundo para até a escolha; Pipeline R2); `bencao_escolhida` só chega
   depois de `tela_fechada`, e só então vai ao passo 3;
3. pede às Câmaras que abram as portas (R6 a R8).

No chefe (reservado), a recompensa é a do chefe (Run e regiões) e não há portas.
*(Ver R1-P e R2-P: o chefe entra no MVP como última câmara jogável, índice 6; o
índice 5 vira câmara comum; passo 2b no encontro de pacto.)*

**R3. Bênção.** Pede ao GDD de Bênçãos **3 ofertas** (fluxos `bencaos` e
`raridade`). Se não restar nenhuma bênção por tomar, a recompensa **vira
Fragmentos** (R4, cânone).

**R4. Fragmentos.** Quantidade = `fragmentos_base + floor(p / fragmentos_passo_prof)`
= 2 + floor(p / 3), com p da câmara **que acabou de ser limpa**: 2, 2, 2, 3, 3
nas câmaras de combate p 0 a 4. É a quantidade que a porta mostrou (R8). Entra na conta da run (Economia de Fragmentos).

**R5. Cura.** Quantidade = `round(Vida_max × cura_pct)` (30%: 30 com a Lâmina, 24
com a Ressonância), limitada à Vida máxima. A cura é dada mesmo com a Vida cheia
(a porta já foi escolhida).

**R6. Quantas portas.** Depende da **próxima câmara** (da `RegionDef`, via Run):
- próxima é de **combate**: `n` = 3 com chance `chance_3_portas` (0,3), senão 2;
- próxima é o **santuário**: 1 porta, `santuario` (a cura de 40% é a recompensa;
  não sorteia nem consome o fluxo);
- próxima é o **chefe** (reservado): 1 porta, `chefe` (não sorteia);
- a próxima é a **última câmara jogável** (no Limiar, a de índice 5; a porta é a
  depois do índice 4): 1 porta, `ultima`, **sem ícone de recompensa** (a câmara não
  dá recompensa); não sorteia e consome **0 reais** do fluxo `portas`.
*(Ver R6-P: no Limiar com chefe, a porta depois do índice 4 é livre e a depois do
índice 5 é a forçada `chefe`.)*

**R7. Quais tipos** (decisão do usuário, 2026-11-11: tipos distintos). O fluxo
`portas` usa a chave (`portas`, região, **índice da câmara na região**, santuário e chefe incluídos; Câmaras R3, RNG): a escolha feita ao limpar a câmara de índice i usa a chave de i, e não p. Consome **sempre 4 reais** por escolha de combate (RNG R4b):
- `u0` decide `n` (R6);
- `u1`: 1º tipo, ponderado por `pesos` (bênção 3, Fragmentos 2, cura 1);
- `u2`: 2º tipo, ponderado entre os que restam;
- `u3`: consumido e **não usado** (o 3º tipo é o que sobra), para o consumo ser
  fixo.

As portas usam os `n` primeiros tipos, **na ordem sorteada, da esquerda para a
direita**. Com 3 portas aparecem os três tipos. Tipos com peso 0 não saem.

**R8. O que a porta mostra.** O tipo (ícone) e a quantidade: "+2 ou +3
Fragmentos", "+30% de Vida" e "bênção (3 ofertas)". Entrar numa porta custa as
outras: o preço (P2) é o caminho que se deixa para trás. Mestre por porta é do
GDD de Mestres ofertantes (Vertical Slice).

**R9. Escolha.** As Câmaras entregam `porta_escolhida(i)` (Câmaras R13); este
GDD guarda o tipo como a recompensa da próxima câmara e o entrega à Run. A porta
`santuario` e a `chefe` não carregam recompensa de porta.

**R10. `RewardTable`** (Conteúdo R1).

| Campo | Valor inicial | Cânone |
|---|---|---|
| `pesos` | bênção 3, Fragmentos 2, cura 1, Provação 0 (reservado) | `[boon×3, fragments×2, heal]` |
| `chance_3_portas` | 0,3 | `nextRandom < 0,3` |
| `fragmentos_base` | 2 | `2 + …` |
| `fragmentos_passo_prof` | 3 | `floor(depth / 3)` |
| `cura_pct` | 0,3 | `HEAL_REWARD` 0,3 |
| `primeira_recompensa` | `bencao` | `enterRoom(..., "boon")` |
| `provacao_prof_min` / `provacao_repetida_vira` | 2 / `bencao` (reservados) | `TRIAL_MIN_DEPTH` 2 |

A cura do santuário (40%) é do `RoomTuning` das Câmaras, **não** da `RewardTable`
(dono único; edição pequena no Conteúdo).

**R11. Injeção.** Recebe por injeção: `RewardTable`, `camara_limpa` e
`porta_escolhida` das Câmaras, a próxima câmara e o tipo (Run), o fluxo `portas`,
a Vida do jogador e a conta de Fragmentos. As ofertas vêm do GDD de Bênçãos. Os
testes montam tudo em memória.

#### Regras da emenda Pactos (emenda Pactos, 2026-11-15)

> Pedidas por `vinculo-e-pactos.md` (V4, V9, V12, V41), `chefes.md` (R9, F6),
> `run-e-regioes.md` (R3-P, R4-P, F2-P, OQ 10) e `camaras-e-ondas.md` (R11-P,
> R13-P, R18-P). O texto antigo fica; onde diverge, vale a regra "-P".

**R1-P. Última câmara jogável = chefe.** No Limiar com 7 câmaras (Run R3-P), a
**última câmara jogável é o chefe (índice 6)**. A exceção da R1 ("não dá
recompensa") passa a valer para ele. O **índice 5 vira câmara de combate comum**
(Run R3-P / OQ 10 da Run): tem a recompensa da porta escolhida
depois do índice 4. A primeira câmara continua `bencao`. Os Fragmentos do chefe
(`creditar(chefe, 6)`, ou 0 se pactuado) são dos Chefes (F6), **não** destas
Portas.

**R2-P. Conceder com encontro e chefe.** A R2 passa a ser:
0. morte vence a limpeza (sem mudança);
1. santuário: nenhuma recompensa; vai ao passo 3 (sem mudança);
1b. **última câmara jogável (o chefe, índice 6, tipo `chefe`):** nenhuma
   recompensa, nenhum `pedir_oferta`, nenhuma porta; a Run responde `fim_da_run`
   (Run R4-P). Isso vale para `camara_limpa(4, chefe)` venha ele do abate ou da
   escolha Pactuar/Exorcizar (Câmaras R18-P). As Portas não leem a escolha;
2. concede a recompensa da câmara (R3 a R5); bênção espera `tela_fechada` (sem
   mudança);
2b. **encontro de pacto (contrato V41):** as Portas consultam Vínculo e pactos
   `encontro_aguardando()`. Se é verdadeiro (acuada em `Aguardando`), as Portas
   entram em **Aguardando pacto** e só seguem ao passo 3 ao receber
   `pacto_resolvido`. Se é falso (sem encontro, ou acuada em `Fugiu`), seguem na
   hora. Se `pacto_resolvido` já chegou antes de o passo 2b rodar, ele é lembrado
   e o passo 2b segue na hora;
3. pede às Câmaras que abram as portas (R6-P a R8).

A ordem é sempre: **recompensa → (Bênção) → pacto → portas**. O jogador não perde
a recompensa nem o encontro: as portas ficam fechadas enquanto a acuada espera
(Câmaras R11-P).

**R6-P. Portas no Limiar com chefe.** Substitui a 4ª linha da R6 para o Limiar:
- depois do **índice 4** (próxima é o índice 5, combate): **escolha livre**,
  `n` = 2 ou 3, sorteio da R7 com a chave do índice 4 (4 reais);
- depois do **índice 5** (próxima é o chefe): **1 porta forçada `chefe`**, sem
  ícone de recompensa de porta (mostra o símbolo do chefe), sem sorteio, **0 reais**;
- depois do **índice 6**: nenhuma porta (R2-P 1b).
A porta `ultima` fica para uma região futura cuja última câmara jogável não seja
chefe. No MVP nenhuma região a usa.

**Escolhas livres no Limiar:** depois dos índices **0, 1, 3 e 4** (`k = 4`, F3-P).
Forçadas: depois do 2 (`santuario`) e do 5 (`chefe`).

**R9-P. Porta `chefe`.** Não carrega recompensa de porta (R9). A recompensa do
chefe é o desfecho dos Chefes (F6: 6 Fragmentos no abate e no Exorcizar, 0 no
Pactuar) mais a vitória da Run (+15). A porta mostra o símbolo do chefe e
nenhuma quantidade: o preço do Pactuar (perder os 6) é mostrado
na tela da escolha (Vínculo V18), não na porta.

**R12-P. Encontro não muda a porta.** A câmara do encontro (índice 1 ou 2; **emenda
Alpha, 2026-11-24:** na árvore, uma câmara de combate comum do reino 0, Vínculo V4) recebe
a recompensa da porta como qualquer câmara de combate (Vínculo V4). O encontro
**não** consome o fluxo `portas`, não muda os pesos e não muda o número de portas
depois dela. Quem vê a câmara do encontro na porta não sabe que há encontro: a
porta mostra só a recompensa.

**R11-P. Injeção.** A R11 ganha: a consulta `encontro_aguardando()` e o evento
`pacto_resolvido` de Vínculo e pactos.

#### Regras da emenda Alpha (emenda Alpha, 2026-11-22)

> Pedidas por `tarefas-alpha-gdds.md` (tarefas 30–33) e `run-e-regioes.md` (R3-A,
> R10-A, F2-A). O texto antigo fica; onde diverge, vale a regra "-A". A regra do
> **minimapa no HUD** (tamanho, escala de acessibilidade, posição) é do `hud.md`
> (tarefa 38); aqui ficam só a revelação e o contrato. Estado do código descrito, não
> editado: `mapa_masmorra.gd` (`portas_da_sala_atual`, portal único "PRÓXIMO REINO",
> `resumo_minimapa` com todas as salas), `game_session.gd` (altar: −18 de Vida, +22%
> de dano, +15% de crítico) e `main.gd` (urna: +3 Fragmentos creditados como `porta`).
>
> **Pilar(es): Profundidade, Rejogabilidade — Evidência de conclusão:** testes gdUnit
> de AC-PR-38 a AC-PR-49 verdes; captura de cada tipo de porta e dos portais (com reino
> descoberto e desconhecido); playtest em que ≥ 4 de 5 testadores explicam por que
> escolheram um ramo.

**R1-A. Que sala dá recompensa de porta.**
- **Salas de combate** (`combate`, `emboscada`, `combate_denso`, `elite_guarda`): uma
  recompensa sorteada (bênção, Fragmentos ou cura), mostrada na porta que leva a elas.
- **Sala 0 do reino_0** (1ª da run): `primeira_recompensa` (bênção), como a R1.
- **Sala 0 dos outros reinos:** a recompensa sorteada que o **portal** mostrou (R6-A).
- **Pacíficas:** sem recompensa sorteada. O santuário dá a cura de 40% (Câmaras R12);
  o altar dá a barganha (R14-A).
- **Chefe:** nenhuma recompensa de porta (R2-P 1b), em qualquer reino. O que o chefe
  paga é `frag_chefe(r)` dos Chefes (Run F2-A). Só o do reino_8 leva a `fim_da_run`.

**R6-A. Quantas portas: o grafo** (tarefa 30). Substitui R6 e R6-P na árvore. As portas
são as **saídas da sala** no grafo (Run R3-A); não se sorteia `n`:

| Sala limpa | Portas | Destinos (esquerda → direita) |
|---|---|---|
| 0 `atrio` | 2 | `emboscada`, `santuario_cura` |
| 1 `emboscada` ou 2 `santuario_cura` | 2 | `combate_denso`, ~~`altar_pacto`~~ `altar_preco` |
| 3 `combate_denso` ou 4 ~~`altar_pacto`~~ `altar_preco` | 1 | `elite_guarda` |
| 5 `elite_guarda` | 1 | `camara_chefe` (porta `chefe`, R9-P) |
| 6 `camara_chefe`, reino `r < 8` | 1 ou 2 **portais de reino** | os filhos de `r` em ordem crescente (2 no reino_0 e no reino_3) |
| 6 `camara_chefe`, reino_8 | 0 | `fim_da_run` |

O lado é **fixo**: combate à esquerda, pacífica à direita; ramo seguro à esquerda,
arriscado à direita. Motivo: com o grafo fixo, o lado vira leitura aprendida, e a
decisão fica no conteúdo, não em achar a porta. As posições são da Câmaras R13-A.
A porta `ultima` não é usada na árvore.

**R7-A. Sorteio das recompensas na árvore.** Substitui R7 na árvore. Toda abertura de
portas em que ao menos uma porta leva a uma sala com recompensa sorteada (R1-A)
consome **sempre 4 reais** do fluxo (`portas`, ordem do reino, índice da sala limpa):
- `u0`: consumido e não usado (o `n` vem do grafo);
- `u1`: tipo da 1ª porta sorteada (da esquerda para a direita), ponderado por `pesos`;
- `u2`: tipo da 2ª porta sorteada, ponderado entre os tipos que **restam** (tipos
  distintos, como antes); sem 2ª porta sorteada, consumido e não usado;
- `u3`: consumido e não usado.
Aberturas sem porta sorteada (só porta `chefe`, ou nenhuma) consomem **0 reais**. Os
dois portais da sala do chefe sorteiam a recompensa da sala 0 de cada filho com a chave
(`portas`, r, 6). Uma bênção sem nada por tomar vira Fragmentos (R3, sem mudança).

**R8-A. O que a porta mostra** (tarefa 31). Substitui R8 na árvore. Toda porta mostra
o **ícone do tipo de sala** de destino; o resto depende do tipo:

| Destino | Mostra | Não mostra |
|---|---|---|
| `emboscada`, `combate_denso` | ícone do tipo + recompensa sorteada com quantidade ("+1 Fragmento", "+30% de Vida", "bênção") | as espécies |
| `santuario_cura` | ícone da fonte + "+40% de Vida" | — |
| ~~`altar_pacto`~~ `altar_preco` | ~~ícone do altar + a barganha ("−15% de Vida: bênção rara")~~ **(emenda Alpha, 2026-11-24)** só o **símbolo do Altar do Preço** | o preço e a barganha (mostrados ao interagir, R14-A) |
| `elite_guarda` | silhueta do **guarda do reino** + marca de elite + recompensa sorteada | o padrão do guarda |
| `camara_chefe` | símbolo do chefe; nome do chefe se o reino já foi descoberto (Save R16-A) | quantidade (R9-P) |
| portal de reino | gravura e cor do reino, tier (I–III), marca de ramo (seguro ou arriscado) e a recompensa sorteada da sala 0; reino **nunca visitado**: silhueta e "Reino desconhecido", com tier, marca e recompensa | nome e mecânica do reino desconhecido |

A marca de ramo é leitura de risco: o arriscado bate mais (Run F4-A) e paga mais no
chefe (Run F2-A). O encontro de pacto continua sem aviso (R12-P).
**(emenda Alpha, 2026-11-24) R8-A × R12-P alinhados.** Regra única: a porta mostra o
**tipo de sala** e a recompensa sorteada, nunca um evento nem um preço. O encontro de
pacto (câmara de combate comum, Vínculo V4) não aparece na porta; o Altar do Preço
aparece só pelo símbolo, e o custo em Vida é lido no próprio altar, antes de Aceitar.
`santuario_cura` mantém "+40% de Vida" porque é a recompensa da sala, não um preço.
Pilar(es): Identidade, Profundidade — Evidência de conclusão: AC-PR-51 verde.

**R13-A. Revelação do grafo e contrato com o HUD** (tarefa 32).
1. **Grafo do reino.** Ao entrar num reino, os **7 tipos de sala** e as ligações
   ficam revelados (o grafo é fixo: escondê-lo só atrasa uma leitura que o jogador faz
   na 2ª run). As recompensas sorteadas só aparecem quando as portas abrem.
2. **Estados de sala:** `revelada` (vista, ainda não alcançável), `alcancavel` (destino
   de uma porta aberta), `atual`, `limpa`, `bloqueada` (irmã não escolhida na mesma
   camada; fica bloqueada até o fim do reino).
3. **Árvore dos reinos.** Os 9 nós aparecem desde o início da run, com tier e marca de
   ramo. Estados: `futuro`, `alcancavel` (portal aberto), `atual`, `concluido`,
   `bloqueado` (irmão não escolhido). Nome, gravura e chefe só aparecem para reinos em
   `reinos_vistos` do perfil (Save R16-A) ou já entrados nesta run; os outros mostram
   "Reino desconhecido".
4. **Contrato.** As Portas expõem `estado_grafo() -> Dictionary` (cópia; o HUD nunca
   altera o original) com:
   - `reino`: `{id, ordem, d, t, a}` do reino atual;
   - `salas`: lista de 7 itens `{indice, camada, modelo, tipo, estado, recompensa}`
     (`recompensa` = `{tipo, quantidade}` só em `alcancavel`, senão vazio);
   - `arvore`: lista de 9 itens `{id, ordem, d, t, a, estado, descoberto}`;
   e emitem `grafo_mudou` ao entrar numa sala, ao limpar, ao abrir portas, ao escolher
   ramo e ao entrar num reino. O HUD, a tela de pausa e a cartela da Transição de reino
   só **leem** esse estado; o que desenhar, onde e em que escala é do `hud.md`.
5. **Dono.** A revelação é daqui; a estrutura (grafo, árvore) é da Run (R3-A, R10-A);
   a descoberta persistida é do Save (R16-A).

**R14-A. Urnas e altar na `RewardTable`** (tarefa 33).
- **Urnas: proibidas como fonte de Fragmentos no Alpha.** Ficam como cenário
  quebrável, sem recompensa. Motivo: o alvo de renda é 22–30 Fragmentos por run (Run
  F2-A) e 3 por urna (código) passaria o alvo sozinho. ~~Campo `fragmentos_por_urna` na
  `RewardTable`, **0**, faixa 0–1; a Economia é dona da fonte se um dia a reativar
  (tarefa 39).~~ **(emenda Alpha, 2026-11-24)** A `RewardTable` **não** tem campo de
  urna: taxa e teto são só da Economia (`EconomyRates.fragmentos_urna` 0,
  `urnas_pagantes_run_max`, Economia R2-A). O crédito de urnas como `porta` no código é divergência.
- **Altar: entra na `RewardTable` como barganha** (token `altar`, nunca sorteado em
  porta comum). Interagir com o altar abre uma escolha fora de Jogo: **Aceitar** paga
  `altar_custo_vida_pct` (15%) da Vida máxima (a Vida nunca cai abaixo de 1) e abre uma
  oferta de bênção com raridade mínima `altar_raridade_min` (`rara`; a raridade é da
  Bênçãos); **Recusar** não custa nada. Uma vez por altar. Motivo: usa sistemas que já
  existem (Vida e Bênçãos) em vez de um modificador solto de +22% de dano (código).
  O nome "Altar do Pacto" colide com a Doutrina de Pactos: OQ 13 para o CD.
  **(emenda Alpha, 2026-11-24, decisão 2)** Nome: **Altar do Preço** [PROPOSTA] (âncora
  no Preço Equivalente do cânone); modelo `altar_preco` (era `altar_pacto`); token
  `altar` sem mudança. O altar é **só barganha**: o encontro de pacto não acontece nele
  (Vínculo V4). Ao interagir, a tela mostra o custo ("−15% de Vida") e a bênção Rara
  antes de Aceitar. Com a decisão 4, a oferta do altar pode trazer cartas de aprimorar
  (Bênçãos R4-A).
- `provacao` continua **reservado** (PV7); o altar não é a Provação do cânone.
- **Orçamento de Fragmentos de porta (emenda Alpha, 2026-11-24, pedido da Economia
  F3-A).** Campo `orcamento_portas_run` na `RewardTable`: **4**, faixa 0–8.
  1. A run guarda `frag_portas_acumulado` (0 na `nova_run`).
  2. Uma recompensa de Fragmentos paga `min(fragmentos(p), orcamento_portas_run −
     frag_portas_acumulado)`; a porta mostra essa quantidade.
  3. Com `frag_portas_acumulado = orcamento_portas_run`, o tipo `fragmentos` tem peso 0
     nas aberturas seguintes (R7-A renormaliza entre bênção e cura e continua a
     consumir 4 reais).
  4. Bênção convertida em Fragmentos (R3, `sem_bencao`) conta no orçamento; com o
     orçamento cheio, vira **cura** (F4).
  5. Se só sobrar um tipo, as duas portas sorteadas mostram esse tipo (exceção à regra
     de tipos distintos).
  Motivo: teto de renda da Economia F3-A (vitória 24–30). Pilar(es): Profundidade,
  Rejogabilidade — Evidência de conclusão: AC-PR-50 verde; telemetria com
  `fragmentos_por_origem.porta` ≤ 4 em 100% das runs.

### States and Transitions

| Estado | Entra quando | Sai para |
|---|---|---|
| Recompensa pendente | entrada de uma câmara (a da porta) | Concedida (`camara_limpa`) |
| Recompensa concedida | R2 passo 2 | Portas abertas |
| Portas fechadas | R2 passo 3 antes de abrir | Portas abertas (Câmaras R13) |
| Porta escolhida | `porta_escolhida(i)` | Recompensa pendente da câmara seguinte |

**Mundo:** a recompensa e as portas só acontecem na fase Limpa das Câmaras (sem combate).
Na Bênção, o mundo para até a escolha.

**Emenda Pactos (2026-11-15):**

| Estado | Entra quando | Sai para |
|---|---|---|
| Recompensa concedida | R2-P passo 2 | Aguardando pacto (encontro em `Aguardando`) ou Portas fechadas → abertas |
| **Aguardando pacto** | R2-P passo 2b com `encontro_aguardando()` verdadeiro | Portas abertas (`pacto_resolvido`); fim sem portas (morte ou abandono, Run) |
| Fim da região | R2-P passo 1b (chefe limpo) | — (Run `fim_da_run`) |

Em Aguardando pacto o mundo **anda** (fase Limpa, sem ameaça); a tela de
consentimento é fora de Jogo (Vínculo V9).

### Interactions with Other Systems

| Sistema | Recebe daqui | Fornece para cá | Dono da interface |
|---|---|---|---|
| Câmaras e ondas | quantas portas e quais tipos; pedido de abrir | `camara_limpa(p, tipo)`, `porta_escolhida(i)`, estado e posição das portas | Câmaras (portas), este GDD (conteúdo) |
| Bênçãos (Tradições) | `pedir_oferta(região, índice da câmara limpa)` (3 cartas); as Portas **não abrem a tela** | oferta, `bencao_escolhida` (só depois de `tela_fechada`) | Bênçãos; **provisório** |
| Tela de bênção e componente de carta | — (quem a abre é a Bênçãos) | `tela_fechada` | Tela de bênção; **provisório** |
| Economia de Fragmentos | Fragmentos por porta (R4) | a conta da run | Economia; **provisório** |
| Run e regiões | recompensa da próxima câmara | próxima câmara e tipo; início da run | Run; **provisório** |
| RNG com seed | — | fluxo `portas` (4 reais) | RNG |
| Conteúdo orientado a dados | — | `RewardTable`, tokens de recompensa | Conteúdo |
| Modificadores e atributos | cura (Vida) | `vida_max` | Modificadores |
| HUD / Feedback de combate (VFX) / Áudio | evento `recompensa`, portas | — | apresentação |
| Vínculo e pactos *(emenda Pactos)* | — (as Portas só esperam) | `encontro_aguardando()`, `pacto_resolvido` | Vínculo e pactos (V41) |
| Chefes *(emenda Pactos)* | — | nada direto: o crédito do chefe é dos Chefes; as Portas só veem `camara_limpa(4, chefe)` | Chefes (F6) |

## Formulas

> `systems-designer` e `economy-designer` não consultados nesta seção: modo Lean.
> Conta do cânone e dos GDDs aprovados. `round` arredonda x,5 para longe do zero
> (F7 do Conteúdo).

### F1. Fragmentos por porta

The door_fragments formula is defined as:

`fragmentos(p) = fragmentos_base + floor(p / fragmentos_passo_prof)` ; p = profundidade da câmara **limpa**

**Variables:**
| Variable | Type | Range | Source | Description |
|---|---|---|---|---|
| p | int | 0–`p_max` (4) | calculated | profundidade (Câmaras R3) |
| fragmentos_base | int | ≥ 0 (2) | data file | `RewardTable` |
| fragmentos_passo_prof | int | ≥ 1 (3) | data file | `RewardTable` |

**Output Range:** 2 a 3 no Limiar (sobe 1 a cada 3 de profundidade).
**Example:** p 0, 1, 2 → 2; p 3, 4 → 3; p 6 → 4. No Limiar a porta de Fragmentos paga nos índices 1, 2 e 4 (p 1, 2 e 3); o índice 5 (p 4) não dá recompensa. O total das 3 câmaras escolhidas por porta é 2 + 2 + 3 = **7**, no máximo.

### F2. Quantas portas e quais tipos

The door_draw formula is defined as:

`n = 3` se `u0 < chance_3_portas`, senão `2` ;
1º tipo: ponderado por `pesos` com `u1` ; 2º tipo: ponderado entre os que restam com `u2` ; o 3º é o que sobra ;
`P(par {a, b}) = P(a, depois b) + P(b, depois a)` ; fluxo `portas`: **4 reais por escolha**, sempre

**Variables:**
| Variable | Type | Range | Source | Description |
|---|---|---|---|---|
| u0…u3 | float | [0, 1) | RNG `portas` | os 4 reais (u3 não é usado) |
| chance_3_portas | float | 0–1 (0,3) | data file | `RewardTable` |
| pesos | float[3] | ≥ 0 (3; 2; 1) | data file | `RewardTable` |
| n | int | 2–3 | calculated | número de portas |

**Output Range:** tipos distintos; com n = 3 aparecem os três.
**Example (pesos 3/2/1):** o 1º tipo: bênção para u1 < 0,5; Fragmentos para 0,5 ≤ u1 < 0,8333; cura acima. O 2º tipo: com bênção primeiro, Fragmentos se u2 < 0,6667; com Fragmentos primeiro, bênção se u2 < 0,75; com cura primeiro, bênção se u2 < 0,6.

| Par (n = 2) | Probabilidade |
|---|---|
| bênção + Fragmentos | 0,5 × 2/3 + 1/3 × 3/4 = 0,5833 |
| bênção + cura | 0,5 × 1/3 + 1/6 × 3/5 = 0,2667 |
| Fragmentos + cura | 1/3 × 1/4 + 1/6 × 2/5 = 0,1500 |

P(bênção na escolha) = 0,3 × 1 + 0,7 × 0,85 = **0,895**; Fragmentos 0,8133; cura 0,5917 (soma 2,3 = nº médio de portas).

### F3. Bênçãos por run (Limiar)

The run_boons formula is defined as:

`E[bênçãos] = 1 + k × P(bênção na escolha)` se o jogador sempre escolhe bênção quando há ; k = nº de escolhas livres ; teto = 1 + k

**Variables:**
| Variable | Type | Range | Source | Description |
|---|---|---|---|---|
| k | int | ≥ 0 (3) | calculated | portas livres no Limiar (sequência: combate, combate, combate, santuário, combate, combate, chefe) |
| P | float | 0–1 (0,895) | calculated | F2 |

**Output Range:** de 1 (a primeira câmara) a 1 + k.
**Example:** o Limiar tem 3 escolhas livres (as portas depois das câmaras de índice 0, 1 e 3; no MVP a porta antes do santuário (depois do índice 2) é forçada, a porta depois do índice 4 é a forçada `ultima` (sem recompensa), depois do índice 5 não há porta (Run R4, `fim_da_run`) e a do chefe é reservada): E = 1 + 3 × 0,895 = 3,685 ≈ **3,69 bênçãos**, máximo 4 no teto de escolha; quem nunca escolhe bênção tem 1 (mínimo).

### F4. Cura da porta

The door_heal formula is defined as:

`cura = round(Vida_max × cura_pct)` ; `Vida' = min(Vida_max, Vida + cura)`

**Variables:**
| Variable | Type | Range | Source | Description |
|---|---|---|---|---|
| Vida_max | int | 80–100 | calculated | atual do jogador (Modificadores) |
| cura_pct | float | 0–1 (0,3) | data file | `RewardTable` |

**Output Range:** 0 a Vida_max.
**Example:** Lâmina (100): 30; Ressonância (80): 24; com Vida 85/100: o jogador ganha 15, mas o evento mostra 30 (nominal). O santuário cura 40% (32 com a Ressonância; Câmaras).

### F1-P. Fragmentos por porta no Limiar com chefe (emenda Pactos, 2026-11-15)

A fórmula da F1 não muda. Muda **onde** ela paga: com o índice 5 recompensado
**[a confirmar, R1-P]**, a porta de Fragmentos paga nos índices **1, 2, 4 e 5**,
com p 1, 2, 3 e 4:

`max_portas_limiar = Σ fragmentos(p) para p ∈ {1, 2, 3, 4} = 2 + 2 + 3 + 3 = 10`

**Output Range:** de 0 (nunca escolhe Fragmentos) a **10** (antes: 7). O índice 0
dá sempre `bencao` (R1); o 3 é o santuário; o 6 (chefe) não dá recompensa de
porta. Soma com a Run (Run F2-P): máximo 10 + 6 (chefe) + 15 (vitória) = **31**.
**Example:** escolhendo Fragmentos depois dos índices 0, 1, 3 e 4: 2 + 2 + 3 + 3 =
10. ~~**Conflito:** Chefes F6 ainda usa "até 7 de portas" (22/28); a Run F2-P usa 10
(25/31). Ver OQ 9.~~ **Resolvido:** Chefes F6 foi emendado e usa 10 de portas
(10/25/31), como a Run F2-P.

### F3-P. Bênçãos por run no Limiar com chefe (emenda Pactos, 2026-11-15)

Mesma fórmula da F3, com **k = 4** escolhas livres (depois dos índices 0, 1, 3 e
4; R6-P):

`E[bênçãos] = 1 + 4 × 0,895 = 4,58` ; teto `1 + 4 = 5` ; mínimo 1

**Output Range:** 1 a 5 (antes 1 a 4, média 3,69).
**Example:** `u0 ≥ 0,3` e `u1 < 0,5` nas 4 escolhas: 5 bênçãos. A última delas
cai no índice 5, logo antes do chefe. Conferir com o GDD de Bênçãos que o pool
por tomar comporta 5 por run (a Fixture PR usa 8); se o pool esvaziar, a R3
converte em Fragmentos.

### Faixas da `RewardTable`

| Campo | Inicial | Faixa | O que quebra fora dela |
|---|---|---|---|
| `pesos` (bênção / Fragmentos / cura) | 3 / 2 / 1 | 1–6 cada (soma > 0) | cura 0: uma porta a menos; bênção 1: pouca Tradição por run |
| `chance_3_portas` | 0,3 | 0–0,6 | > 0,6: quase sempre os três tipos, a escolha some |
| `fragmentos_base` | 2 | 1–4 | 0: a porta de Fragmentos não vale nada |
| `fragmentos_passo_prof` | 3 | 2–5 | 1: a curva dobra em p 4 |
| `cura_pct` | 0,3 | 0,15–0,39 | ≥ 0,4: a cura da porta passa a do santuário (PV4) |
| `primeira_recompensa` | bênção | `bencao`, `fragmentos` ou `cura` | token inválido: erro PV2; vale na 1ª câmara da run (a Run decide se uma região nova a repete) |

Faixas inclusivas. `provacao_prof_min` e `provacao_repetida_vira` são reservados (Alpha).

### Validação da `RewardTable`

Somam-se às faixas do V2 e do V8 do Conteúdo (pesos ≥ 0, soma > 0). **Erros** vão para a tela de erros do catálogo e a run não começa; **avisos** ficam no registro de validação.

| Regra | Tipo | Condição | Por quê |
|---|---|---|---|
| PV1 | erro | `chance_3_portas` ∉ [0, 1], `cura_pct` ∉ [0, 1], `fragmentos_base` < 0 ou `fragmentos_passo_prof` < 1 | sorteio ou quantidade sem sentido |
| PV2 | erro | `primeira_recompensa` fora de {`bencao`, `fragmentos`, `cura`} (`provacao` é reservado) | 1ª câmara sem recompensa |
| PV7 | erro | `pesos` com `provacao` > 0 (a Provação é reservada, Alpha) | a Provação não existe no MVP; o peso não pode sair no sorteio |
| PV3 | aviso | menos de 3 tipos com peso > 0 e `chance_3_portas` > 0 | três portas distintas são impossíveis |
| PV4 | aviso | `cura_pct` ≥ `santuario_cura` (0,4, Câmaras) | a porta cura mais que o santuário |
| PV5 | aviso, cruzada com Bênçãos | F2: P(bênção na escolha) < 0,8 | pouca Tradição por run (hoje 0,895) |
| PV6 | aviso | campo fora da faixa de design | as contas deste GDD deixam de valer |
| PV8 *(emenda Pactos)* | aviso, cruzada com Run e Bênçãos | `1 + k` (escolhas livres da `RegionDef`, hoje 5) > bênçãos do pool da região | a última porta de bênção vira Fragmentos com frequência |

**Saída do validador:** uma entrada por regra e por objeto; o erro suspende o aviso da mesma regra. PV5 depende de dados de outros sistemas e roda na 2ª passada do validador do Conteúdo, como o MV1 do Movimento (decidido 2026-11-13).

### Fórmulas da emenda Alpha (emenda Alpha, 2026-11-22)

> `economy-designer` não consultado: modo Lean. Os números de Fragmentos são proposta
> para o alvo de 22–30 por run (Run F2-A); a Economia calibra (tarefa 39).

### F1-A. Fragmentos por porta na árvore

A forma da F1 não muda: `fragmentos(p) = fragmentos_base + floor(p / fragmentos_passo_prof)`,
com `p = camada × t(r)` (Câmaras R3-A, 0–12). Valores do Alpha (proposta):
`fragmentos_base` **1**, `fragmentos_passo_prof` **6**.

| p da sala limpa | 0–5 | 6–11 | 12 |
|---|---|---|---|
| Fragmentos | 1 | 2 | 3 (nunca paga: é o chefe) |

**Output Range:** 1–2 nas salas que pagam (p máximo de sala paga = 9, elite do tier 3).
**Example:** reino_8, Fragmentos em todas as 4 salas sorteadas (p 0, 3, 6, 9): 1 + 1 + 2 + 2
= 6. Teto de portas numa run vencedora: 3 + 4 + 5 + 5 + 6 + 6 + 6 = **35** (Run F2-A).
Os valores do MVP (2 e 3) seguem só na fixture linear do Limiar (AC-PR-31, AC-PR-34).

### F3-A. Bênçãos por run na árvore

`S` = nº de portas sorteadas que o jogador atravessa ; `E[bênçãos] ≈ 1 + P₁ × S + altares aceitos`
`P₁ = pesos.bencao / Σ pesos = 3 / 6 = 0,5` (porta sorteada sozinha)

| Variável | Tipo | Faixa | Descrição |
|---|---|---|---|
| S | int | 13–27 | 13: sempre pacíficas (2 por reino, 1 no reino_0); 27: sempre combate |
| altares | int | 0–7 | 1 por reino no caminho do altar (exclui `combate_denso`) |

**Output Range:** ≈ 7,5 a ≈ 14,5 bênçãos por run vencedora, mais até 7 do altar.
**Example:** caminho típico S = 20, 1 altar: 1 + 10 + 1 = **12**. **Conflito declarado:**
o código tem pool de 15 bênçãos (`catalogo_campanha.gd`); com 12–15 por run, a R3 vai
converter bênçãos em Fragmentos no fim da árvore e empurrar a renda acima do alvo (PV10,
OQ 14). **(emenda Alpha, 2026-11-24) Resolvido pela decisão 4:** Tradição repetida sobe
de raridade e só sai na Épica (Bênçãos R2-A); o pool de 18 comporta até ~21 bênçãos
por run (Bênçãos F4-A), então o teto de 14,5 + 7 do altar ≈ 21 não converte bênção.
PV10 passa a comparar `E[bênçãos]` (S = 27, 7 altares) com `T_esg` mínimo 18 só como
aviso de dados. Mesmo se a conversão ocorrer, o orçamento de portas (R14-A) segura a renda.

### Faixas novas (emenda Alpha)

| Campo | Inicial | Faixa | O que quebra fora dela |
|---|---|---|---|
| `fragmentos_base` (Alpha) | 1 | 1–4 | > 2: renda acima de 30 no perfil típico |
| `fragmentos_passo_prof` (Alpha) | 6 | 2–8 (era 2–5) | < 4: o tier 3 paga 3 por porta e passa do alvo |
| ~~`fragmentos_por_urna`~~ | ~~0~~ | ~~0–1~~ | ~~> 0: fonte nova fora do alvo~~ (sai, emenda Alpha, 2026-11-24: dono é a Economia R2-A) |
| `orcamento_portas_run` | 4 | 0–8 | > 4: vitória acima de 30 (Economia F3-A); 0: portas nunca pagam Fragmentos |
| `altar_custo_vida_pct` | 0,15 | 0,10–0,25 | < 0,10: barganha sem preço; > 0,25: ninguém aceita |
| `altar_raridade_min` | `rara` | token de raridade da Bênçãos | inválido: PV9 |

| Regra | Tipo | Condição | Por quê |
|---|---|---|---|
| PV9 | erro | `altar` com peso > 0 em `pesos`, ou `altar_raridade_min` fora dos tokens da Bênçãos | o altar não é porta sorteada |
| PV10 | aviso, cruzada com Bênçãos | `E[bênçãos]` da F3-A (S = 27) > bênçãos do pool | a última parte da árvore converte bênção em Fragmentos |
| ~~PV11~~ | ~~aviso, cruzada com Economia~~ | ~~`fragmentos_por_urna` > 0~~ | sai (emenda Alpha, 2026-11-24); a Economia valida a urna (EC3) |
| PV12 *(emenda Alpha, 2026-11-24)* | erro | `orcamento_portas_run` fora de 0–8 | teto de renda da Economia F3-A |

## Edge Cases

> `game-designer` não consultado nesta seção: modo Lean.

**Conceder**

- **Se a recompensa é bênção e não resta nenhuma por tomar:** vira Fragmentos, com a quantidade da R4 (R3, cânone).
- **Se a recompensa é cura e a Vida está cheia:** é dada igual (0 efetivo); o evento mostra a quantidade nominal (R5).
- **Se a câmara limpa é o santuário:** nenhuma recompensa; as portas abrem (R2).
- **Se a câmara limpa é a última jogável (índice 5 no Limiar):** nenhuma recompensa e nenhuma porta; a Run encerra com vitória (+15; R1, R2 passo 1b).
- **Se a morte e a limpeza chegam no mesmo passo:** a morte vence; as Portas não creditam (R2 passo 0).
- **Se a câmara limpa é o chefe (reservado):** a recompensa é a do chefe (Run); sem portas (R2).
- **Se o jogador abrir a pausa ou a Bênção estiver aberta:** o mundo para; as portas só abrem depois da escolha (R2).
- **Se houver hitstop pendente ao limpar:** as Câmaras só limpam com hitstop 0 (Câmaras R9); nada é concedido antes.

**Portas**

- **Se a próxima câmara é o santuário ou o chefe:** 1 porta forçada, sem sorteio e sem consumir o fluxo (R6).
- **Se menos de 3 tipos têm peso > 0:** `n` fica limitado ao número de tipos disponíveis (R7) e o PV3 avisa.
- **Se o `pesos` zerar um tipo (cura 0):** ele não aparece; com 2 tipos, as 2 portas são esses dois.
- **Se a Provação (reservada) tiver peso > 0 no dado:** erro PV7 (a run não começa) até o Alpha defini-la; não sai no MVP.
- **Se o jogador sair da região com a porta escolhida e a região acabar:** a Run decide o que vem depois (vitória ou próxima região).
- **Se duas escolhas seguidas oferecerem o mesmo tipo:** vale; a regra de tipos distintos é por escolha, não entre escolhas.

**Números**

- **Se a Vida máxima mudar por bênção:** a cura usa a Vida máxima do momento da concessão (F4).
- **Se p for maior que `p_max`:** os Fragmentos seguem a fórmula (F1), sem teto.
- **Se o jogador estiver em outra posição ou com outra Vida:** o fluxo `portas` não muda (RNG R4b).

**Encontro de pacto e chefe (emenda Pactos, 2026-11-15)**

- **Se a câmara do encontro limpar com a acuada viva e recompensa bênção:** recompensa → Tela de bênção → Aguardando pacto → portas (R2-P).
- **Se a acuada fugiu antes da limpeza (`Fugiu`):** `encontro_aguardando()` é falso; as portas abrem na hora, sem esperar (Vínculo V12).
- **Se `pacto_resolvido` chegar antes do passo 2b:** fica lembrado; o 2b segue na hora (R2-P). Na prática não acontece, porque a Bênção para o mundo.
- **Se `pacto_resolvido` chegar duas vezes ou fora de Aguardando pacto:** a segunda é ignorada; as portas abrem uma vez.
- **Se o jogador morrer ou abandonar em Aguardando pacto:** as portas não abrem; a Run encerra; o encontro vira `Abandonado` em Vínculo e pactos (V20).
- **Se a câmara limpa for o chefe (índice 6), em qualquer desfecho:** nenhuma recompensa de porta, nenhuma porta, `fim_da_run` (R2-P 1b). O crédito do chefe já foi feito (ou não, no Pactuar) pelos Chefes.
- **Se o índice 5 der bênção:** vale; a Tela de bênção abre antes da porta `chefe`.
- **Se a câmara do encontro for a 1ª depois de uma escolha com 3 portas:** nada muda; o encontro não aparece na porta (R12-P).

**Divergências do cânone, declaradas:** a porta antes do santuário é `santuario` (no cânone era `heal`) e o fluxo `portas` consome 4 reais fixos (RNG R4b).

**Conflitos com outros GDDs:** um, resolvido: a cura do santuário aparece na `RewardTable` do Conteúdo e no `RoomTuning` das Câmaras; o dono é as Câmaras, e o Conteúdo é editado.

**(emenda Alpha, 2026-11-22) Árvore**
- **Duas portas e uma sorteada** (`emboscada` + santuário): só a da esquerda consome
  `u1`; `u2` é consumido e não usado (consumo fixo de 4).
- **Dois portais com o pool de bênçãos com 1 só:** o 1º portal pode mostrar bênção; o
  2º não pode repetir o tipo (tipos distintos). Se a bênção já não existe ao limpar a
  sala 0, vira Fragmentos (R3).
- **Altar com Vida 1:** Aceitar mantém a Vida em 1 e abre a oferta (o custo não mata).
- **Altar com o pool de bênçãos vazio:** a opção Aceitar aparece desabilitada, com o
  motivo; Recusar segue.
- **Sair do altar sem interagir:** a barganha some; nenhum custo.
- **Portal escolhido e morte no mesmo passo:** vale a morte; `ramo_escolhido` não sai.
- **Reino desconhecido nos dois portais:** os dois mostram "Reino desconhecido" com tier,
  marca de ramo e recompensa; a escolha continua informada pelo risco.
- **Save em Sem gravação:** a revelação de nomes vale só na sessão (reinos entrados
  nesta run contam como descobertos).
- **`estado_grafo()` pedido fora de run:** devolve `{}`.

## Dependencies

**Depende de (upstream)**

| Sistema | Tipo | O que vem de lá | Sem ele |
|---|---|---|---|
| Câmaras e ondas | Forte, **por contrato** | `camara_limpa(p, tipo)`, `porta_escolhida(i)`, estado e posição das portas | nada dispara a recompensa |
| RNG com seed | Forte | fluxo `portas` (4 reais fixos) | as portas não são reproduzíveis |
| Conteúdo orientado a dados | Forte | `RewardTable`, tokens de recompensa (V4, V8), F7 | números no código |
| Run e regiões | Forte, **por contrato** | próxima câmara e tipo, início da run | sem destino das portas |
| Bênçãos (Tradições) | Forte, **por contrato** | 3 ofertas por pedido; "sem bênção por tomar" | a recompensa de bênção não existe |
| Economia de Fragmentos | Suave, **por contrato** | a conta da run | Fragmentos sem destino |
| Modificadores e atributos | Suave | `vida_max` para a cura | cura sem base |
| Vínculo e pactos *(emenda Pactos)* | Forte, **por contrato** (V41) | `encontro_aguardando()`, `pacto_resolvido` | o jogador sairia sem resolver o encontro |
| Chefes *(emenda Pactos)* | Suave | o desfecho chega como `camara_limpa(4, chefe)` via Câmaras; os 6 do chefe são dos Chefes (F6) | — |

**É dependência de (downstream)**

| Sistema | Tipo | O que recebe |
|---|---|---|
| Câmaras e ondas | Forte | quantas portas e quais tipos; pedido de abrir |
| Run e regiões | Forte | a recompensa da próxima câmara |
| Bênçãos / Tela de bênção e componente de carta | Forte | o pedido de oferta e a abertura da tela |
| Economia de Fragmentos | Suave | Fragmentos por porta |
| HUD / Feedback de combate (VFX) / Áudio | Suave | evento `recompensa`, portas abertas |
| Telemetria local | Suave | escolhas de porta por tipo |
| Vínculo e pactos *(emenda Pactos)* | Forte | a recompensa sai antes da tela de consentimento (V9); as portas esperam o pacto |
| Run e regiões *(emenda Pactos)* | Forte | 4 escolhas livres e máximo de 10 Fragmentos de porta (Run F2-P) |

**Bidirecionalidade:**

- *(emenda Pactos, 2026-11-15)* Vínculo e pactos (V41, Dependencies) e a Run
  (R3-P, F2-P) já citam as Portas. Chefes F6 cita "portas" só no total (7): ver
  OQ 9.

- Câmaras (R11, R13), RNG (finalidade `portas`), Conteúdo (`RewardTable`) e o
  cross-review já citam Portas e recompensas.
- Run, Bênçãos, Tela de bênção, Economia, HUD, VFX, Áudio e Telemetria ainda não
  existem; cada um, ao ser escrito, deve listar "Portas e recompensas" em
  Dependencies.
- **Índice:** a linha 17 lista Câmaras, RNG e Conteúdo; acrescentar Run e regiões e
  Bênçãos (por contrato) e Economia de Fragmentos (suave).

**(emenda Alpha, 2026-11-22)**

| Sistema | Força | Interface | Se faltar |
|---|---|---|---|
| Run e regiões | Forte | grafo de salas e árvore (Run R3-A, R10-A); `ramo_escolhido` | sem portas |
| HUD | por contrato | lê `estado_grafo()` e `grafo_mudou` (R13-A); a regra do minimapa é do `hud.md` (tarefa 38) | sem minimapa |
| Save e perfil | Suave | `reinos_vistos` para a revelação de nomes (Save R16-A) | todo reino não entrado nesta run fica "desconhecido" |
| Bênçãos (Tradições) | Forte | oferta do altar com `altar_raridade_min`; pool comporta a F3-A (PV10) | altar sem efeito |
| Economia de Fragmentos | Forte | calibra `fragmentos_base`/`passo` para o alvo; dona da fonte `urna` se reativada (tarefa 39) | renda fora do alvo |
| Câmaras e ondas | Forte | posições das portas e portais (Câmaras R13-A); altar e fonte (Câmaras R5b-A) | — |

## Visual/Audio Requirements

> `art-director` e `audio-director` não consultados: modo Lean.

- **Porta** (Art Bible, Câmaras V): moldura dourada atravessada por rachaduras
  magenta, que mostram ganho e preço juntos; abertas, com a moldura acesa;
  fechadas, em tinta apagada.
- **Ícone por tipo**, distinto por **forma e valor**, não só por cor: bênção (a
  Tradição, uma chama de tinta), Fragmentos (cacos), cura (~~gota~~ **broto de duas
  folhas**, emenda Alpha, 2026-11-24, decisão 15), santuário, Altar do Preço e chefe
  (símbolos próprios). A quantidade escrita ao lado ("+2", "+30%").
- **Conceder:** Fragmentos sobem como cacos do chão até a conta; cura, uma luz quente
  no corpo do jogador, sem flash de tela; a bênção abre a Tela de bênção.
- **Áudio** (provisório): um som por tipo ao conceder; um estalo ao abrir as portas.

> 📌 **Asset Spec** — rodar `/asset-spec system:portas-e-recompensas` depois do Art
> Bible: moldura da porta (fechada e aberta), ícones dos 5 tipos, efeitos de
> conceder.

## Game Feel

- **Escolher o destino:** o jogador lê as portas de relance e decide em poucos
  segundos; o preço (as portas que sobram) fica à vista.
- **Respiro com propósito:** a câmara limpa dá a recompensa e abre uma decisão, não
  um corredor.
- **Tensão entre tipos:** Vida baixa puxa a cura; build fraca puxa a bênção; quem
  poupa vai nos Fragmentos.
- **Alvo de playtest** (proposta): ≥ 80% dos testadores dizem o que cada porta dá
  antes de entrar (registro [M]).

## UI Requirements

- **Portas no mundo:** ícone, quantidade e moldura (Câmaras R13); o aviso "Interagir"
  perto da porta é do HUD.
- **Tela de bênção:** do GDD de Tela de bênção e componente de carta.
- **Evento `recompensa`:** o HUD mostra o ganho (Fragmentos na conta, Vida na barra).
- Acessibilidade: o tipo se diferencia por forma e texto, não só por cor
  (Art Bible §7.9).

> **📌 UX Flag — Portas e recompensas:** a leitura das portas e a Tela de bênção são
> UI. No Pre-Production, rodar `/ux-design` para o HUD e a Tela de bênção antes das
> epics.

## Cross-References

| Documento | Seção | Uso neste GDD |
|---|---|---|
| `design/gdd/camaras-e-ondas.md` | R3, R9, R11, R12, R13, OQ 5, OQ 8 | `camara_limpa`, p, estado e posição das portas, Provação fora do MVP |
| `design/gdd/rng-com-seed.md` | R4b, tabela de finalidades | fluxo `portas` |
| `design/gdd/conteudo-orientado-a-dados.md` | R1, R8, V4, V8, F7 | `RewardTable`, tokens, pesos |
| `design/gdd/modificadores-e-atributos.md` | R2, R10 | `vida_max` |
| `design/gdd/armas-das-doutrinas.md` | R2 | Vida máxima 100 e 80 |
| `design/gdd/gdd-cross-review-2026-11-06b.md` | D-N2, D-N5 | tipos distintos, curva de Fragmentos |
| `design/gdd/gdd-cross-review-2026-11-10.md` | D-W16, D-W8 | porta de Fragmentos, soma com a Economia |
| `design/gdd/game-concept.md` | §3, §6 | pilar P2, portas |
| Khaeros `packages/action-core/src/engine.ts` | `:231`, `:394–416`, `:467–533` | sorteio, recompensas, avanço |
| `design/gdd/vinculo-e-pactos.md` *(emenda Pactos)* | V4, V9, V12, V18, V41 | passo 2b, `pacto_resolvido` |
| `design/gdd/chefes.md` *(emenda Pactos)* | R9, F6 | desfecho e Fragmentos do chefe |
| `design/gdd/run-e-regioes.md` *(emenda Pactos)* | R3-P, R4-P, F2-P, OQ 10 | 7 câmaras, índice 5 comum, totais |
| `design/gdd/camaras-e-ondas.md` *(emenda Pactos)* | R11-P, R13-P, R18-P | portas fechadas no encontro, porta `chefe`, fim do chefe |

## Acceptance Criteria

> `qa-lead` não consultado (modo Lean); a revisão única do GDD cobre regras e
> critérios.

**Fixture PR** (provisório: dublês de Câmaras, Run, Bênçãos, Economia e RNG):
`RewardTable` de fábrica, Limiar, jogador com Vida máxima 100, Bênçãos dublê com pool de 8 bênçãos por tomar (vazio no AC-PR-03), passos a partir de
0; o fluxo `portas` dá os reais que o critério diz; comparações com tolerância de
1e-9.

**Conceder**

- **AC-PR-01 [L] R1/R2 — primeira câmara.** A 1ª câmara da run, sem porta anterior, dá `bencao` ao limpar.
- **AC-PR-02 [L] R2 — ordem.** Câmara de combate limpa com recompensa `bencao`: ordem = `recompensa`, Tela de bênção até a escolha, abertura das portas; as portas não abrem antes da escolha.
- **AC-PR-03 [L] R3 — sem bênção por tomar.** Nenhuma bênção resta: a recompensa vira Fragmentos com a quantidade da R4 (p 1: 2).
- **AC-PR-04 [L] R4/F1 — Fragmentos.** Câmaras limpas em p 0, 1, 2, 3, 4: 2, 2, 2, 3, 3; p 6: 4.
- **AC-PR-05 [L] R5/F4 — cura.** Vida 50/100: 80; Vida 85/100: 100 (ganho 15, evento 30); Ressonância (80 de Vida máxima, Vida 40): 64 (cura 24); Vida cheia: sem efeito e evento nominal.
- **AC-PR-06 [L] R2 — santuário e chefe.** Santuário limpo: nenhuma recompensa, as portas abrem; chefe (reservado): recompensa da Run e sem portas.

**Portas**

- **AC-PR-07 [L] R6 — quantas.** Próxima de combate: `u0` = 0,2999 → 3 portas; `u0` = 0,3 → 2.
- **AC-PR-08 [L] R6 — forçadas.** Próxima é o santuário: 1 porta `santuario`; é o chefe: 1 porta `chefe`; é a última câmara jogável (depois do índice 4 no Limiar): 1 porta `ultima`, sem ícone de recompensa; nenhuma consome o fluxo.
- **AC-PR-09 [L] R7/F2 — tipos distintos.** Com `n` = 3: os três tipos, em ordem sorteada; com `n` = 2: dois tipos diferentes; nunca dois iguais.
- **AC-PR-10 [L] R7 — consumo e chave.** Cada escolha de combate consome exatamente 4 reais (n = 2 ou 3); as forçadas, 0; o jogador em outra posição ou com outra Vida não muda o estado do fluxo. Mesma seed e mesmo índice de câmara dão as mesmas portas, independentemente das escolhas anteriores; as escolhas livres do Limiar (depois das câmaras de índice 0, 1 e 3) usam as chaves 0, 1 e 3; as portas forçadas (depois do índice 2, `santuario`, e depois do índice 4, `ultima`) consomem 0 e não precisam de chave.
- **AC-PR-11 [L] R7/F2 — fronteiras.** 1º tipo: `u1` 0,4999 → bênção; 0,5 → Fragmentos; 0,8333 → Fragmentos; 0,8334 → cura (a fronteira é 5/6 = 0,83333…). 2º tipo com bênção primeiro: `u2` 0,6666 → Fragmentos; 0,6667 → cura.
- **AC-PR-12 [L] R7 — posições.** A ordem sorteada vale da esquerda para a direita (R13 das Câmaras: x = 735, 1185 com 2 portas; 510, 960, 1410 com 3).
- **AC-PR-13 [L] R7 — peso 0.** `provacao` com peso 0 nunca sai; com cura 0, `n` fica em 2 e as portas são bênção e Fragmentos.
- **AC-PR-14 [L] R7/F2 — distribuição.** Com 100 000 sorteios do fluxo, n = 2: bênção + Fragmentos 0,583, bênção + cura 0,267, Fragmentos + cura 0,150 (± 0,01); P(bênção na escolha) 0,895 (± 0,01).
- **AC-PR-15 [L] R8 — o que a porta mostra.** Cada porta mostra tipo e quantidade, com a quantidade de Fragmentos da **próxima** câmara de combate (depois da câmara p 1: +2; depois do santuário, cuja próxima é a câmara p 3: +3; depois de p 2 a porta é a forçada `santuario`; depois do índice 4 a porta é a forçada `ultima`, sem quantidade).

**Escolha e dados**

- **AC-PR-16 [L] R9 — escolha.** `porta_escolhida(i)` guarda o tipo como recompensa da próxima câmara; as portas `santuario`, `chefe` e `ultima` não carregam recompensa.
- **AC-PR-17 [L] F3 — bênçãos por run.** No Limiar (3 escolhas livres), escolhendo sempre bênção quando há, a média em 100 000 runs é 3,69 (± 0,05); nunca escolhendo, 1. Versão determinística: com `u0` ≥ 0,3 e `u1` < 0,5 nas 3 escolhas, são 4 bênçãos; com `u1` ≥ 0,5 e `u2` ≥ 0,75, nenhuma bênção nas portas e 1 no total.
- **AC-PR-18 [I] R10 — erros.** `chance_3_portas` fora de [0, 1], `cura_pct` fora de [0, 1], `fragmentos_passo_prof` 0 ou `primeira_recompensa` = `provacao`: erros PV1 e PV2; `pesos` com `provacao` = 1: erro PV7; a run não começa.
- **AC-PR-19 [I] R10 — avisos.** O catálogo de fábrica não gera nenhum aviso PV3 a PV6; cura 0 com `chance_3_portas` 0,3: PV3 (e PV6, peso fora da faixa); `cura_pct` 0,45: PV4; pesos 1 / 1 / 4 (bênção 1/6; P(bênção no par) = 1 − 0,4667 = 0,5333, P(bênção na escolha) = 0,3 + 0,7 × 0,5333 = 0,673): PV5; campo fora da faixa: PV6.
- **AC-PR-20 [I] R11 — injeção.** O sistema roda com `RewardTable`, Câmaras, Run, Bênçãos e Economia dublês, sem SceneTree.

**Captura e playtest**

- **AC-PR-21 [V] Visual/Audio — ícones.** Captura com 2 e 3 portas abertas: os ícones se distinguem por forma e valor em tons de cinza e nos 3 simuladores de daltonismo; a quantidade é legível.
- **AC-PR-22 [M] Game Feel — leitura.** Registro com testador, build e contagem: ≥ 80% dizem o que cada porta dá antes de entrar (proposta).

**Morte, fim da run e última câmara** (2026-11-12)

- **AC-PR-23 [L] R2 passo 0 — morte vence a limpeza.** `jogador_morreu` e `camara_limpa` no mesmo passo (câmara com recompensa `fragmentos`): nenhum crédito (`creditar` não é chamado), nenhum `pedir_oferta`, nenhuma porta; a Run encerra com morte.
- **AC-PR-24 [L] R2 passo 1b — `fim_da_run`.** Limpar o índice 5 do Limiar: nenhuma recompensa (nenhum evento `recompensa`, nenhum `pedir_oferta`), nenhuma porta, a Run responde `fim_da_run`. `fim_da_run` e `jogador_morreu` no mesmo passo: vale a morte (AC-PR-23).
- **AC-PR-25 [L] R2 passo 2 — roteamento da oferta.** Recompensa `bencao`: as Portas chamam `pedir_oferta(região, índice da câmara limpa)` e não abrem a tela; `bencao_escolhida` só é aceita depois de `tela_fechada`; as portas abrem só depois dele.

**Emenda Pactos (2026-11-15)** — Fixture PR-P: a Fixture PR com o Limiar de 7
câmaras (Run R3-P) e um dublê de Vínculo e pactos (`encontro_aguardando()`,
`pacto_resolvido`). Os AC-PR-08, 10, 15, 17 e 24 antigos valem só onde não
contrariam os abaixo (a porta `ultima` e o índice 5 sem recompensa saem do
Limiar).

- **AC-PR-26 [L] R2-P 2b — espera o pacto.** GIVEN a câmara do encontro limpa com recompensa `fragmentos` e `encontro_aguardando()` verdadeiro, WHEN `camara_limpa` chega, THEN `recompensa(fragmentos, 2)` sai, as Portas entram em Aguardando pacto e **não** pedem as portas; WHEN chega `pacto_resolvido`, THEN pedem as portas no mesmo passo.
- **AC-PR-27 [L] R2-P 2b — ordem com bênção.** GIVEN o encontro em `Aguardando` e recompensa `bencao`, WHEN a câmara limpa, THEN a ordem é `recompensa` → `pedir_oferta` → `tela_fechada`/`bencao_escolhida` → espera `pacto_resolvido` → portas; um `pacto_resolvido` recebido antes do 2b é lembrado e o 2b segue na hora.
- **AC-PR-28 [L] R2-P 2b — sem espera.** GIVEN `encontro_aguardando()` falso (sem encontro, ou acuada em `Fugiu`), WHEN a câmara limpa, THEN as portas são pedidas sem esperar nada.
- **AC-PR-29 [L] R2-P 2b — duplicado e morte.** Um 2º `pacto_resolvido` é ignorado (portas pedidas uma vez); `jogador_morreu` em Aguardando pacto: nenhuma porta é pedida.
- **AC-PR-30 [L] R2-P 1b — chefe.** GIVEN `camara_limpa(4, chefe)` do índice 6 (abate, Pactuar ou Exorcizar), WHEN chega, THEN nenhum `recompensa`, nenhum `pedir_oferta`, nenhum `creditar` pelas Portas, nenhuma porta; a Run responde `fim_da_run`.
- **AC-PR-31 [L] R1-P — índice 5 comum.** GIVEN a porta `fragmentos` escolhida depois do índice 4, WHEN o índice 5 (p 4) fica limpo, THEN `recompensa(fragmentos, 3)` sai e depois abre 1 porta `chefe`.
- **AC-PR-32 [L] R6-P — portas do Limiar.** Depois do índice 4: 2 ou 3 portas livres, 4 reais do fluxo com a chave do índice 4; depois do 5: 1 porta `chefe`, 0 reais; depois do 6: nenhuma. A porta `ultima` não sai em nenhuma run do Limiar.
- **AC-PR-33 [L] R6-P/R7 — chaves.** As escolhas livres do Limiar usam as chaves 0, 1, 3 e 4; as forçadas (depois do 2 e do 5) consomem 0. Mesma seed: mesmas portas, com ou sem encontro (R12-P).
- **AC-PR-34 [L] F1-P — Fragmentos máximos.** Escolhendo Fragmentos depois dos índices 0, 1, 3 e 4: créditos de porta 2, 2, 3 e 3 = 10.
- **AC-PR-35 [L] F3-P — bênçãos por run.** Escolhendo sempre bênção quando há, a média em 100 000 runs é 4,58 (± 0,05); determinística com `u0` ≥ 0,3 e `u1` < 0,5 nas 4 escolhas: 5 bênçãos; nunca escolhendo: 1.
- **AC-PR-36 [L] R9-P — porta `chefe`.** `porta_escolhida` da porta `chefe` não guarda recompensa; a porta mostra o símbolo do chefe e nenhuma quantidade.
- **AC-PR-37 [I] PV8 — aviso.** Com um pool de bênçãos de 4 e `k` = 4: aviso PV8; o catálogo de fábrica não gera PV8 se o pool tiver ≥ 5.

**(emenda Alpha, 2026-11-22)** Fixture PR-A: árvore de fábrica (Run R10-A), 7
`RoomModelDef`, `RewardTable` com os valores do Alpha, seed fixa, dublês de Run, Câmaras,
Bênçãos e Save.

- **AC-PR-38 [L] R6-A — portas pelo grafo.** Limpar as salas 0, 1, 3, 5: 2, 2, 1 e 1
  portas, com os destinos da tabela R6-A, na ordem esquerda → direita.
- **AC-PR-39 [L] R6-A — portais.** Chefe do reino_0 limpo: 2 portais (reino_1 à esquerda,
  reino_2 à direita); do reino_4: 1 portal (reino_6); do reino_8: 0 e `fim_da_run`.
- **AC-PR-40 [L] R7-A — consumo.** Abrir portas depois da sala 0 (`emboscada` +
  santuário): 4 reais com a chave (`portas`, r, 0) e só a porta da esquerda com
  recompensa; depois da sala 5 (porta `chefe`): 0 reais.
- **AC-PR-41 [L] R7-A — portais distintos.** Os 2 portais do reino_3 nunca mostram o
  mesmo tipo de recompensa (100 000 seeds).
- **AC-PR-42 [L] R8-A — o que mostra.** Porta para `elite_guarda` traz a silhueta do
  guarda do reino e a recompensa; para santuário, "+40% de Vida" sem recompensa
  sorteada; para `camara_chefe` de reino não descoberto, sem nome.
- **AC-PR-43 [L] R13-A — estados.** Depois de escolher a `emboscada` na sala 0:
  `santuario_cura` = `bloqueada`; depois de limpar a 1: as salas 3 e 4 = `alcancavel`
  com recompensa só na 3.
- **AC-PR-44 [L] R13-A — árvore e descoberta.** Com `reinos_vistos` = [`limiar`,
  `reino_1`], na 1ª sala da run `arvore` mostra `descoberto` verdadeiro só para os
  reinos 0 e 1; ao entrar no reino_2, ele passa a `descoberto` e `atual`.
- **AC-PR-45 [L] R13-A — contrato.** Alterar a cópia devolvida por `estado_grafo()` não
  muda a próxima chamada; `grafo_mudou` sai 1 vez por evento da lista do R13-A.
- **AC-PR-46 [L] R14-A — altar.** Vida 100/100, Aceitar: Vida 85 e 1 `pedir_oferta` com
  raridade mínima `rara`; 2ª interação: nada; Recusar: Vida igual, nenhuma oferta.
- **AC-PR-47 [L] R14-A — urna.** Quebrar 5 urnas: saldo igual; nenhum `creditar`.
- **AC-PR-48 [L] F1-A — Fragmentos.** p 0, 5, 6, 9 → 1, 1, 2, 2.
- **AC-PR-49 [L] PV9/PV10.** `pesos.altar` = 1: PV9 e a run não começa; pool de 10
  bênçãos: PV10.
- **AC-PR-50 [L] R14-A — orçamento (emenda Alpha, 2026-11-24).** Com
  `orcamento_portas_run` 4 e `frag_portas_acumulado` 3, uma porta de Fragmentos de p 6
  mostra e paga **+1** (não 2); depois disso, em 1 000 aberturas seguintes nenhuma porta
  é `fragmentos` e cada abertura consome 4 reais; com o orçamento cheio e `sem_bencao`,
  a recompensa vira cura; após `nova_run`, o acumulado volta a 0. `orcamento_portas_run`
  9: PV12.
- **AC-PR-51 [L] R8-A — o que não se mostra (emenda Alpha, 2026-11-24).** A porta para
  `altar_preco` traz só o símbolo do altar, sem texto de custo; a porta para a câmara do
  encontro de pacto é igual à de uma câmara de combate sem encontro (mesmo ícone, mesma
  recompensa sorteada); o ícone de cura é o broto de duas folhas.

## Open Questions

| # | Pergunta | Dono | Resolver até |
|---|---|---|---|
| 1 | D-W16: o cross-review 11-10 recomendou tirar a porta de Fragmentos do sorteio no MVP; o usuário escolheu manter tipos distintos (2026-11-11), então ela fica como a opção de poupar. Os Fragmentos só contam no MVP e só pesam de verdade com a Oficina (Vertical Slice) | game-designer / Economia | GDD de Economia |
| 2 | Altar de Provação (peso, Provação repetida vira bênção, profundidade mínima): fora do MVP, campos reservados | Portas / Alpha | Alpha |
| 3 | Mestre por porta (duas bênçãos diferentes são escolha real, D-W7): fora do MVP | Mestres ofertantes | Vertical Slice |
| 4 | ~~Edição pequena no Conteúdo~~ **Feita em 2026-11-11:** a `RewardTable` perdeu a "cura do Santuário" (é do `RoomTuning`) e ganhou `chance_3_portas`, `primeira_recompensa` e `fragmentos_passo_prof` | — | ✅ |
| 5 | A porta de cura deve ficar fora do sorteio com a Vida cheia? | game-designer | primeiro playtest |
| 6 | Quantidade de Fragmentos da Economia (outras fontes: chefe, vitória) soma com a F1 (D-W8) | Economia de Fragmentos | GDD de Economia |
| 7 | Índice: linha 17 com Run, Bênçãos e Economia em Depends On | usuário / producer | próxima edição do índice |
| 8 | Ordem da Tela de bênção e das portas na pausa e na perda de foco | Tela de bênção / Input | GDD de Tela de bênção |
| 9 *(emenda Pactos)* | ~~Índice 5 recompensado (Run R3-P, F2-P: 10 de portas, totais 25/31) vs. Chefes F6 ("até 7 de portas", 22/28). Esta emenda segue a Run; se o usuário escolher "sem recompensa", voltam a porta `ultima` depois do 4, `k` = 3 e o máximo de 7~~ **Resolvida:** Chefes F6 emendado com o índice 5 recompensado (10/25/31) | usuário; Run; Chefes | ~~antes de aprovar a emenda~~ — |
| 10 *(emenda Pactos)* | ~~A porta `chefe` sem quantidade (R9-P) e a porta da câmara do encontro sem aviso (R12-P)~~ **Resolvida (2026-11-16):** sim, sem quantidade e sem aviso | — | — |
| 11 *(emenda Pactos)* | Pool de bênçãos comporta 5 por run (F3-P, PV8)? | Bênçãos | próxima edição de Bênçãos |
| 12 *(emenda Pactos)* | ~~Nome da consulta `encontro_aguardando()` (contrato pedido a Vínculo e pactos, V41)~~ **Resolvida:** o Vínculo e pactos passa a definir `encontro_aguardando()` (V41) | Vínculo e pactos | ~~próxima edição~~ — |
| 13 *(emenda Alpha)* | ~~Nome "Altar do Pacto" colide com a Doutrina de Pactos e com o vocabulário do Lore Freeze: renomear o modelo e o token~~ **Fechada (2026-11-24, decisão 2):** **Altar do Preço** [PROPOSTA], modelo `altar_preco`, token `altar`; a linha de cânone fica para o Lore Freeze | diretor criativo | resolvida |
| 14 *(emenda Alpha)* | ~~Pool de bênçãos × 12–15 bênçãos por run (F3-A, PV10)~~ **Fechada (2026-11-24, decisão 4):** Tradição repetida sobe de raridade; Épica sai (Bênçãos R2-A, F4-A) | Bênçãos | resolvida |
| 15 *(emenda Alpha)* | ~~Altar como barganha Vida → bênção rara (R14-A) × efeito do código (+22% de dano, +15% de crítico)~~ **Fechada (2026-11-24, decisão 2):** o altar fica só como barganha Vida → bênção rara; o efeito do código é divergência (história de código) | usuário | resolvida |
| 16 *(emenda Alpha)* | Revelar a árvore inteira com reinos desconhecidos em silhueta (R13-A) × esconder os nós não alcançáveis | usuário / ux-designer | playtest A1 |
