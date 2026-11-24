# Run e regiões

> **Status**: Approved (emenda Alpha aprovada pelo usuário em 2026-11-22)
> **Author**: usuário + Claude (design-system, modo Lean; emenda Pactos aprovada pelo usuário em 2026-11-16; emenda Alpha: level-designer, 2026-11-22)
> **Last Updated**: 2026-11-24 (emenda Alpha, revisão final: Fragmento de chefe passa a citar a Economia F3-A; `fragmentos_vitoria` 15; 3 chefes pactuáveis (reinos 0, 2, 5); chefes multiplicam a Vida pela `hp_mult` da F4-A, OQ 18 fechada; ids = slugs; campos da `RegionDef` com os nomes do Conteúdo R1-A; "Profundidade" = `d + 1` na UI; Besta → Laço dos Pactos; AC-RN-08, 48, 50 e 51 ajustados); 2026-11-22 (emenda Alpha, tarefas 19–24: árvore de 9 reinos, 5 camadas por reino com 7 modelos de sala, vitória no chefe do reino_8, renda e multiplicadores por reino com fórmula, resumo com reinos e ramos, chaves de RNG da árvore); 2026-11-18 (consolidação de decisões aprovadas em 2026-11-16); 2026-11-15 (emenda Pactos)
> **Last Verified**: 2026-11-11
> **Implements Pillar**: P2 *A Beira cobra*; P4

> **Nota (2026-11-11, Bênçãos):** pendente: o resumo (R7) lê `tomadas()` da Bênçãos; eventos novos `oferta_aberta`, `oferta_trocada` e `bencao_tomada` para HUD e Telemetria.

> **Nota (2026-11-11, Economia de Fragmentos):** pendente: R4/F2 e o resumo (R7) usam `coletados` lido antes da vitória, `bonus = creditar(vitoria, n)` (o `efetivo`) e `total = coletados + bonus`; linha 155 (Economia) deixa de ser provisória; `fragmentos_vitoria` fica no `RunTuning` (dono único).

> **Nota (2026-11-11, Telemetria local):** pendente: sinais "câmara entrou" e passo vivo em Jogo; `run_iniciada` e `run_encerrada` com o resumo (R7) e o caminho; OQ 7 resolvida; OQ 9 mede-se por `ms_inicio` da 1ª câmara.

> **Nota (2026-11-11, revisão cruzada):** pendente: a Transição de entrada da 1ª câmara (R2 passo 5, sem porta) precisa de definição própria; o sinal de abandono em Bênção está desabilitado (R6).

> **Emenda Pactos (2026-11-15).** O MVP passa a jogar o Limiar **com a Maldição-chefe
> *Soberano do Limiar*** na 7ª câmara (índice 6; `chefes.md` R2, R9, F6). Pactos entra
> como 3ª Doutrina do MVP, com a escolha da dupla de Maldições antes da expedição
> (`maldicoes.md` R2). O texto antigo fica. Cada trecho novo leva a marca
> "(emenda Pactos, 2026-11-15)" e diz o que substitui. Mudam: Summary, Overview, R1–R5,
> R7, R8, R11, estados, interações, F1, F2, knobs, Edge Cases, Dependencies, ACs e OQs.
> Decisões próprias desta emenda foram aprovadas pelo usuário em 2026-11-16.

## Summary

**Run e regiões** é o dono do ciclo de vida da run: começa (seed, arma, estado
inicial, primeira câmara), percorre a sequência da região e termina em **vitória**,
**morte** ou **abandono**, com um resumo para a tela final e a Telemetria. ~~No MVP há
uma região, o Limiar da Beira sem chefe, e a vitória vem ao limpar a 6ª câmara.~~

**(emenda Pactos, 2026-11-15)** Substitui a última frase acima: no MVP o Limiar tem
**7 câmaras jogáveis**, e a 7ª (índice 6) é a da **Maldição-chefe *Soberano do
Limiar*** (`chefes.md`). A vitória vem quando o chefe é **derrotado** (Lâmina,
Ressonância) ou **subjugado** e resolvido (Pactos: a escolha Pactuar ou Exorcizar
acontece **antes** da vitória). A Doutrina é escolhida entre 3 cartas (Lâmina,
Ressonância, ~~Besta do Vínculo~~ **Laço dos Pactos** (emenda Alpha, 2026-11-24; Armas R2c)). Com Pactos, a dupla de Maldições é escolhida antes da
expedição. Ao fim da run nada da run passa adiante, exceto o saldo de Fragmentos e o
registro de pactos e vínculo (`maldicoes.md` R14).

**(emenda Alpha, 2026-11-22)** Substitui "7 câmaras" e "uma região". O Alpha tem
**9 reinos** numa árvore fixa `0→{1,2}→3→{4,5}→6→7→8` (R10-A). Uma run percorre
**7 reinos** e escolhe o ramo duas vezes (depois do reino_0 e do reino_3). Cada reino
tem **5 camadas** montadas a partir de **7 modelos de sala** (R3-A): 5 salas por reino,
**35 por run vencedora**. Cada reino termina num chefe. A vitória vem no chefe do
**reino_8** (R4-A). A renda de uma run completa mira ~~**22–30 Fragmentos**~~ **24–30
Fragmentos** numa vitória (F2-A, Economia F3-A; emenda Alpha, 2026-11-24).
~~Ids: `limiar` (reino_0, Limiar da Beira) e `veio_instavel` (reino_2, Veio Instável);
os outros 7 usam o id neutro `reino_<ordem>`, com o nome aprovado na tabela da R10-A
(`proposta-nomes-9-reinos.md` §1).~~
**(emenda Alpha, 2026-11-24)** Ids: os **slugs** dos nomes aprovados, estáveis
(tabela da R10-A). "reino_N" no texto é apelido pela `ordem`, não id.

> **Quick reference** — Layer: `Feature` · Priority: `MVP` · Key deps: `Câmaras e ondas, Portas e recompensas, Conteúdo orientado a dados, RNG com seed` · **(emenda Pactos, 2026-11-15)** + `Chefes, Vínculo e pactos (por contrato), Maldições (suave)`

## Overview

> `game-designer` e `level-designer` não consultados nesta seção: modo Lean.

**Run e regiões** guarda o que dura a run inteira: a seed, a arma, a região, o
índice da câmara atual e o motivo do fim. Ela não decide o que acontece **dentro**
da câmara (Câmaras e ondas), o que a câmara dá (Portas e recompensas) nem os
inimigos (IA); decide **qual câmara vem**, **quando a run acaba** e **o que fica
dela** (o resumo e os Fragmentos).

- **Começo:** o jogador escolhe a arma na tela de início (Lâmina ou Ressonância); a
  run nasce com seed nova e cai na 1ª câmara, que dá uma bênção.
- **Meio:** a sequência vem da `RegionDef` (Limiar: combate ×3, santuário, combate
  ×2, chefe). No MVP a Run joga as **6 primeiras**; o chefe é reservado.
- **Fim:** vitória ao limpar a 6ª câmara (+15 Fragmentos); morte; ou abandono pelo
  menu de pausa (conta como morte). Os Fragmentos coletados são **mantidos** em
  qualquer fim.
- **Depois:** tela final com o resumo e "Nova run" (sem Campus no MVP).

**(emenda Pactos, 2026-11-15)** Os quatro tópicos acima passam a ser:

- **Começo:** a tela de escolha (Armas R4) mostra **3 cartas**: Lâmina, Ressonância e
  ~~Besta do Vínculo~~ **Laço dos Pactos** (emenda Alpha, 2026-11-24; Armas R2c) (`WeaponDef pactos`, `maldicoes.md:462`). A carta é o juramento do
  MVP: fixa a Doutrina (`lamina`, `ressonancia`, `pactos`). Com Pactos, vem em seguida a
  **escolha da dupla** de Maldições (regras: Vínculo e pactos). Depois, seed nova e a
  1ª câmara, que dá uma bênção.
- **Meio:** a Run joga as **7** câmaras da `RegionDef limiar`: combate ×3, santuário,
  combate ×2 e **chefe** (índice 6, arena fixa, Chefes R2).
- **Fim:** vitória quando o chefe sai da luta: abatido (Lâmina, Ressonância: +6 do
  chefe) ou, em Pactos, subjugado e resolvido por **Pactuar** (0 do chefe) ou
  **Exorcizar** (+6). Em todos os casos a vitória dá +15. Morte e abandono seguem
  iguais.
- **Depois:** tela final e "Nova run". Reset total da run; ficam o saldo de Fragmentos
  e o registro de pactos e vínculo.

A **fantasia** é a da Beira que cobra, mas deixa algo: toda run, vença ou caia, rende
Fragmentos e uma história curta para contar. Sem este sistema as câmaras, as portas e
as bênçãos não teriam começo nem fim.

As regras seguem o cânone (`arenaContent.ts` `ARENA_REGIONS`, `engine.ts:195–233`,
`:388–392`, `:510–533`), com as decisões do usuário de 2026-11-11: vitória ao limpar
a última câmara de combate (sem chefe), Fragmentos mantidos na morte, abandono como
morte, vitória de 15 Fragmentos, arma escolhida na tela de início e "Nova run" na
tela final.

> **→ vira ADR:** onde mora o estado da run (um objeto injetado, não um singleton) e
> como o reset de "Nova run" garante que nada vaza da run anterior.

## Detailed Design

### Core Rules

> `game-designer` e `level-designer` não consultados nesta seção: modo Lean.

**R1. Estados da run:** `Sem run → Escolha de arma → Ativa → Encerrada(vitória |
morte | abandono)`. De Encerrada só se sai por `nova_run` (R8), que **descarta a
seed e os fluxos do RNG** e volta a Escolha de arma.

**R1-P (emenda Pactos, 2026-11-15).** Os estados passam a ser `Sem run → Escolha de
arma → Escolha da dupla (só Pactos) → Ativa → Encerrada(vitória | morte | abandono)`.
Com Lâmina ou Ressonância, Escolha da dupla não existe: Escolha de arma vai direto a
Ativa, como antes. Dentro de Ativa, a câmara do chefe pode ter a fase `Subjugado`
(Chefes R9), que **não** encerra a run.

**R2. Início** (em ordem):
1. a tela de início pede a arma (Lâmina ou Ressonância); a última escolhida vem
   marcada;
2. cria a seed (sorteada, ou `--seed=` em debug; RNG R2);
3. fixa o estado inicial: arma e Doutrina, Vida cheia e os modificadores já
   aplicados (como no cânone: antes da 1ª câmara);
4. pede às Câmaras a câmara de índice 0, com a recompensa `primeira_recompensa` das
   Portas (bênção);
5. a Transição de entrada abre a câmara.

**R2-P (emenda Pactos, 2026-11-15).** Substitui o passo 1 e acrescenta o passo 1b e
uma parte do passo 3:

1. a tela de escolha (dona: Armas R4) mostra **3 cartas**: Lâmina, Ressonância e
   ~~Besta do Vínculo~~ **Laço dos Pactos** (emenda Alpha, 2026-11-24). A última confirmada vem marcada; na primeira vez, `arma_padrao`.
   **No MVP a carta é o juramento:** a arma fixa a Doutrina da run (`lamina`,
   `ressonancia` ou `pactos`), porque Rito e Campus são da fatia vertical (OQ 6). A
   Run guarda a Doutrina e a expõe por `doutrina()` (consulta pedida por Chefes R12).
   Contrato pedido a Armas: R4 passa de 2 para 3 cartas.

1b. **Escolha da dupla** (só se a Doutrina é `pactos`). Depois de confirmar a arma e
   **antes** da seed, a Run entra em Escolha da dupla e pede a dupla a Vínculo e
   pactos (`pedir_dupla()`). As regras da dupla (quais espécies, ordem, tela,
   lembrança da última) são de **Vínculo e pactos**; `maldicoes.md` R2 diz só que a
   1ª escolhida começa em campo e a 2ª na reserva. A Run espera
   `dupla_confirmada(campo, reserva)`; `reserva` e `campo` podem vir vazios. Contrato
   pedido a Vínculo e pactos. Quando a tela aparece:
   - ~~0 espécies pactuadas: sem tela; dupla vazia; o Iniciado luta só com a Besta
     (`maldicoes.md` R2);~~ (emenda Pactos, 2026-11-15) 0 espécies pactuadas: o
     Vínculo V3 concede o Vulto Mudo e segue como dupla de 1, sem tela
     (`dupla_confirmada(vulto_mudo, "")`); dupla vazia só existe com dublê;
   - 1 espécie pactuada: sem tela; ela vai a campo, sem reserva;
   - 2 ou mais: tela de Vínculo e pactos.
   Voltar (Esc) na tela da dupla devolve à escolha de arma, sem criar seed.

3. (acréscimo) com Pactos, a Run entrega a dupla às Maldições, que montam o estado
   inicial delas (`maldicoes.md` R2, R10, R11). A Run não guarda números das
   Maldições.

**R3. Sequência.** A `RegionDef` da região ativa dá a sequência de tipos de câmara
(Limiar: 7, com o chefe por último). `RunTuning.camaras_jogaveis` (por região;
Limiar = **6**) limita quantas o MVP joga. A Run guarda a **região** e o **índice**
`i` da câmara e responde às Câmaras e às Portas: o tipo da câmara `i + 1` se
`i + 1 < camaras_jogaveis`, senão `fim_da_run`. Índices 0 a 5: combate ×3, santuário
(3), combate ×2. O chefe (6) é reservado: a Run nunca o entra e pedir para montá-lo
é o erro RN3.

**R3-P (emenda Pactos, 2026-11-15).** Substitui `Limiar = 6` e a frase do chefe
reservado:
- `RunTuning.camaras_jogaveis` do Limiar passa a **7**. Índices 0 a 6: combate ×3,
  santuário (3), combate ×2, **chefe (6)**.
- No índice 5 a próxima é `chefe`; no índice 6, `fim_da_run`.
- As Câmaras montam a câmara 6 com a arena fixa do chefe (Câmaras R14, Chefes R2),
  com `p = 4` (Chefes R2).
- Montar o índice 6 deixa de ser erro. RN3 passa a valer para índice
  `≥ camaras_jogaveis`.
- **Índice 5 vira câmara de combate comum.** Ele deixa de ser a
  "última câmara jogável" das Portas (R2 passo 1b, R6):
  - a porta depois do índice 4 deixa de ser a forçada `ultima` e vira escolha livre;
  - limpar o índice 5 dá a recompensa dessa porta (Fragmentos com `p = 4`: `2 +
    floor(4/3) = 3`, Portas F1);
  - limpar o índice 5 abre 1 porta forçada `chefe` (Portas R6).
  Motivo: a regra do usuário de 2026-11-12 ("a última câmara não dá recompensa")
  continua literal, porque a última agora é o chefe. Uma cura ou bênção antes do
  chefe também tem uso real. Contrato pedido a Portas (R2 1b, R6, F2: 4 escolhas
  livres). ~~Conflito com Chefes F6, que conta "até 7 de portas": ver F2-P.~~
  (emenda Pactos, 2026-11-15) Conflito resolvido: Chefes F6 foi emendado e conta
  10/25/31, como F2-P.

**R4. Vitória.** Vale quando chega `camara_limpa(p, tipo)` com `i = camaras_jogaveis
− 1`. (O santuário, índice 3, emite o mesmo evento e **não** encerra a run.) Em
ordem:
1. **a última câmara não dá recompensa** (decisão do usuário, 2026-11-12): as Portas
   não concedem nada (nem bênção, nem Fragmentos, nem cura) e não pedem oferta
   (Portas R2 passo 1b);
2. a Run responde `fim_da_run` e as Portas **não abrem portas** (Portas R2 passo 1b);
3. a Run lê `coletados_run()`, credita a vitória (`creditar(vitoria, fragmentos_vitoria)`, 15), **monta o resumo** (R7: coletados, bônus, total) e só então emite `run_encerrada(vitória)` e abre a
   tela final **sem Transição** (a tela final entra por si).

**Divergência do cânone, declarada:** em `engine.ts:513–525` a vitória vem no chefe
e sem recompensa de sala; aqui, sem chefe, a última câmara **também não dá
recompensa**: limpar o índice 5 só dá a vitória (+15). A porta depois do índice 4 é
a forçada `ultima` (Portas R6). Os 6 do chefe (`bossFragments`) ficam reservados.

**R4-P. Vitória com chefe (emenda Pactos, 2026-11-15).** Substitui a divergência
acima: a vitória volta a vir no chefe, como no cânone (`engine.ts:513–525`), e os 6 do
chefe deixam de ser reservados.

1. **Gatilho.** A vitória vale quando chega `camara_limpa(4, chefe)` com `i = 6`
   (`camaras_jogaveis − 1`). As Câmaras só emitem esse evento **depois** do desfecho
   do chefe (Chefes R9, F6):
   - **Lâmina ou Ressonância:** o chefe zera a Vida, há o hitstop de chefe (36
     passos), o chefe fica `Morto`, Chefes pede `creditar(chefe, 6)` e sai
     `camara_limpa`;
   - **Pactos:** depois do hitstop o chefe fica `Subjugado` e sai
     `chefe_subjugado("soberano_do_limiar")`. Vínculo e pactos abre a escolha.
     **Pactuar**: 0 Fragmentos do chefe e o pacto é registrado. **Exorcizar**:
     `creditar(chefe, 6)`. Só depois sai `camara_limpa`. **A escolha acontece antes
     da vitória.**
2. **Depois do gatilho**, valem os passos 1 a 3 da R4 aplicados ao índice 6: nenhuma
   recompensa de Portas, `fim_da_run`, nenhuma porta, a Run lê `coletados_run()` (que
   **já inclui** os 6 do chefe, se creditados), credita a vitória (15), monta o resumo,
   emite `run_encerrada(vitória)` e abre a tela final sem Transição.
3. **Desfecho do chefe no resumo.** A Run registra `desfecho_chefe`:
   - `abatido`: chegou `camara_limpa(4, chefe)` sem `chefe_subjugado` antes;
   - `pactuado` ou `exorcizado`: pelo evento `chefe_escolhido(id, escolha)` de
     Vínculo e pactos (contrato pedido a Vínculo e pactos).
   A Run **não** cria eventos `chefe_derrotado` nem `chefe_pactuado`: o desfecho vai no
   resumo e em `run_encerrada`. (`chefe_derrotado` em Chefes CH-A1 é gancho de áudio,
   não evento lógico.)
4. **Run em `Subjugado`.** A run continua **Ativa** até `camara_limpa(4, chefe)`. A
   pausa abre, mas **"Abandonar run" fica desabilitado** de `chefe_subjugado` até a
   vitória, como em Bênção (R6): a escolha não se abandona no meio.
5. **Índice 3 e índice 5** emitem `camara_limpa` e **não** encerram a run.

**R5. Morte.** `jogador_morreu` (Combate R13) congela o jogo e encerra a run com
motivo `morte`. Os Fragmentos coletados são **mantidos** (R8). A recusa de morte é
do Combate e não encerra nada. Se `jogador_morreu` e `camara_limpa` chegarem no mesmo
passo, **vale a morte**: o Combate processa a morte nos seus itens (R1 do Combate),
antes do item 10 das Câmaras, e a Run ignora a `camara_limpa` desse passo. A tela
final abre quando o estado Morte do Combate termina; a Run não soma atraso.

**R5-P (emenda Pactos, 2026-11-15).** A morte vale igual na câmara do chefe. Morte no
mesmo passo em que o chefe zera a Vida: vale a morte, sem `chefe_subjugado` nem
`camara_limpa` (Chefes, Edge Cases). Em `Subjugado` o jogador não sofre dano (Chefes
R9); se `jogador_morreu` chegar mesmo assim, vale a morte, sem pacto do chefe, sem
crédito do chefe e sem vitória. A morte da Maldição (Exausta) não encerra nada
(`maldicoes.md` R9, R15).

**R6. Abandono.** O menu de pausa tem "Abandonar run", com confirmação. A pausa **abre em Jogo e em Bênção** (Input R10 é a fonte, decisão da revisão cruzada de 2026-11-11); **em Bênção, "Abandonar run" fica desabilitado** (a oferta não se abandona no meio). Encerra a
run com motivo `abandono`: mantém os Fragmentos e não dá a vitória.

**R7. Resumo da run** (tela final e Telemetria), 10 campos: motivo, seed (texto,
RNG R8), arma, câmaras limpas (o **santuário conta**: uma vitória dá 6), bênçãos
tomadas, Fragmentos coletados, bônus de vitória, total (F2), abates e duração (F3).
É montado ao encerrar e não muda depois.

**R7-P (emenda Pactos, 2026-11-15).** O resumo passa a ter **12 campos**: os 10 acima
e mais:
- `desfecho_chefe`: `abatido`, `exorcizado`, `pactuado` ou `nenhum` (sem vitória);
- `dupla`: ids da Maldição de campo inicial e da reserva (vazio fora de Pactos ou com
  0 pactuadas).
Uma vitória dá câmaras limpas = **7** (santuário e chefe contam). Fragmentos
coletados incluem os do chefe (F2-P).

**R8. Nova run.** A tela final oferece "Nova run": volta a Escolha de arma e reinicia
pela R2 com seed nova (sem Campus no MVP). **Reset total** de tudo que é da run:
Câmaras, Selos, VFX, status, bênçãos, abates, duração e o fluxo de cada RNG; o **Fluxo volta ao valor inicial do Selo** (`fluxo_max`, Selo R1).
**Fica fora do reset o saldo de Fragmentos**, que é da Economia de Fragmentos (conta
que atravessa as runs; a persistência entre sessões é a OQ 5): é isso que "mantém os
Fragmentos" significa em R5 e R6.

**R8-P (emenda Pactos, 2026-11-15).** O reset total inclui também:
- tudo das Maldições na run (`maldicoes.md` R14): dupla, Vida, Pronta ou Exausta,
  recarga da Troca, marca ~~do Virote~~ do Laço (`marca_laco`; emenda Alpha, 2026-11-24), atrações e imobilizações;
- o chefe e os lacaios invocados, com a fase `Subjugado`.
Ficam **fora do reset**, como o saldo: o **registro de pactos e o vínculo** de cada
espécie (dono: Vínculo e pactos; `maldicoes.md` R14: "ao fim da run nada passa
adiante, exceto o vínculo"). Vale para vitória, morte e abandono. Um pacto feito na
run (encontro especial ou chefe) **fica** mesmo se a run acabar em morte ou abandono
(dono da regra: Vínculo e pactos). A Nova run volta a Escolha de
arma com a última arma marcada e, com Pactos, pede a dupla de novo (R2-P 1b).

**R9. `p_max`.** A Run **lê** o `p_max(região)` das Câmaras (dono único: Câmaras R3;
câmaras de combate da região − 1; 4 no Limiar). O `ArmasTuning.p_max` continua como
alias.

**R10. Várias regiões (reservado).** A interface já aceita uma lista de regiões (o
Veio Instável depois do Limiar), com `camaras_jogaveis` **por região**: ao esgotar
uma região que não é a última, a próxima começa na câmara 0 e o índice da região
entra no orçamento de onda (Câmaras F1). ~~No MVP há **uma região**; o resto fica
reservado (Alpha).~~ *(Substituída pela R10-A, emenda Alpha, 2026-11-22.)*

**R11. Injeção.** Recebe `RegionDef`, `RunTuning` (arma padrão, `camaras_jogaveis`,
`fragmentos_vitoria`), o RNG (com um provedor de entropia injetável) e os eventos de
Câmaras, Portas e Combate. Os testes montam tudo em memória.

**R11-P (emenda Pactos, 2026-11-15).** Recebe também: os eventos de Chefes
(`chefe_subjugado`) e de Vínculo e pactos (`dupla_confirmada`, `chefe_escolhido`), e a
chamada `pedir_dupla()` de Vínculo e pactos. Fornece `doutrina()` a Chefes (R12 de
Chefes). `RunTuning.camaras_jogaveis` do Limiar = 7; `arma_padrao` aceita `pactos`.
Os testes usam dublês de Chefes e de Vínculo e pactos.

#### Regras da emenda Alpha (emenda Alpha, 2026-11-22)

> Pedidas por `tarefas-alpha-gdds.md` (tarefas 19–24) e `proposta-alpha.md` §9.3.
> O texto antigo fica; onde diverge, vale a regra "-A". Estado do código descrito,
> não editado: `arvore_dos_reinos.gd` (9 nós, sem RNG), `mapa_masmorra.gd` (7
> modelos em 5 camadas), `bioma_fauna.gd` (3 comuns + 1 guarda por reino),
> `catalogo_campanha.gd` (4 regiões antigas).
>
> **Pilar(es): Rejogabilidade, Profundidade, Identidade — Evidência de conclusão:**
> testes gdUnit de AC-RN-39 a AC-RN-50 verdes; uma run vencedora jogada do reino_0
> ao reino_8 pelos dois ramos, com captura da árvore na Transição de reino; telemetria
> de playtest com renda média de uma run completa entre 22 e 30 Fragmentos.

**Vocabulário.** `r` = reino, pela ordem na árvore (0–8). `d(r)` = ~~profundidade na
árvore~~ camada do grafo de reinos (0–6). `t(r)` = tier (1–3). `a(r)` = marca de ramo:
−1 seguro, +1 arriscado, 0 sem irmão. Valores fixos do Alpha, guardados na `RegionDef`
(Conteúdo, tarefa 37):

**(emenda Alpha, 2026-11-24) Nomes de campo e "Profundidade".** A `RegionDef` usa a
tabela única do **Conteúdo R1-A**: `id`, `ordem`, `conexoes`, `d`, `a`, `tier` (aqui
`t`), `hp_mult`/`dmg_mult` (valores da F4-A), `fragmentos_chefe` (Economia F3-A),
`arena_escala`, `fauna {comuns, guarda, encontros}`, `props`, paleta, mecânica, arena
do chefe e chaves de texto. Onde este GDD diz `filhos`, leia `conexoes`; onde diz
`frag_chefe` como campo, leia `fragmentos_chefe`. **"Profundidade"** só existe na UI:
`profundidade = d + 1` (1–7). Não há campo `profundidade`: o antigo vira `ordem`; no RNG
o termo é "índice da sala"; nas Câmaras o `p` é "nível de onda".

| Ordem | Id | Nome | `d` | `t` | `a` | Filhos (`conexoes`) |
|---|---|---|---|---|---|---|
| 0 | ~~`limiar`~~ `limiar_da_beira` | Limiar da Beira (canônico) | 0 | 1 | 0 | 1, 2 |
| 1 | ~~`reino_1`~~ `floresta_dos_sussurros` | Floresta dos Sussurros (canônico) | 1 | 1 | −1 | 3 |
| 2 | `veio_instavel` | Veio Instável (canônico) | 1 | 1 | +1 | 3 |
| 3 | ~~`reino_3`~~ `fornalha_morta` | Fornalha Morta | 2 | 2 | 0 | 4, 5 |
| 4 | ~~`reino_4`~~ `margem_alagada` | Margem Alagada | 3 | 2 | −1 | 6 |
| 5 | ~~`reino_5`~~ `escarpas_suspensas` | Escarpas Suspensas | 3 | 2 | +1 | 6 |
| 6 | ~~`reino_6`~~ `observatorio_despedacado` | Observatório Despedaçado | 4 | 3 | 0 | 7 |
| 7 | ~~`reino_7`~~ `fendas_cinzentas` | Fendas Cinzentas | 5 | 3 | 0 | 8 |
| 8 | ~~`reino_8`~~ `garganta_da_beira` | Garganta da Beira | 6 | 3 | 0 | — |

Nomes aprovados em `design/narrative/proposta-nomes-9-reinos.md` §1 (aprovação
repassada pela coordenação em 2026-11-22; linha de cânone [PROPOSTA] a registrar pelo
usuário no repo Khaeros, tarefa 47). Os ids ~~ficam neutros e~~ **nunca** são renomeados
(emenda Alpha, 2026-11-24: ids = slugs estáveis; os ids antigos do código migram na
story-015): o nome mora na chave de tradução da `RegionDef`, o id mora no Save (R16-A). No texto
in-world, "zona" no lugar de "reino" é decisão do usuário (proposta §1).

O ramo arriscado (reino_2, reino_5) bate mais forte (F4-A) e paga mais no chefe
(F2-A). O código já trata o reino 2 e o reino 5 como mais duros que os irmãos
(`arvore_dos_reinos.gd`, `hp_mult` 1,65 × 1,35 e 2,80 × 2,40).

**R3-A. Sequência dentro do reino** (tarefa 19). Substitui R3, R3-P e a sequência linear
"combate ×3, santuário, combate ×2, chefe". Todo reino usa o mesmo grafo de **7 modelos
de sala** (`RoomModelDef`, Conteúdo) em **5 camadas**:

| Índice | Camada | Modelo | Tipo (Câmaras R1-A) | Combate? | Saídas |
|---|---|---|---|---|---|
| 0 | 0 | `atrio` | `combate` | sim | 1, 2 |
| 1 | 1 | `emboscada` | `emboscada` | sim | 3, 4 |
| 2 | 1 | `santuario_cura` | `santuario` | não (pacífica) | 3, 4 |
| 3 | 2 | `combate_denso` | `combate_denso` | sim | 5 |
| 4 | 2 | ~~`altar_pacto`~~ `altar_preco` (Altar do Preço, emenda Alpha, 2026-11-24) | `altar_preco` (tipo das Câmaras; renomear lá) | não (pacífica) | 5 |
| 5 | 3 | `elite_guarda` | `elite_guarda` | sim | 6 |
| 6 | 4 | `camara_chefe` | `chefe` | chefe | portal(is) de reino (R10-A) |

- A Run guarda o **reino** `r` e o **índice da sala** `i` (0–6) e responde às Câmaras e
  às Portas com as saídas do grafo. Cada reino visita **exatamente 5 salas**, uma por
  camada. A escolha na camada 1 e na 2 é feita pela porta (Portas R6-A).
- O grafo é **fixo** no Alpha: o RNG não muda os modelos nem as ligações. A variação
  vem das ondas, do layout, das recompensas sorteadas e do ramo (decisão de design:
  estrutura legível; variação de modelos por reino fica para depois do Alpha, OQ 15).
- `RunTuning.camaras_jogaveis` deixa de ser lido na árvore. Fica só para o modo de
  teste linear do MVP (Limiar com 7 câmaras), que continua válido em fixture.
- `p` de cada sala é das Câmaras (Câmaras R3-A: `p = camada × t(r)`).

**R10-A. Árvore dos reinos** (tarefa 20). Substitui R10.
1. **Grafo.** Acíclico, com uma raiz (reino_0), uma folha (reino_8) e as ligações da
   tabela acima, lidas da `RegionDef` (~~`filhos`~~ `conexoes`, emenda Alpha, 2026-11-24). Todo caminho da raiz à folha tem
   **7 reinos**. A validação (RN4, Conteúdo) recusa ciclo, nó sem caminho até a
   folha, mais de uma raiz ou folha, e caminhos de comprimentos diferentes.
2. **Fim do reino.** Quando o chefe de um reino `r ≠ 8` sai da luta (R4-A), a câmara
   fica limpa e as Portas abrem **um portal por filho** de `r` (Portas R6-A): 2 no
   reino_0 e no reino_3, 1 nos outros.
3. **Escolha de ramo.** Interagir com um portal escolhe o reino filho. A escolha é
   **irreversível** na run: o irmão fica `bloqueado`. A Run emite
   `ramo_escolhido(de, para, opcoes)` (mesmo com 1 portal, `opcoes` de tamanho 1).
4. **Transição de reino.** O portal abre a Transição (Combate R1) com a cartela do
   reino (apresentação: nome ou "Reino desconhecido", tier, marca de ramo). No quadro
   da metade do wipe a Run troca `r`, zera `i` para 0 e emite
   `reino_entrou(r, d, t, a)`. Vida, Fluxo, Carga do Selo, bênçãos, Maldições e
   recursos da run **passam** de um reino a outro sem mudança; só o estado da câmara
   é desfeito (Câmaras).
5. **Descoberta.** A primeira entrada num reino em qualquer run emite
   `reino_descoberto(id)` para o Save (`save-e-perfil.md` R16-A). A árvore inteira
   aparece desde o início da run; o que a descoberta revela é regra de Portas R13-A.

**R4-A. Vitória e chefes intermediários** (tarefa 21). Substitui o gatilho da R4-P.
- **Vitória:** só no chefe do **reino_8**: `camara_limpa(4 × t, chefe)` com `r = 8` e
  `i = 6`. Valem os passos 1 a 3 da R4 aplicados a essa câmara (sem recompensa de
  Portas, `fim_da_run`, crédito de `fragmentos_vitoria`, resumo, tela final sem
  Transição).
- **Chefe intermediário** (`r < 8`): o desfecho segue Chefes R9 igual ao do reino_8
  (abate; ou, em Pactos e com chefe pactuável, `Subjugado` → escolha → limpa; quais
  são pactuáveis é de Chefes, tarefa 36; **emenda Alpha, 2026-11-24:** os chefes dos
  reinos **0, 2 e 5** — Soberano do Limiar, Guardião do Rito e o chefe das Escarpas
  Suspensas; os outros 6 só saem por abate). Depois de `camara_limpa`: nenhuma recompensa
  de Portas, **nenhum** `fim_da_run`, a run segue `Ativa` e as Portas abrem os portais
  (R10-A passo 2). "Abandonar run" fica desabilitado em `Subjugado`, como na R4-P.
- **Papel dos chefes intermediários:** fecham o reino, pagam `frag_chefe(r)` (~~F2-A~~
  Economia F3-A, emenda Alpha, 2026-11-24; creditado pelos Chefes) e são o pico de intensidade de cada reino. Não dão bênção
  nem cura (a recompensa antes do pico vem da sala de elite, Portas R1-A).

**R7-A. Resumo com reinos e ramos** (tarefa 23). Acrescenta 3 campos aos 12 da R7-P
(**15 campos**):
- `reinos`: lista ordenada dos reinos entrados, cada um com `id`, `d`, `a`,
  `salas_limpas` (0–5) e `desfecho_chefe` (`abatido`, `exorcizado`, `pactuado` ou
  `nenhum`);
- `ramos`: lista das escolhas de ramo, cada uma `{de, para, opcoes}`;
- `reino_final`: id do reino em que a run terminou.
O campo `desfecho_chefe` da R7-P passa a ser o do **reino_final**. "Câmaras limpas"
conta todas as salas da run: uma vitória dá **35**.

**R8-A. Reset da árvore.** A `nova_run` também zera o reino atual, o índice da sala,
os bloqueios de ramo e a lista `reinos`. As descobertas (R10-A passo 5) ficam: são do
perfil, como o saldo de Fragmentos.

**R11-A. Injeção.** Recebe as 9 `RegionDef` (com ~~`d`, `t`, `a`, `filhos`,
`hp_mult`, `dmg_mult`, `frag_chefe`~~ `id`, `ordem`, `d`, `tier`, `a`, `conexoes`,
`hp_mult`, `dmg_mult`, `fragmentos_chefe` — nomes do Conteúdo R1-A, emenda Alpha,
2026-11-24), os 7 `RoomModelDef` e o perfil de descobertas
(leitura, do Save). Emite `reino_entrou`, `ramo_escolhido`, `reino_descoberto` e
`reino_concluido(id)` (quando o chefe do reino sai da luta, R4-A). É dona do conteúdo
da seção `[arvore]` do Save (`save-e-perfil.md` R16-A: `escrever()`/`ler()`). Os
testes montam uma árvore dublê em memória (por exemplo 3 nós `0→{1,2}`).

**R12-A. RNG da árvore e das salas** (tarefa 24, com `rng-com-seed.md` R3-A). A Run
informa ao RNG a chave **região = ordem do reino na árvore** (0–8), não a posição do
reino na run; e ~~**profundidade = índice da sala no reino**~~ **índice da sala** no
reino (0–6; termo da emenda Alpha, 2026-11-24). Assim o reino_3 tem
as mesmas salas pela mesma seed, venha a run do reino_1 ou do reino_2. A árvore em si
**não sorteia nada** (como no código). As escolhas de ramo entram no caminho do
contrato de reprodução (RNG R7-A).

### States and Transitions

| Estado | Entra quando | Sai para |
|---|---|---|
| Sem run | o jogo abre | Escolha de arma |
| Escolha de arma | o jogador abre "Jogar", ou `nova_run` na tela final (que descarta a seed e os fluxos) | Ativa (R2) |
| Ativa | a seed e a 1ª câmara estão prontas | Encerrada (R4, R5 ou R6) |
| Encerrada | vitória, morte ou abandono | Escolha de arma (por `nova_run`) |

**Dentro de Ativa**, a Run só guarda o índice da câmara; combate, limpa e portas são
das Câmaras e das Portas. **O jogo para** em Morte e na tela final. O resumo (R7) é
montado uma vez, ao encerrar.

**(emenda Pactos, 2026-11-15)** Tabela de estados com a dupla e o chefe:

| Estado | Entra quando | Sai para |
|---|---|---|
| Sem run | o jogo abre | Escolha de arma |
| Escolha de arma | "Jogar", `nova_run`, ou Esc na Escolha da dupla | Escolha da dupla (Doutrina `pactos` e ≥ 2 pactuadas); senão Ativa (R2) |
| Escolha da dupla | arma `pactos` confirmada e ≥ 2 espécies pactuadas (R2-P 1b) | Ativa (`dupla_confirmada`); Escolha de arma (Esc) |
| Ativa | a seed e a 1ª câmara estão prontas | Encerrada (R4-P, R5 ou R6) |
| Encerrada | vitória, morte ou abandono | Escolha de arma (por `nova_run`) |

Dentro de Ativa, na câmara 6: luta → (Pactos) `Subjugado` → escolha → `camara_limpa(4,
chefe)` → vitória. Em `Subjugado` o mundo segue em passos vivos, a pausa abre e
"Abandonar run" fica desabilitado (R4-P passo 4).

### Interactions with Other Systems

| Sistema | Recebe da Run | Fornece à Run | Dono da interface |
|---|---|---|---|
| Câmaras e ondas | a próxima câmara e o tipo, a câmara de índice 0 (R2) | `camara_limpa(p, tipo)`, `p_max` (dono: Câmaras R3) | Câmaras (portas); Run (sequência) |
| Portas e recompensas | a próxima câmara e `fim_da_run` (sem portas e sem recompensa na última) | a recompensa concedida (nenhuma na última câmara) | Portas |
| RNG com seed | criação e fim da seed; região e índice da câmara | os fluxos | RNG |
| Combate núcleo | — | `jogador_morreu` | Combate |
| Conteúdo orientado a dados | — | `RegionDef`, `RunTuning` | Conteúdo |
| Bênçãos (Tradições) | a lista de bênçãos tomadas (resumo) | as bênçãos tomadas | Bênçãos; **provisório** |
| Economia de Fragmentos | `fragmentos_vitoria` e o resumo ao encerrar | a conta da run | Economia; **provisório** |
| Armas das Doutrinas | a arma escolhida | `p_max` (alias do das Câmaras) | Run |
| Input e controle | o estado Encerrada (contexto de menu) | "abandonar" | Input |
| HUD | o estado de jogo do orquestrador (Combate R1), mais Escolha de arma e Encerrada | — | apresentação |
| Tela final, Áudio, Telemetria | resumo, motivo, seed | — | apresentação |

**(emenda Pactos, 2026-11-15)** Linhas novas:

| Sistema | Recebe da Run | Fornece à Run | Dono da interface |
|---|---|---|---|
| Chefes | `doutrina()` (Chefes R12); a câmara 6 na sequência | `chefe_subjugado`; `camara_limpa(4, chefe)` via Câmaras; `creditar(chefe, 6)` direto na Economia | Chefes |
| Vínculo e pactos | `pedir_dupla()` (Pactos); o fim da run | `dupla_confirmada(campo, reserva)`; `chefe_escolhido(id, escolha)` | Vínculo e pactos (**contrato pedido**) |
| Maldições | a dupla no início; o reset (R8-P) | — | Maldições |
| Armas das Doutrinas | 3 cartas na tela de escolha | a arma e a Doutrina | Armas (**contrato pedido**: R4 com 3 cartas) |
| Telemetria | resumo com `desfecho_chefe` e `dupla` | — | Telemetria |

**(emenda Alpha, 2026-11-22)** Dentro de Ativa, a árvore acrescenta subestados:

| Subestado de Ativa | Entra quando | Sai para |
|---|---|---|
| Sala `i` do reino `r` | Transição de sala ou de reino | Sala seguinte (porta) ou Fim de reino (chefe limpo) |
| Fim de reino (`r < 8`) | `camara_limpa(chefe)` com `r < 8` | Transição de reino (portal escolhido) |
| Transição de reino | interação com um portal | Sala 0 do reino filho (`reino_entrou`) |
| Vitória | `camara_limpa(chefe)` com `r = 8` | Encerrada (R4-A) |

A pausa não abre na Transição de reino (como em qualquer Transição, R6).

## Formulas

**F1. Câmaras jogáveis e `p_max`.** Câmaras jogáveis = índice da última câmara
jogável + 1 (Limiar: 6). A Run lê o `p_max` das Câmaras (R3: câmaras de combate da
região − 1; Limiar: **4**).

**F2. Fragmentos de um fim.** total = coletados + (`fragmentos_vitoria` se vitória,
senão 0). No Limiar o máximo coletado é 7 (portas de 2, 2 e 3 nos índices 1, 2 e 4;
a última câmara não dá recompensa). Exemplos: coletou 7 e venceu → 22; coletou 7 e
morreu → 7; coletou 4 e abandonou → 4.

**F3. Duração.** Passos em estado Jogo, **incluindo os de hitstop** (o relógio do
mundo avança); sem pausa, Bênção, menus nem Transição. Segundos = passos ÷ 60, só
para exibir.

**F1-P (emenda Pactos, 2026-11-15).** Câmaras jogáveis no Limiar = **7** (índice 6 é o
chefe). `p_max` continua **4**: o chefe não é câmara de combate e usa `p = 4` (Chefes
R2; Câmaras R3).

**F2-P (emenda Pactos, 2026-11-15).** `total = coletados + bonus`, como antes.
`coletados` agora inclui `frag_chefe`:
- `frag_chefe = 6` se o chefe foi abatido ou exorcizado;
- `frag_chefe = 0` se foi pactuado, ou se a run não chegou ao desfecho (Chefes F6).

Portas com o índice 5 recompensado (R3-P): Fragmentos nos índices 1,
2, 4 e 5, com `p` 1, 2, 3 e 4 = **2, 2, 3, 3** (máx. 10).

| Caso | Portas | Chefe | Vitória | Total |
|---|---|---|---|---|
| Lâmina/Ressonância, máx., vence | 10 | 6 | 15 | **31** |
| Pactos, máx., exorciza | 10 | 6 | 15 | **31** |
| Pactos, máx., pactua | 10 | 0 | 15 | **25** |
| Qualquer, mín., vence (abate) | 0 | 6 | 15 | **21** |
| Pactos, mín., pactua | 0 | 0 | 15 | **15** |
| Máx., morre no chefe | 10 | 0 | 0 | **10** |

~~Se o índice 5 **não** for recompensado (leitura de Chefes F6): portas máx. 7, totais
28 / 28 / 22 / 21 / 15 / 7.~~ (emenda Pactos, 2026-11-15) Chefes F6 foi emendado
(10/25/31) e já segue esta tabela (aprovado em 2026-11-16).

### Fórmulas da emenda Alpha (emenda Alpha, 2026-11-22)

> `systems-designer` e `economy-designer` não consultados: modo Lean. Balanceamento
> **NOT ASSESSED** em jogo; os valores são proposta inicial com faixa segura. `round`
> arredonda x,5 para longe do zero (Conteúdo F7).

**F1-A. Salas e `p_max` na árvore.** Substitui F1 e F1-P na árvore.

`salas_run_vencedora = camadas_por_reino × reinos_por_caminho = 5 × 7 = 35`
`p(sala) = camada × t(r)` (dono: Câmaras R3-A) ; `p_max(r) = 4 × t(r)`

| Variável | Tipo | Faixa | Fonte |
|---|---|---|---|
| camada | int | 0–4 | `RoomModelDef` |
| `t(r)` | int | 1–3 | `RegionDef` |
| `p_max(r)` | int | 4, 8 ou 12 | calculado |

**Exemplo:** Limiar (`t` 1): `p_max` = 4, igual ao MVP; o chefe usa `p = 4`, como
Chefes R2. Reino_8 (`t` 3): a sala de elite tem `p = 9`, o chefe `p = 12`.

**F2-A. Renda por reino e por run** (tarefa 22). Substitui F2-P na árvore.

`renda_run = Σ renda(r) para r nos reinos entrados + bonus`
`renda(r) = frag_portas(r) + frag_chefe(r)`
`frag_portas(r) = Σ fragmentos(p)` nas salas limpas de `r` cuja recompensa foi Fragmentos (Portas F1-A)
~~`frag_chefe(r) = chefe_base + floor(d(r) / chefe_passo) + chefe_ramo × [a(r) = +1]` ; 0 se pactuado ou sem desfecho~~
**(emenda Alpha, 2026-11-24)** `frag_chefe(r) = RegionDef.fragmentos_chefe` do reino,
calculado pela **Economia F3-A** (dona única da fórmula; a Run só soma). Vale 0 se
pactuado ou sem desfecho. Com os padrões da Economia: 2/1/2/1/1/2/1/1/2 (reinos 0–8).
`frag_portas_run = Σ frag_portas(r) ≤ orcamento_portas_run` (4, Portas R14-A)
`bonus = fragmentos_vitoria` se vitória, senão 0

| Variável | Tipo | Faixa segura | Inicial (proposta) | Fonte |
|---|---|---|---|---|
| `d(r)` | int | 0–6 | tabela R10-A | `RegionDef` |
| `a(r)` | int | −1, 0, +1 | tabela R10-A | `RegionDef` |
| ~~`chefe_base`~~ | ~~int~~ | ~~0–3~~ | ~~1~~ | ~~`RegionDef`/Economia~~ (sai: Economia F3-A) |
| ~~`chefe_passo`~~ | ~~int~~ | ~~2–6~~ | ~~3~~ | ~~Economia~~ (sai) |
| ~~`chefe_ramo`~~ | ~~int~~ | ~~0–2~~ | ~~1~~ | ~~Economia~~ (sai) |
| `fragmentos_chefe` | int | 1–3 | Economia F3-A | `RegionDef` |
| `fragmentos_vitoria` | int | ~~0–15~~ 0–35 | ~~**6** (era 15)~~ **15** (emenda Alpha, 2026-11-24) | `RunTuning` |
| `fragmentos(p)` | int | 1–3 | Portas F1-A | `RewardTable` |
| `orcamento_portas_run` | int | 0–8 | 4 | `RewardTable` (Portas R14-A) |

**Alvo (nota da Oficina, 2026-11-22):** com a Oficina em **350**, a renda média de
uma **run completa vencedora** fica em **22–30 Fragmentos**. A Economia calibra os
números (tarefa 39); esta fórmula só fixa a forma e o alvo.

~~`frag_chefe` com os valores iniciais: d 0, 1, 2 → 1; d 3, 4, 5 → 2; d 6 → 3; +1 no
reino_2 e no reino_5. Soma num caminho: **12** (dois ramos seguros) a **14** (dois
arriscados).~~

~~Tabela de perfis com `fragmentos_vitoria` 6 (18 / 27 / 55 / 14), exemplo 27 e
divergências da versão de 2026-11-22: substituídos abaixo.~~

**(emenda Alpha, 2026-11-24) Contas com a Economia F3-A.** Chefes num caminho (abate):
rota pobre `0,1,3,4,6,7,8` = **9**; rota rica `0,2,3,5,6,7,8` = **11**; rotas mistas
= 10. Portas de Fragmentos somam no máximo `orcamento_portas_run` = 4.

| Perfil (vitória) | Portas de Fragmentos | Chefes | Vitória | Total |
|---|---|---|---|---|
| Mínimo: nunca escolhe Fragmentos, rota pobre, abate tudo | 0 | 9 | 15 | **24** |
| Típico: pega Fragmentos quando aparece (P ≈ 0,81, Economia F3-A), rota mista | 3 | 10 | 15 | **28** |
| Teto: orçamento de portas cheio, rota rica | 4 | 11 | 15 | **30** |
| Pactos pactua os 3 pactuáveis (reinos 0, 2, 5), rota rica, típico | 3 | 11 − 6 = 5 | 15 | **23** |

Morte no chefe do reino_3, rota pobre: chefes 2 + 1 + portas 0–4 = **3–7**.
**Example:** caminho 0→2→3→4→6→7→8, 3 Fragmentos de porta: chefes 2 + 2 + 1 + 1 + 1 +
1 + 2 = 10; portas 3; vitória 15 → **28**.

**Divergências declaradas:** o código paga 24 a 75 por chefe (`arvore_dos_reinos.gd`,
`catalogo_campanha.gd`), ≈ 310 por run — incompatível com o alvo (história de código,
Economia "Contrato com a programação"). O perfil Pactos (23) fica 1 abaixo da faixa de
vitória: é o preço de Pactuar (P2), declarado na Economia F3-A.

**F4-A. Multiplicadores de Vida e dano por reino** (tarefa 22).

`hp_mult(r) = (1 + hp_lin × d + hp_quad × d²) × (1 + ramo_hp × a)`
`dmg_mult(r) = (1 + dmg_lin × d) × (1 + ramo_dmg × a)` ; ambos com `round` a 2 casas

| Variável | Tipo | Faixa segura | Inicial | O que muda |
|---|---|---|---|---|
| `hp_lin` | float | 0,30–0,55 | 0,43 | subida da Vida por reino |
| `hp_quad` | float | 0–0,06 | 0,035 | aceleração no fim da árvore |
| `ramo_hp` | float | 0–0,15 | 0,08 | diferença entre ramo seguro e arriscado |
| `dmg_lin` | float | 0,10–0,25 | 0,19 | subida do dano por reino |
| `ramo_dmg` | float | 0–0,10 | 0,04 | idem, no dano |

| Reino | d | a | `hp_mult` | código | `dmg_mult` | código |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1,00 | 1,00 | 1,00 | 1,00 |
| 1 | 1 | −1 | 1,35 | 1,35 | 1,14 | 1,15 |
| 2 | 1 | +1 | 1,58 | 1,65 | 1,24 | 1,25 |
| 3 | 2 | 0 | 2,00 | 2,00 | 1,38 | 1,35 |
| 4 | 3 | −1 | 2,40 | 2,40 | 1,51 | 1,48 |
| 5 | 3 | +1 | 2,81 | 2,80 | 1,63 | 1,60 |
| 6 | 4 | 0 | 3,28 | 3,30 | 1,76 | 1,75 |
| 7 | 5 | 0 | 4,03 | 3,90 | 1,95 | 1,92 |
| 8 | 6 | 0 | 4,84 | 4,80 | 2,14 | 2,15 |

A fórmula reproduz os valores do código com erro ≤ 4% (reino_2). **Aplicação:** Vida e
dano da fauna do reino (3 comuns e o guarda). ~~**Os chefes não multiplicam:** cada chefe
tem Vida e dano próprios nos dados (Chefes), para não contar o reino duas vezes.~~
**(emenda Alpha, 2026-11-24, decisão 1 do usuário) Os chefes multiplicam a Vida pela
`hp_mult` da F4-A:** `vida_chefe = vida_base × hp_mult(r)`, sem o termo de `p`. A F4-A é
a **única** fonte de `hp_mult` (não a tabela do código); Chefes F8-A, os ACs e os GDDs
de reino usam estes valores. O dano do chefe segue próprio (Chefes). Ex.: chefe com
`vida_base` 1000 no reino_5 → 2810; no reino_8 → 4840.
Pilar(es): Profundidade, Rejogabilidade — Evidência de conclusão: AC-RN-52 verde. A
Vida +5% por `p` da IA continua e se soma: `vida = vida_base × hp_mult(r) × (1 + 0,05 ×
p)`; no reino_8, sala de elite (`p` 9): 4,84 × 1,45 = **7,02×**. **Risco declarado:** a
curva do jogador (bênçãos, Oficina) não foi medida contra 7×; playtest decide
(`hp_lin` é o primeiro knob a mexer).

## Tuning Knobs

| Knob | Padrão | Faixa | Categoria | Efeito e racional |
|---|---|---|---|---|
| `camaras_jogaveis` (por região) | 6 | 1 – tamanho da região | gate | quantas câmaras o MVP joga; 6 tira o chefe (índice 6) |
| `fragmentos_vitoria` | 15 | 0–35 | curva | cânone `victoryFragments`; acima de 35 (10% da Oficina, 350 = 66 + 76 + 38 + 30 + 45 + 95 em `ARENA_UPGRADES`) a vitória sozinha vira inflação. **(emenda Alpha, 2026-11-24)** Conferido: 15 também na árvore (Economia F3-A) |
| `arma_padrao` | `lamina` | `lamina` ou `ressonancia` | gate | arma sugerida na primeira run; token inválido: erro RN1 |

**(emenda Pactos, 2026-11-15)**

| Knob | Padrão | Faixa | Categoria | Efeito e racional |
|---|---|---|---|---|
| `camaras_jogaveis` (Limiar) | **7** | 1–7 | gate | 7 inclui o chefe (índice 6); 6 volta ao MVP sem chefe (só para teste: a câmara 5 vira a última e as Portas voltam a `ultima`) |
| `arma_padrao` | `lamina` | `lamina`, `ressonancia` ou `pactos` | gate | `pactos` é o `WeaponDef` ~~da Besta~~ do **Laço dos Pactos** (emenda Alpha, 2026-11-24; Armas R2c); token inválido: RN1 |

`fragmentos_chefe` (6) **não** é knob daqui: fica na `RegionDef` (Economia R2).

**(emenda Alpha, 2026-11-22)** Knobs novos (faixas e efeito na F2-A e na F4-A):
`hp_lin`, `hp_quad`, `ramo_hp`, `dmg_lin`, `ramo_dmg` (dono: Run; tipo `RunTuning`) e
~~`chefe_base`, `chefe_passo`, `chefe_ramo`~~ (emenda Alpha, 2026-11-24: os knobs do
Fragmento de chefe são `base_chefe`, `bonus_pactuavel` e `bonus_final`, da Economia
F3-A; a Run só soma).
~~`fragmentos_vitoria` passa a ter proposta **6** e faixa **0–15** na árvore (o alvo de
22–30 por run não cabe com 15).~~ **(emenda Alpha, 2026-11-24)** `fragmentos_vitoria`
fica **15** (faixa 0–35); o alvo de 24–30 cabe com o teto de portas
(`orcamento_portas_run` 4). `camaras_jogaveis` vale só no modo linear de teste.
Os `hp_mult`/`dmg_mult` gravados na `RegionDef` são derivados da F4-A; o validador
avisa se um valor de dados se afasta mais de 5% da fórmula (RN5, Conteúdo).

## Edge Cases

**Início**
- **Escolha de arma fechada sem escolher:** vale a última escolhida, ou `arma_padrao`.
- **`--seed` inválida:** o RNG a recusa (RNG R8) e a run usa uma seed sorteada.
- **`nova_run` fora de Encerrada:** é ignorado.

**Meio e fim**
- **Santuário limpo (índice 3):** emite `camara_limpa`, mas não é a última câmara
  jogável: a run segue e as Portas abrem 2 ou 3 portas (R4).
- **Morte e limpar a câmara no mesmo passo:** vale a morte (R5); sem vitória, mesmo na
  última câmara. Qualquer fim recebido depois de Encerrada é ignorado.
- **Última câmara:** não dá recompensa (nem bênção, Fragmentos ou cura): limpar o
  índice 5 encerra com vitória e +15 na hora, sem Tela de bênção e sem portas (R4).
  Fechar o jogo no meio perde a run (sem save no MVP).
- **Abandono:** o menu de pausa não abre em Transição, Morte nem em Encerrada, nem durante o hitstop (o passo congelado não lê o Input; Input R1); **abre em Bênção, com "Abandonar run" desabilitado**; então só se abandona em Jogo. Com 0 Fragmentos o resumo sai com 0.
- **Recusa de morte gasta:** a run continua (Combate).
- **Economia indisponível:** quem monta a run sem Economia (dublê) usa o saldo
  injetado; sem dublê, o saldo é 0.

**Dados**
- **Última câmara jogável que não é de combate:** erro RN2 (o santuário nunca fecha
  a run).
- **`camaras_jogaveis` zero, maior que a região, ou região sem câmara de combate
  jogável; pedido de montar o índice 6:** erro RN3.
- **Arma padrão inválida:** erro RN1.
- **Nova run:** o resumo anterior fica guardado só até a nova run começar.

**(emenda Pactos, 2026-11-15)** Os casos "Última câmara" (índice 5) e "pedido de
montar o índice 6: RN3" acima valem só com `camaras_jogaveis = 6`. Com 7:

**Início com Pactos**
- ~~**0 espécies pactuadas:** sem tela de dupla; dupla vazia; a run começa só com a
  Besta (`maldicoes.md` R2). `dupla` no resumo fica vazia.~~ **0 espécies pactuadas
  (emenda Pactos, 2026-11-15):** o Vínculo V3 concede o Vulto Mudo; sem tela; a run
  segue como dupla de 1 (`dupla_confirmada(vulto_mudo, "")`). Dupla vazia só com dublê.
- **1 espécie pactuada:** sem tela; ela vai a campo, sem reserva.
- **Esc na tela da dupla:** volta à escolha de arma; nenhuma seed criada.
- **`dupla_confirmada` com espécie não pactuada ou repetida:** a Run recusa, fica em
  Escolha da dupla e registra o erro (a validação da dupla é de Vínculo e pactos;
  a Run só checa repetição e vazio-com-reserva).
- **Vínculo e pactos ausente (dublê ausente):** a Run trata como 0 pactuadas.

**Chefe e fim**
- **Índice 5 limpo:** não encerra; recompensa da porta e 1 porta forçada `chefe`
  (R3-P).
- **Morte no passo do abate do chefe:** vale a morte (R5-P); sem crédito do chefe.
- **Abandono em `Subjugado`:** desabilitado (R4-P passo 4). Abandono **antes** do
  chefe zerar a Vida, na câmara 6: permitido, como em qualquer câmara de combate.
- **Fechar o jogo em `Subjugado`:** a run se perde e o pacto do chefe **não** é
  registrado (só nasce na escolha). Pactos feitos antes nesta run seguem a regra de
  Vínculo e pactos (R8-P).
- **`chefe_escolhido` sem `chefe_subjugado` antes, ou com a run fora da câmara 6:**
  ignorado; `desfecho_chefe` não muda.
- **Lâmina/Ressonância e `chefe_subjugado` chega mesmo assim:** Chefes só o emite com
  `doutrina() == pactos`; se chegar, a Run ignora e registra o erro.
- **Já pactuado o Soberano e pactua de novo:** a vitória é igual; o vínculo avança em
  Vínculo e pactos (Chefes, Edge Cases); `desfecho_chefe = pactuado`.
- **Doutrina trocada no meio da run:** não existe; `doutrina()` é fixa de R2 até o fim.

**Dados**
- **RN2 (emenda):** a última câmara jogável deve ser `combate` ou `chefe`; santuário
  segue proibido. **RN3 (emenda):** `camaras_jogaveis` 0 ou > 7; montar índice
  `≥ camaras_jogaveis`. Contrato pedido a Conteúdo (RN1–RN3).

**(emenda Alpha, 2026-11-22) Árvore**
- **Chefe de reino intermediário abatido no mesmo passo da morte:** vale a morte; sem
  `frag_chefe`, sem portal, `reino_final` = esse reino com `desfecho_chefe = nenhum`.
- **Dois portais e uma só interação:** a interação escolhe um portal por passo
  (Câmaras R13); o outro fica `bloqueado` no mesmo passo.
- **Pausa na Transição de reino:** não abre (R6). Abandonar no Fim de reino (portais
  abertos): permitido; `reino_final` = o reino cujo chefe acabou de cair.
- **Fechar o jogo no meio:** perde a run inteira (até 35 salas); a descoberta de reino
  já gravada fica (Save R16-A). O peso disto cresce com a árvore (OQ 16).
- **Pactos pactua um chefe intermediário:** `frag_chefe(r)` = 0; a run segue; o pacto
  é de Vínculo e pactos. **(emenda Alpha, 2026-11-24)** Só nos reinos 0, 2 e 5; nos
  outros o chefe não entra em `Subjugado`.
- **Reino_8 sem filhos e chefe limpo:** vitória; nenhum portal; nenhum
  `ramo_escolhido`.
- **`RegionDef` de um reino ausente ou com `filhos` (`conexoes`) apontando para id inexistente:**
  erro RN4; a run não começa (sem árvore parcial).
- **Valor de `hp_mult` na `RegionDef` fora de 5% da F4-A:** aviso RN5; o jogo usa o
  valor dos dados.
- **Descoberta com Save em modo Sem gravação:** `reino_descoberto` sai, o Save não
  grava; a revelação vale só nesta sessão.

## Dependencies

| Sistema | Força | Interface | Se faltar |
|---|---|---|---|
| Câmaras e ondas | Forte | sequência e `p_max` daqui; `camara_limpa` de lá | sem câmaras |
| Portas e recompensas | Forte | caso `fim_da_run` em Portas R2/R6 (**edição pendente**) | sem recompensa nem portas |
| Conteúdo orientado a dados | Forte | `RegionDef`; `RunTuning` e RN1–RN3 (Conteúdo R1 e R9) | sem região |
| RNG com seed | Forte | criação e fim da seed; fluxos; `nova_run` descarta (o gatilho "voltar ao Campus" vale também para Nova run; aplicado no RNG, States and Transitions) | sem aleatoriedade |
| Combate núcleo | Suave | `jogador_morreu` | a run só acaba por vitória ou abandono |
| Armas das Doutrinas | Suave | `p_max` passa a vir da Run (**edição pendente**) | `p_max` do Armas |
| Pipeline visual | Suave | R3 deixa de dizer que a Run informa p (**edição pendente**) | — |
| Bênçãos, Economia de Fragmentos, HUD, Tela de bênção, Telemetria | por contrato | `bencao_escolhida`, saldo, resumo | dublês |

**(emenda Pactos, 2026-11-15)**

| Sistema | Força | Interface | Se faltar |
|---|---|---|---|
| Chefes | **Forte** (antes: reservado) | câmara 6; `doutrina()`; `chefe_subjugado`; `camara_limpa(4, chefe)` (Chefes R9) | sem vitória no MVP com 7 câmaras |
| Vínculo e pactos | Forte, **por contrato** ~~(GDD em escrita)~~ (`vinculo-e-pactos.md`) | `pedir_dupla`, `dupla_confirmada`, `chefe_escolhido` | dupla vazia; chefe de Pactos sem desfecho |
| Maldições | Suave | dupla no início; reset (`maldicoes.md` R2, R14) | Pactos só com ~~a Besta~~ o Laço dos Pactos (emenda Alpha, 2026-11-24) |
| Armas das Doutrinas | Forte | tela de escolha com 3 cartas (**contrato pedido**, R4) | só 2 Doutrinas |
| Portas e recompensas | Forte | índice 5 recompensado, porta livre depois do 4 e forçada `chefe` depois do 5 (**contrato pedido**) | índice 5 sem recompensa (Chefes F6) |
| Conteúdo orientado a dados | Forte | `camaras_jogaveis` 7, `arma_padrao` com `pactos`, RN2/RN3 (**contrato pedido**) | — |

Bidirecional: Chefes já lista Run como dependente (Chefes, Depended On By).

**(emenda Alpha, 2026-11-22)**

| Sistema | Força | Interface | Se faltar |
|---|---|---|---|
| Conteúdo orientado a dados | Forte | 9 `RegionDef` com `d`, `t`, `a`, `filhos`, multiplicadores, `frag_chefe`; 7 `RoomModelDef`; RN4/RN5 (**contrato pedido**, tarefa 37) | sem árvore |
| Câmaras e ondas | Forte | `p = camada × t` e `p_max` (Câmaras R3-A); salas do grafo (R3-A) | sem salas |
| Portas e recompensas | Forte | 1–2 portas pelo grafo, portais de reino, revelação do grafo (Portas R6-A, R13-A) | sem escolha de ramo |
| RNG com seed | Forte | chave região = ordem do reino; finalidade `sala` (RNG R3-A) | estrutura muda conforme o ramo |
| Chefes | Forte | um chefe por reino; desfecho R9; `frag_chefe` creditado pelos Chefes | reino sem fim |
| Economia de Fragmentos | Forte | calibra ~~`chefe_*` e `fragmentos_vitoria` para o alvo 22–30~~ o Fragmento de chefe (F3-A, dona da fórmula) para o alvo 24–30, com `fragmentos_vitoria` 15 (emenda Alpha, 2026-11-24) | renda fora do alvo |
| Save e perfil | Suave | `reino_descoberto` → seção `[arvore]` (Save R16-A) | descoberta só na sessão |
| Telemetria local | Suave | `reino_entrou`, `ramo_escolhido`, resumo de 15 campos (Telemetria R4-A) | sem dado de ramo |
| HUD | por contrato | lê `estado_grafo()` das Portas (Portas R13-A); regra do minimapa é do HUD (tarefa 38) | sem minimapa |

## Visual/Audio Requirements

A Run não desenha nada. Pede à apresentação: a Transição de entrada (wipe), a tela
de início (escolha de arma) e a tela final (resumo, "Nova run"). Vitória, morte e
abandono vão **direto** à tela final, sem Transição. Sons de início, vitória e
derrota: Áudio (fatia vertical).

## Game Feel

Começar uma run leva um clique e uma Transição; o fim mostra o resumo assim que o
estado Morte do Combate termina (ou na hora, na vitória e no abandono), sem carga nem
menu no meio. Alvo a medir em playtest: do clique em "Jogar" ou "Nova run" à 1ª
câmara jogável, **≤ 3 s**.

## UI Requirements

Tela de início (arma), confirmação de "Abandonar run" e tela final (resumo e "Nova
run"): a spec de UX ainda não existe (Open Question 4).

**(emenda Pactos, 2026-11-15)** A tela de escolha passa a 3 cartas (Armas R4). A tela da
dupla é de Vínculo e pactos. A escolha Pactuar/Exorcizar é de Vínculo e pactos (Chefes
OQ1). A tela final mostra `desfecho_chefe` (ex.: "Soberano do Limiar: pactuado") e, em
Pactos, a dupla. Vitória sobre o chefe vai direto à tela final, sem Transição.

## Cross-References

Seguem as dependências. Os valores de `RunTuning` entram no registro de entidades
quando o GDD for aprovado.

## Acceptance Criteria

> Fixture RN (provisório): `RegionDef limiar` de fábrica, `RunTuning` de fábrica
> (`camaras_jogaveis` 6, `fragmentos_vitoria` 15, `arma_padrao` Lâmina), RNG com
> seed fixa e provedor de entropia injetado, dublês de Câmaras, Portas, Combate,
> Bênçãos e Economia (saldo injetável), sem SceneTree.

- **AC-RN-01 [L] R1 — estados.** Sem run → Escolha de arma → Ativa → Encerrada, na ordem; `nova_run` leva Encerrada a Escolha de arma e descarta a seed e os fluxos; qualquer outra transição é recusada.
- **AC-RN-02 [L] R2 — ordem.** A ordem registrada pelos dublês é: arma, seed, estado inicial, pedido da câmara 0 com `primeira_recompensa`, Transição.
- **AC-RN-03 [L] R2 — arma.** Sem escolha, vale a última; na primeira run, `arma_padrao`.
- **AC-RN-04 [L] R2 — seed.** Com um provedor de entropia que devolve 0x3F9A07C2, a seed da run é 0x3F9A07C2; com `--seed=1B2C3D4E` em debug, 0x1B2C3D4E; com `--seed=XYZ`, a do provedor.
- **AC-RN-05 [L] R2 — estado inicial.** A Vida começa igual à Vida máxima: 100 com a Lâmina e 80 com a Ressonância.
- **AC-RN-06 [L] R3 — próxima câmara.** No índice 2 a próxima é `santuario`; no índice 3, `combate`.
- **AC-RN-07 [L] R3 — fim e chefe.** No índice 5 a próxima é `fim_da_run`; pedir para montar o índice 6 devolve o erro RN3.
- **AC-RN-08 [I] R4 — santuário.** `camara_limpa(p, santuario)` no índice 3 não encerra a run (estado Ativa) e as Portas abrem 2 ou 3 portas. **(emenda Alpha, 2026-11-24)** Vale para a **fixture linear** do MVP (Limiar com 7 câmaras, R3-A); na árvore, o santuário é o índice 2 (AC-RN-39).
- **AC-RN-09 [I] R4 — vitória sem portas e sem recompensa.** Com saldo injetado 11, limpar o índice 5: 0 portas abertas, nenhum evento `recompensa`, `run_encerrada(vitória)` emitido exatamente 1 vez e saldo = 11 + 15 = 26.
- **AC-RN-10 [I] R4 — ordem dos eventos na última.** A ordem é `camara_limpa`, `fim_da_run`, crédito da vitória, `run_encerrada`; nenhum `pedir_oferta`, `recompensa` nem `bencao_escolhida`; o mundo não para.
- **AC-RN-11 [L] R4/R5/R6 — sem Transição no fim.** Após vitória, morte ou abandono, nenhuma Transição é pedida; a tela final é aberta 1 vez.
- **AC-RN-12 [L] R5 — morte.** `jogador_morreu` encerra com motivo `morte` e o saldo de Fragmentos coletados não muda.
- **AC-RN-13 [L] R5 — recusa.** Com `recusou_morte`, a run segue Ativa.
- **AC-RN-14 [L] R6 — abandono.** Confirmar encerra com `abandono` e mantém o saldo; cancelar não muda nada.
- **AC-RN-15 [L] R6 — pausa.** O pedido de pausa é recusado em Transição, Morte e Encerrada; abre em Jogo e em Bênção; em Bênção "Abandonar run" está desabilitado e confirmar abandono não encerra a run.
- **AC-RN-16 [L] R5 — prioridade.** Morte e `camara_limpa` no mesmo passo: a run encerra com `morte` e a `camara_limpa` é ignorada.
- **AC-RN-17 [L] R1 — fim repetido.** Um fim recebido com a run Encerrada é ignorado e o resumo não muda.
- **AC-RN-18 [L] R7 — resumo.** Tem os 10 campos; uma vitória dá câmaras limpas = 6; uma morte depois de limpar os índices 0 a 3 dá 4; o resumo não muda depois de montado.
- **AC-RN-19 [I] R8 — reset.** Com saldo 11 e Fluxo, bênçãos e abates diferentes de zero, após `nova_run`: saldo 11; 0 inimigos, 0 Selos, 0 status, 0 bênçãos, Fluxo = `fluxo_max` (100), abates 0, duração 0.
- **AC-RN-20 [L] R8 — seed nova.** A segunda run recebe outra seed do provedor e cada fluxo recomeça do estado derivado dela.
- **AC-RN-21 [L] F1/R9 — `p_max`.** O Limiar dá `p_max` 4; com uma `RegionDef` dublê de 3 câmaras de combate jogáveis, 2.
- **AC-RN-22 [L] R10 — regiões (reservado).** Com uma região, a próxima região é `fim_da_run`; com duas (dublê, `camaras_jogaveis` 2 e 3), a 2ª começa na câmara 0 e o índice da região entra no orçamento de onda.
- **AC-RN-23 [L] F2/F3 — exemplos.** Os três exemplos da F2 (22, 7, 4); 3 600 passos, contando os de hitstop, dão 60 s.
- **AC-RN-24 [L] Validação.** Arma inválida: RN1; última câmara jogável que não é de combate: RN2; `camaras_jogaveis` 0 ou 8, ou região sem combate jogável: RN3.
- **AC-RN-25 [I] R4 — última câmara sem recompensa.** Limpar o índice 5 com a Vida em 50/100: a Vida continua 50 (sem cura), o saldo só ganha os 15 da vitória, e a run encerra com vitória no mesmo passo.
- **AC-RN-26 [I] R11 — injeção.** O sistema roda com os dublês, sem SceneTree.

**(emenda Pactos, 2026-11-15)** Fixture RN-P: a fixture RN com `camaras_jogaveis` 7,
dublês de Chefes (emite `chefe_subjugado` e `camara_limpa(4, chefe)` sob comando) e de
Vínculo e pactos (lista de pactuadas injetável; responde `dupla_confirmada` e
`chefe_escolhido`). Com 7 câmaras, **AC-RN-07, 09, 10, 18, 24 e 25 são substituídos**
por AC-RN-29 a AC-RN-33; AC-RN-02 e AC-RN-05 ganham os casos de Pactos (AC-RN-27, 28).
Os antigos seguem válidos com `camaras_jogaveis = 6`.

- **AC-RN-27 [L] R2-P — ordem com Pactos.** GIVEN Doutrina `pactos` e 2 pactuadas,
  WHEN a run começa, THEN a ordem nos dublês é: arma, `pedir_dupla`,
  `dupla_confirmada`, seed, estado inicial (dupla entregue às Maldições), câmara 0 com
  `primeira_recompensa`, Transição. Com Lâmina, nenhum `pedir_dupla`.
- **AC-RN-28 [L] R2-P — 3 cartas e Vida.** A tela de escolha lógica tem 3 cartas
  (`lamina`, `ressonancia`, `pactos`); a Vida inicial é 100, 80 e 90
  (`maldicoes.md:462`); `doutrina()` devolve o token da carta.
- **AC-RN-29 [L] R2-P 1b — pulos da dupla.** ~~Com 0 pactuadas: sem tela, `dupla`
  vazia, estado Ativa.~~ (emenda Pactos, 2026-11-15) Com 0 pactuadas: o Vínculo V3
  concede o Vulto Mudo, sem tela, chega `dupla_confirmada(vulto_mudo, "")` e o estado
  vai a Ativa com campo = Vulto Mudo, reserva vazia. Com 1: sem tela, campo = a espécie, reserva vazia. Com 2: estado
  Escolha da dupla; Esc volta a Escolha de arma sem seed criada.
- **AC-RN-30 [L] R3-P — sequência com chefe.** Índice 4 → `combate`; índice 5 →
  `chefe`; índice 6 → `fim_da_run`; montar o índice 6 não dá erro; montar o 7 dá RN3.
- **AC-RN-31 [I] R3-P — índice 5 comum.** Limpar o índice 5: estado Ativa, a
  recompensa da porta escolhida depois do 4 é concedida (Fragmentos: 3) e abre 1 porta
  `chefe`, sem consumir o fluxo `portas`. **[a confirmar com Portas]**
- **AC-RN-32 [I] R4-P — vitória por abate.** GIVEN Lâmina, saldo 11 e coletados 5,
  WHEN o dublê de Chefes credita 6 e emite `camara_limpa(4, chefe)` no índice 6, THEN
  0 portas, 0 `recompensa`, a Run lê coletados 11, credita 15, `run_encerrada(vitória)`
  1 vez, saldo 32, resumo coletados 11, bônus 15, total 26, `desfecho_chefe = abatido`,
  câmaras limpas 7.
- **AC-RN-33 [I] R4-P — Pactos, escolha antes da vitória.** GIVEN Pactos, WHEN chega
  `chefe_subjugado`, THEN a run segue Ativa e nenhum `run_encerrada` sai; WHEN chega
  `chefe_escolhido(soberano_do_limiar, pactuar)` e depois `camara_limpa(4, chefe)` sem
  crédito do chefe, THEN vitória, bônus 15 e `desfecho_chefe = pactuado`. Com
  `exorcizar` e crédito 6: `desfecho_chefe = exorcizado` e coletados soma 6.
- **AC-RN-34 [L] R4-P passo 4 — sem abandono em `Subjugado`.** Depois de
  `chefe_subjugado`, a pausa abre e "Abandonar run" está desabilitado; confirmar não
  encerra.
- **AC-RN-35 [L] R5-P — morte no abate do chefe.** `jogador_morreu` no mesmo passo do
  abate: run encerra com `morte`, `desfecho_chefe = nenhum`, nenhuma vitória.
- **AC-RN-36 [I] R8-P — reset com Pactos.** GIVEN uma run de Pactos que pactuou o
  chefe, com saldo 30, WHEN `nova_run`, THEN saldo 30, dupla e estado das Maldições
  zerados, chefe ausente, e o dublê de Vínculo e pactos ainda lista
  `soberano_do_limiar` como pactuado (a Run não chamou nada que o apague).
- **AC-RN-37 [L] R7-P — resumo.** O resumo tem 12 campos; `chefe_escolhido` fora da
  câmara 6 é ignorado; o resumo não muda depois de montado.
- **AC-RN-38 [L] Validação (emenda).** `arma_padrao = pactos` é aceito;
  `camaras_jogaveis` 8: RN3; última jogável `santuario`: RN2; última `chefe`: válido.

**(emenda Alpha, 2026-11-22)** Fixture RN-A: 9 `RegionDef` de fábrica pela tabela
R10-A, 7 `RoomModelDef`, dublês de Câmaras, Portas, Chefes e Save, seed fixa.

- **AC-RN-39 [L] R3-A — salas do reino.** Do índice 0 as saídas são {1, 2}; de 1 e de
  2, {3, 4}; de 3 e de 4, {5}; de 5, {6}; de 6, os portais. Avançar para um índice que
  não é saída é recusado e `i` não muda.
- **AC-RN-40 [L] R3-A — 5 salas por reino.** Qualquer caminho da sala 0 ao chefe
  visita exatamente 5 salas, uma por camada.
- **AC-RN-41 [L] R10-A — árvore.** Do reino_0 os filhos são {1, 2}; do reino_3, {4, 5};
  do reino_8, nenhum. Os 4 caminhos raiz→folha têm 7 reinos.
- **AC-RN-42 [L] R10-A — validação.** Uma árvore dublê com ciclo, com 2 raízes ou com
  um filho inexistente dá RN4 e a run não começa.
- **AC-RN-43 [I] R10-A — ramo.** Limpar o chefe do reino_0 abre 2 portais; escolher o
  reino_2 emite `ramo_escolhido(0, 2, [1, 2])` e `reino_entrou(2, 1, 1, +1)`, e o reino_1
  fica `bloqueado`.
- **AC-RN-44 [I] R10-A — o que passa.** Com Vida 63/100, Fluxo 40 e 3 bênçãos no fim
  do reino_0, ao entrar no reino_1: Vida 63, Fluxo 40, 3 bênçãos; `i` = 0.
- **AC-RN-45 [I] R4-A — chefe intermediário.** `camara_limpa(chefe)` no reino_3: run
  `Ativa`, nenhum `fim_da_run`, nenhum `run_encerrada`, 0 eventos `recompensa`.
- **AC-RN-46 [I] R4-A — vitória.** `camara_limpa(12, chefe)` no reino_8: `run_encerrada
  (vitória)` 1 vez, `camaras_limpas` = 35, crédito de `fragmentos_vitoria`.
- **AC-RN-47 [L] R7-A — resumo.** Morte no reino_4, sala 3, depois de 0→1→3→4: resumo
  com 15 campos, `reinos` com 4 itens (ids 0, 1, 3, 4; `salas_limpas` 5, 5, 5, 2),
  `ramos` com 2 itens, `reino_final` = `reino_4`.
- ~~**AC-RN-48 [L] F2-A — renda.** Com os valores iniciais: `frag_chefe` = 1, 2, 1, 2, 3, 2,
  2, 3 para os reinos 0, 2, 3, 4, 5, 6, 7, 8 em ordem (`reino_1`: 1); o exemplo da F2-A
  dá 27.~~
- **AC-RN-48 [L] F2-A — renda (emenda Alpha, 2026-11-24).** A Run lê `frag_chefe` da
  `RegionDef.fragmentos_chefe` (Economia F3-A) e não calcula nada: com uma `RegionDef`
  dublê de `fragmentos_chefe` 7, o abate credita 7. Com os dados padrão (2/1/2/1/1/2/1/1/2)
  e 3 Fragmentos de porta, o caminho 0→2→3→4→6→7→8 vencido dá `renda_run` = 28.
- **AC-RN-49 [L] F4-A — multiplicadores.** A F4-A com os valores iniciais dá a tabela
  da F4-A (±0,005) para os 9 reinos.
- **AC-RN-50 [L] R12-A — chave do RNG.** Com a mesma seed, o reino_3 pedido depois do
  reino_1 e depois do reino_2 recebe a chave (região 3, ~~profundidade~~ índice da sala
  0–6) e as mesmas salas; a Run não pede nenhum fluxo para a árvore.
- **AC-RN-51 [Playtest] F2-A — alvo.** Em ≥ 5 runs vencedoras de playtest, a média de
  `renda_run` (telemetria, `fragmentos_por_origem`) fica entre ~~22 e 30~~ **24 e 30**
  (emenda Alpha, 2026-11-24; Economia F3-A).
- **AC-RN-52 [L] F4-A — Vida do chefe (emenda Alpha, 2026-11-24).** Um chefe dublê com
  `vida_base` 1000 nasce com 1000 no reino_0, 2810 no reino_5 e 4840 no reino_8 (±1),
  com qualquer `p`; o valor vem da F4-A, não de uma tabela própria.
- **AC-RN-53 [L] R4-A — pactuáveis (emenda Alpha, 2026-11-24).** Em Pactos, o chefe
  entra em `Subjugado` nos reinos 0, 2 e 5 e nunca nos outros 6.
- **AC-RN-54 [L] R10-A — ids e Profundidade (emenda Alpha, 2026-11-24).** As 9
  `RegionDef` carregadas têm os ids-slug da tabela da R10-A; a cartela do reino com `d`
  3 mostra "Profundidade 4".

## Open Questions

| # | Pergunta | Dono | Prazo |
|---|---|---|---|
| 1 | Edições pendentes: Portas R2/R6 (caso `fim_da_run`), Armas (`p_max` vem da Run) e Pipeline R3 | donos de cada GDD | próxima edição de cada um |
| 2 | Salvar a run no meio: sem save no MVP | Persistência / usuário | fatia vertical |
| 3 | Fragmentos do chefe (6) e a segunda região (Veio Instável) | Chefes / Run | fatia vertical e Alpha |
| 4 | Spec de UX da tela de início (arma), da confirmação de abandono e da tela final | ux-designer / HUD | GDD de HUD |
| 5 | Persistência do saldo de Fragmentos entre sessões | Economia de Fragmentos | GDD de Economia |
| 6 | Campus e Rito (escolha de arma pelo juramento) no lugar da tela de início | game-designer | fatia vertical |
| 7 | Campos de telemetria de início e de fim de run | Telemetria local | GDD de Telemetria |
| 8 | RNG: o gatilho Encerrada → Sem run ("voltar ao Campus") deve valer também para `nova_run`; Conteúdo: tipo `RunTuning` e os erros RN1–RN3 como códigos V* | donos do RNG e do Conteúdo | próxima edição de cada um |
| 9 | Tempo do clique em "Jogar" à 1ª câmara (≤ 3 s) só se verifica em jogo | Telemetria / playtest | primeiro playtest |

**(emenda Pactos, 2026-11-15)** OQ 3: os Fragmentos do chefe entram no MVP (R4-P);
fica aberta só a 2ª região. OQ 6: no MVP a carta da tela de escolha é o juramento;
Campus e Rito seguem para a fatia vertical.

| # | Pergunta | Dono | Prazo |
|---|---|---|---|
| 10 | Índice 5 recompensado (R3-P) vs. sem recompensa (Chefes F6): decidir e alinhar Portas R2/R6/F2 e Chefes F6 | usuário; Portas; Chefes | antes de aprovar esta emenda |
| 11 | Pulos da tela da dupla (0 e 1 pactuadas) e o evento `chefe_escolhido` | Vínculo e pactos | GDD de Vínculo e pactos |
| 12 | Pacto feito numa run que termina em morte ou abandono fica? (R8-P) | Vínculo e pactos / usuário | GDD de Vínculo e pactos |
| 13 | "Abandonar run" desabilitado em `Subjugado` (R4-P) | usuário / Input | revisão desta emenda |
| 14 | Edições pendentes: Armas R4 (3 cartas), Conteúdo (RN2/RN3, `camaras_jogaveis` 7, `arma_padrao` com `pactos`), Telemetria (2 campos novos no resumo) | donos de cada GDD | próxima edição de cada um |

**(emenda Alpha, 2026-11-22)**

| # | Pergunta | Dono | Prazo |
|---|---|---|---|
| 15 | Variar os modelos de sala por reino (ex.: um reino troca o altar por outra pacífica) ou manter o grafo fixo depois do Alpha | level-designer / usuário | GDDs de reino (A2) |
| 16 | Save de run (`[run]`): com 35 salas, fechar o jogo perde até ~40 min; entra no Alpha? | usuário / Save | antes do A3 |
| 17 | ~~Calibração final de `chefe_*` e `fragmentos_vitoria` para o alvo 22–30; a bênção convertida em Fragmentos (Portas R3) entra na renda~~ **Fechada (emenda Alpha, 2026-11-24):** Economia F3-A, `fragmentos_vitoria` 15, alvo 24–30, portas com teto `orcamento_portas_run` 4 (a bênção convertida conta no teto) | Economia (tarefa 39) | resolvida |
| 18 | ~~Chefes com Vida própria (não multiplicam) × código que hoje aplica `hp_mult` do reino~~ **Fechada (emenda Alpha, 2026-11-24, decisão 1 do usuário):** chefes multiplicam a Vida pela `hp_mult` da F4-A (única fonte) | Chefes (tarefa 34–36) | resolvida |
| 19 | ~~Nomes finais dos reinos 1, 3–8~~ **Resolvida (2026-11-22):** nomes aprovados (R10-A). Fica: o código usa ids com os nomes antigos (`arvore_dos_reinos.gd`); trocar para os ids ~~neutros~~ **slug** (emenda Alpha, 2026-11-24; story-015) **antes** do Save gravar descobertas | Conteúdo / história de código | antes do A1 |
