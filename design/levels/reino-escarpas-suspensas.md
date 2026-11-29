# Reino 5 — Escarpas Suspensas

> **Status**: Designed (marco A2)
> **Author**: level-designer (subagente), 2026-11-22, a pedido da aba de Produção (tarefas 48–49)
> **Last Updated**: 2026-11-22 (criação) · 2026-11-24 (emenda Alpha: id `escarpas_suspensas`; guarda `ibex_de_basalto` nos Dados; silhueta do Vigia sem arquétipo de sentinela humanoide; chefe pactuável (decisão 3); Vida fechada (decisão 1); §9.1 Fórmulas; playtest com número de jogadores)
> **Canon level**: Under Review — toda invenção deste documento é **[PROPOSTA]**; o nome do reino, do chefe e da fauna é o aprovado em `design/narrative/proposta-nomes-9-reinos.md` (§1–§3).
> **Ordem na árvore**: 5 · `d` 3 · `t` 2 · `a` +1 (ramo arriscado, irmão do reino 4) · Profundidade 6 · filho: reino 6
> **Id no código**: ~~`escarpas_copa_quebrada` (mantido, Conteúdo R2-A; o nome vem da chave de tradução)~~ **Id de dado**: `escarpas_suspensas` (emenda Alpha, 2026-11-24, decisão 6; `escarpas_copa_quebrada` vira migração na story-015)
> **Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada (salas 0–6 e arena) + playtest com veredito (~~"o jogador diz a regra do reino só pelo nome" em ≥ 2 de 3~~ ≥ 3 jogadores sem tutorial; ≥ 2 de 3 dizem a regra do reino só pelo nome e ≥ 2 de 3 derrubam um inimigo na beirada de propósito, AC-R5-10 — emenda Alpha, 2026-11-24) + revisão do CD + Lore Freeze OK (grep dos termos retirados sem ocorrência neste arquivo fora dos ids de código).

---

## Summary

As Escarpas Suspensas são uma Zona de Beira de penhascos onde **a gravidade hesita**.
Rochas e árvores petrificadas pairam no ar. A regra do reino é a **Hesitação**: a cada
poucos segundos a gravidade falha por um instante, e todo empurrão fica mais forte. Quem
estiver perto da beirada — jogador ou inimigo — pode cair. O chefe é o **Vigia das
Escarpas**, ~~sentinela de pedra de seis olhos que salta dos platôs~~ um bloco de penhasco arrancado que paira, com seis olhos de cristal e quatro braços de basalto pendentes, e despenca sobre os platôs (emenda Alpha, 2026-11-24).

## Overview

O reino 5 é o ramo arriscado do meio da árvore (`a = +1`): bate mais forte que a Margem
Alagada e paga 2 Fragmentos no chefe, contra 1 da Margem (Economia F3-A) (corrigido em 2026-11-29). A identidade vem de uma ideia canônica:
"gravidade que hesita por um segundo" (Zonas de Beira, Nº 017 §2.3). A proposta antiga
de uma "Cidade-Bastião caída" está **rejeitada** (proposta de nomes §4.1): aqui não há
cidade, só penhasco, pedra e árvores calcificadas.

O reino ensina **posição**. Até aqui o jogador aprendeu a ler telégrafos e a escolher
alvos. Nas Escarpas ele aprende que o espaço também mata, e que pode usar isso: um inimigo
leve empurrado na Hesitação cai da beirada. O reino reaproveita as mecânicas do código
(`ondas_sismicas_periodicas`, `knockback_letal_beirada`, `catalogo_mapas_bosses.gd`) e
as amarra numa regra única que vale em todas as salas, não só na arena.

---

## 1. Identidade e regra mecânica própria

**Frase do reino (dica de entrada, chave `REGION_ESCARPAS_COPA_QUEBRADA_HINT`)
[PROPOSTA]:** "Aqui a gravidade hesita. Quando as pedras subirem, segure o chão."

**Regra: Hesitação [PROPOSTA].** Mecânica do reino em todas as salas de combate e na arena.

1. **Beirada (contínua).** Toda sala de combate tem uma **faixa de beirada** de
   `beirada_largura_px` (160) ao longo de **uma** parede lateral. O lado (esquerda ou
   direita) sai do fluxo `sala` (RNG R3-A), uma vez por sala. Os props desse lado viram
   **rochas suspensas**: pairam, não bloqueiam corpos nem projéteis. As salas pacíficas não
   têm beirada.
2. **Hesitação (evento periódico).** A cada `hesitacao_intervalo_s` (9,0 s) de combate,
   a gravidade hesita:
   - **Telégrafo:** `hesitacao_preparo_s` (0,80 s): pedregulhos sobem do chão em toda a
     sala e o som cai para um grave abafado. Canal ambiental (osso tracejado, L* ≤ 45),
     nunca o magenta do telégrafo de ataque (Art Bible 4.5).
   - **Efeito:** dura `hesitacao_duracao_s` (1,2 s). Todo empurrão aplicado nesse tempo,
     do jogador ou de inimigo, é multiplicado por `hesitacao_mult_empurrao` (1,6). O dash do
     jogador cobre `hesitacao_mult_dash` (1,3) da distância normal.
   - **Voadores aterram:** Rapina de Escarpa e Abutre Basáltico perdem altura e ficam
     **aterrados** por `aterrado_s` (1,0 s): sem preparo novo, dano recebido normal. O
     preparo em curso não é cortado (P3).
3. **Queda.** Um corpo que termina um passo com o centro dentro da faixa de beirada cai.
   - **Inimigo comum:** sai da luta como abatido (conta para a onda, credita como abate,
     dispara o feedback de abate). **Elite, guarda e chefe nunca caem:** a armadura os
     segura na borda da faixa (posição corrigida para fora dela).
   - **Jogador:** perde `dano_queda_frac_sala` (0,15) da Vida máxima, volta ao último chão
     seguro e fica `invuln_queda_s` (1,0 s) invulnerável. Nunca morre por queda se tinha
     mais Vida que o dano (a queda deixa no mínimo 1 de Vida). Na arena vale o
     `dano_queda_frac` dos Chefes (0,25, R13-A) **[a confirmar]**.
4. **Relógio.** A Hesitação conta só com a sala em combate. Para em hitstop, pausa,
   Transição e sala limpa. Na arena segue Chefes R13-A.1 e R13-A.2 (espera o chefe sair
   de `Preparo`/`Execucao`).

Por que esta regra: uma escolha clara de risco e recompensa (ficar perto da beirada
deixa o jogador derrubar inimigos, mas o expõe à mesma queda). Nasce do cânone (Zonas de
Beira) e conversa com o kit do chefe (empurrão para a beirada).

**Pilar(es): Profundidade, Identidade — Evidência de conclusão:** teste gdUnit da
Hesitação (intervalo, multiplicadores, queda de comum, armadura do elite) verde; captura
de uma Hesitação com telégrafo; playtest em que ≥ 2 de 3 jogadores derrubam um inimigo de
propósito sem tutorial.

---

## 2. Fauna e encontros

Ids do código, nomes aprovados. Padrão 1 = código (`bioma_fauna.gd`); padrões 2 e 3 =
**[PROPOSTA]** que refinam a tabela da IA R23-A (o refinamento vai à IA como pedido).

| Espécie (id) | Papel | Custo de onda | Padrão 1 | Padrão 2 [PROPOSTA] | Padrão 3 (guarda) [PROPOSTA] | Liga com a regra |
|---|---|---|---|---|---|---|
| **Rapina de Escarpa** (`gargula_de_escarpa`) | comum, voador | enxame 1,0 | Mergulho em linha (lunge → retangulo, P 0,48 s) | **Garra que Empurra**: setor curto, `perto` 140 px, P 0,55 s, empurra 80 px na direção da beirada | — | aterra na Hesitação; empurrão ×1,6 |
| **Atirador de Lasca** (`atirador_de_lasca`) | comum | atirador 1,5 | Leque de lascas (leque → setor, P 0,66 s) | **Lasca Perfurante**: retangulo 76 × 620 px, `longe` 300 px, P 0,80 s, atravessa rochas suspensas | — | fica longe da beirada (IA: evita a faixa) |
| **Abutre Basáltico** (`abutre_basaltico`) | comum, voador | enxame 1,0 | Rasante (lunge → retangulo, P 0,48 s) | **Mergulho de Basalto**: circulo r 120 px, `longe` 260 px, P 0,70 s, pousa no ponto | — | aterra na Hesitação |
| ~~**Sentinela de Basalto** ★ (`sentinela_hexagonal`)~~ | ~~guarda~~ | — | — | — | — | sai: repetia a Sentinela do Pórtico do Limiar (emenda fauna exclusiva, 2026-11-24) |
| **Íbex de Basalto** ★ (`ibex_de_basalto` · hoje `sentinela_hexagonal`) [PROPOSTA] (emenda fauna exclusiva, 2026-11-24) | guarda | fora do orçamento | **Sacudida de Lascas** (leque → setor, P 0,82 s): balança os chifres e solta lascas | **Patada Suspensa** (anel de 6, P 0,85 s): pisa; 6 pedras flutuam 0,5 s e partem em anel | **Varredura de Beirada**: chifrada lateral, setor 110°, r 300 px, P 1,00 s, empurrão 140 px para a beirada mais próxima; telégrafo: abaixa a cabeça e raspa o casco | a Patada é a Hesitação em forma de golpe; a Varredura é a beirada letal |

- **Padrões 2 e 3 do Íbex:** Patada Suspensa e Varredura de Beirada valem como na tabela — decidido por recomendação (2026-11-24).
- **Classes:** enxame + atirador (WV12 OK). Dois comuns voadores tornam a Hesitação uma
  janela ofensiva frequente.
- **IA10:** os comuns têm formas distintas (retangulo/setor, setor/retangulo,
  retangulo/circulo). A Sentinela tem dois setores; com a Varredura de Beirada em
  **P 1,00 s** (não 0,90), `|ΔP|` = 0,18 ≥ 0,15 e a IA10 passa. Valor da tabela acima
  já usa 1,00.
- **Ondas por orçamento (Câmaras F1-A, `d` 3, `t` 2):**

| Sala | `p` | Orçamento por onda | Ondas | Inimigos típicos por onda (custo médio 1,17) |
|---|---|---|---|---|
| `atrio` | 0 | (3 + 0 + 1,5) × 1,00 = **4,5** | 1 | 3–4 |
| `emboscada` | 2 | (3 + 1,8 + 1,5) × 0,75 = **4,73** | 3 | 4 |
| `combate_denso` | 4 | (3 + 3,6 + 1,5) × 1,30 = **10,53** | 2 | 9 (teto) |
| `elite_guarda` | 6 | 9,9 × 0,80 = **7,92** (2 ondas) + guarda + 9,9 × 0,50 = **4,95** | 3 | 6–7, depois guarda + 4 |

- **Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** O guarda deixa de ser uma
  "sentinela" de pedra, arquétipo e nome do guarda do Limiar, e vira o **Íbex de Basalto**:
  quadrúpede alto de montanha, chifres de cristal facetado em espiral, cascos que ficam um
  instante no ar quando a gravidade hesita. Os números, as formas e o IA10 não mudam (a
  troca é de identidade e arte). Lê-se "Íbex" onde §2 (IA10), §7 ("posto da Sentinela") e
  Dependencies dizem "Sentinela". Com a Rapina e o Abutre, fecha uma fauna de montanha.
  Pilar(es): Identidade — Evidência de conclusão: nenhum guarda de pedra humanoide fora do
  Limiar; revisão de silhueta pelo art-director.

  O `combate_denso` bate o teto de 9 porque o trio é barato: o WV5 avisa. **Proposta:**
  aceitar (pico de fauna do reino, voadores frágeis) e medir em playtest. Se a sala passar
  de 60 s, não há knob por reino (`k_modelo` e `orcamento_por_reino` são globais): OQ 2.

---

## 3. Chefe — Vigia das Escarpas

- **Id:** `vigia_coroa_partida` (código). Nome na tela: **Vigia das Escarpas**. Patamar 4
  — Chefe de Zona. ~~Sentinela de pedra de seis olhos imóveis, ~20 m, quatro braços.~~
  **Silhueta (emenda Alpha, 2026-11-24) [PROPOSTA]:** não é estátua nem guardião de pé. É
  um **pedaço de escarpa arrancado** (~20 m) que **paira** a um corpo do chão: mais largo
  no topo que na base, como um dente de penhasco virado; estratos de rocha inclinados e
  raízes petrificadas soltas por baixo. Na face plana, **seis olhos de cristal** imóveis
  em duas fileiras irregulares (a "máscara"). De baixo pendem **quatro braços de basalto**
  articulados como raízes: dois primários grossos e curtos, dois secundários longos e finos
  que raspam o chão. Sem pernas, sem cabeça, sem torso: a leitura é a **sombra** no chão,
  que cresce quando ele sobe. Contraste com o Limiar: a Sentinela do Pórtico é vertical,
  humanoide e de pé; o Vigia é horizontal, suspenso e assimétrico. Pilar(es): Identidade —
  Evidência de conclusão: revisão de silhueta pelo art-director (contorno preto reconhecível
  ao lado da Sentinela do Pórtico e do Íbex).
- **Pactuável:** ~~**sim, se a opção B da R9-A dos Chefes for aprovada** (recomendada; o
  Vigia é o pactuável do par 4|5).~~ **sim** (decisão 3, emenda Alpha, 2026-11-24:
  pactuáveis são os chefes dos reinos 0, 2 e 5). Exige uma `CurseDef` Primordial com
  `chefe_origem_id = vigia_coroa_partida` (CH12), no formato do catálogo de Maldições,
  paridade ±5%. ~~Nas opções A e C: não pactuável.~~
- **Vida e dano:** Chefes F7-A e F8-A (com `vida_rel` 1,00 e `hp_mult` 2,81: 1 967;
  divergência com o código, 4 200, fica no `/balance-check`). Fechado pela decisão 1
  (emenda Alpha, 2026-11-24): o chefe multiplica pela `hp_mult` da Run F4-A; **1 967**.
- **Limiares de fase:** `[0,50]`.

**4 padrões próprios (Chefes R5-A; nomes de tela [PROPOSTA], ids do código):**

| # | Nome na tela | Id | Forma | `exec` | Preparo | Recarga | `dano_mult` | Proj F1→F2 | Leitura |
|---|---|---|---|---|---|---|---|---|---|
| 0 | **Varredura dos Braços** | `varredura_bracos_primarios` | setor 310 px / 110° | pulso_sismico | 0,70 | 1,20 | 1,10 | 4→6 | os dois braços primários recuam juntos; **padrão de arena**: o empurrão aponta para a beirada mais próxima |
| 1 | **Agarrão** | `sobrecarga_agarrao` | retangulo 180 × 560 | investida_linha | 0,65 | 1,25 | 1,20 | 3→5 | os braços secundários se abrem rente ao chão |
| 2 | **Descida Titânica** | `descida_titanica` | circulo 280 | salto_area | 0,92 | 1,55 | 1,30 | 8→10 | o Vigia se agacha no ponto mais alto; sombra cresce no pouso |
| 3 | **Máscara Estilhaçada** | `renascimento_coroa` | anel 410 | anel_proj | 0,98 | 1,75 | 1,25 | 12→16 | os seis olhos se apagam um a um, depois a máscara racha |

- Todos com preparo ≥ 0,65 s (telégrafo ≥ 0,4 s; CH4 OK). Ciclo fixo `0→1→2→3`
  (Chefes R4-A).
- **Fase 2 (≤ 50%):** `TransicaoFase` de 30 passos: a máscara de seis olhos cai e mostra a
  pedra viva por baixo (o "crânio mais jovem" do código vira **pedra sem marca**). Recargas
  × 0,60, andar × 1,15, `variante_f2` = coluna de projéteis + telégrafo até +20%. Preparo
  nunca encurta.
- **Mecânica de arena (Chefes R13-A, código):** `ondas_sismicas_periodicas` (8,0 s) e
  `knockback_letal_beirada` (contínua). **Proposta:** a onda sísmica da arena **é** a
  Hesitação do reino com intervalo 8,0 s: um só evento, uma só leitura.
- **Ponto fraco:** pouso da Descida Titânica sobre **plataforma rachada** → `exposto`
  1,5 s, dano × 1,25, recarga 12 s (Chefes R13-A.6). As 2 pontes estreitas rachadas são as
  plataformas válidas.
- **Visão dos Seis Olhos (passiva do código "Visão Hexagonal", renomeada):** o Vigia não
  tem costas (bônus de costas × 1,0). "Hexagonal" sai: o hexagrama é a assinatura do
  Guardião do Rito.
- **Arena (`ArenaDef`, forma `verticalizada`):** 3200 × 1880 px, zoom 0,94, platô sul
  (jogador), vale central, platôs oeste e leste (+1), escarpa norte (+2, chefe), 2 pontes
  estreitas, 2 passarelas, 4 coberturas destrutíveis (troncos petrificados e pilares de
  escarpa), beiradas nas bordas leste e oeste e sob as pontes (dados em
  `novos-bosses-e-mapas.md` Bloco 3.1, coordenadas mantidas). Tamanho acima do limite da
  Cena R6 / Câmaras R2-A (2880 × 1620): ver OQ 1.

---

## 4. Atmosfera e camadas

Matiz [PROPOSTA] (Art Bible 4.4, sem linha para este reino ainda): ar **cinza-ardósia
frio** `#5E6878`, luz-chave **lateral alta e dura** `#D9D2C3` (sol baixo entre penhascos),
sombra `#141821`, contraste **alto**, acento: âmbar seco `#D4A373` só nas pedras
suspensas (o `accent` do código). Magenta ambiente raro (fendas finas na rocha, L* ≤ 45).

| # | Camada (Art Bible 6.3) | Conteúdo nas Escarpas |
|---|---|---|
| 1 | Fundo / teto de névoa | 3 faixas chapadas de céu cinza-claro; silhuetas de penhascos distantes **com pedras paradas no ar** entre eles — a regra visível antes da primeira Hesitação |
| 2 | Névoa distante | árvores petrificadas suspensas, de cabeça para baixo, sem folhas |
| 3 | Parede e borda traseira | paredão de basalto em colunas, degraus naturais, raízes calcificadas |
| 4 | Chão de combate | rocha plana `L*` 22–38, rachaduras escuras ramificadas só nas bordas; a faixa de beirada tem hachura vertical abrupta e borda clara `L*` 36 |
| 5 | Objetos | rochas suspensas (traço 1,5 px, não bloqueiam), troncos petrificados (3 px, bloqueiam) |
| 6 | Personagens | — |
| 7 | Telégrafo | padrão; a Hesitação usa canal próprio (osso tracejado) |
| 8 | Primeiro plano | pontas de rocha suspensa desfocadas em tinta chapada nos cantos superiores (≤ 15% da tela) |

**Partículas:** pedregulhos caindo sem parar na faixa de beirada (`z` −7); poeira que sobe
na Hesitação e **fica parada no ar** por 1,2 s antes de cair (é o telégrafo dela).
**Profundidade dentro do reino:** cada sala escurece um passo (Art Bible 4.4.5).

---

## 5. Música e ambiência

- **Ambiente:** vento constante entre abismos (band-pass ~320 Hz); estalos de pedra que
  pairam (rangido seco, aleatório pelo fluxo `cosmetico`).
- **Combate:** tambores graves espaçados, 92 BPM, cordas graves em quintas abertas.
- **Hesitação:** 0,8 s antes, o vento **corta** e entra um grave abafado (o som "chega
  antes da imagem", eco do cânone); no efeito, um tom suspenso sem ataque. Volta ao vento
  no fim. O corte do vento é o aviso para quem não olha a tela (acessibilidade).
- **Queda:** assobio descendente curto; inimigo que cai não emite som de abate pesado
  (evita confundir com abate de elite).
- **Chefe:** passos de pedra de 120 t sincronizados com a percussão; Fase 2 sobe para
  118 BPM com coro grave metálico, sem texto cantado.
- **Pós-chefe:** o vento volta sem os estalos: as pedras param de ranger.

---

## 6. Eventos e segredos

| # | Nome [PROPOSTA] | Tipo | Onde | Regra | Recompensa |
|---|---|---|---|---|---|
| 1 | **Rocha Solta** | evento de sala | `combate_denso` | uma rocha suspensa maior (r 90 px) cai se receber golpe pesado **durante** a Hesitação; telégrafo de circulo 0,6 s; dano a inimigos `round(16 × 1,2 × dmg_mult)`, nunca ao jogador | ferramenta de controle; ensina a combinar Hesitação e golpe pesado |
| 2 | **Ninho da Rapina** | segredo | `santuario_cura` | uma plataforma suspensa fora da faixa jogável, alcançável só pelo dash × 1,3 da Hesitação (a Hesitação ocorre no santuário 1 vez, 4 s depois de entrar, só para isso) | registro de Bestiário "Ninho da Rapina" + 1 Fragmento (Economia: fonte nova, a confirmar) |
| 3 | **Eco do Penhasco** | monólito de eco | `atrio`, `santuario_cura`, `altar_preco` | os 3 ecos do reino (Codex R5b-A) | registro de Codex |
| 4 | **Ponte que Range** | evento de sala | `emboscada` | uma ponte estreita (largura 170 px) cruza a sala; a 2ª onda nasce do outro lado; empurrar inimigos da ponte na Hesitação derruba a onda inteira | atalho de habilidade |

- **Pilar(es): Rejogabilidade, Profundidade — Evidência de conclusão:** os 4 aparecem em
  10 runs de teste com a mesma distribuição da seed (RNG R3-A); playtest em que ≥ 1 de 3
  jogadores acha o Ninho sem dica.

---

## 7. Layout e pacing

**Grafo fixo (Run R3-A):** `atrio → (emboscada | santuario) → (combate_denso | altar) →
elite_guarda → camara_chefe`.

| Sala | Vestimenta do reino [PROPOSTA] | Beirada | Intensidade (F5-A) | Tempo-alvo |
|---|---|---|---|---|
| 0 `atrio` | platô largo, primeira Hesitação aos 4 s (ensina sem inimigos perto da borda) | sim | 2 | 10–25 s |
| 1 `emboscada` | ponte que range (evento 4) | sim | 3 | 15–35 s |
| 1 `santuario_cura` | ninho de pedras suspensas; Ninho da Rapina (segredo 2) | não | 0–1 | 5–20 s |
| 2 `combate_denso` | platô com rochas grandes (evento 1) | sim | 4 | 25–60 s |
| 2 `altar_preco` | laje de pedra suspensa sobre o vazio, firme | não | 0–1 | 5–20 s |
| 3 `elite_guarda` | posto da Sentinela numa ponta de penhasco | sim (dos dois lados) | 4 | 30–60 s |
| 4 `camara_chefe` | arena verticalizada | arena | 5 | 240–300 s (código); alvo Chefes 60–150 s |

**Linha de leitura:** entrada embaixo, portas no alto (Câmaras R13-A). A faixa de beirada
nunca cruza a linha entrada → portas. Luz lateral sempre do lado oposto à beirada: a
borda fica na sombra e a hachura vertical lê "queda" sem texto.

```
Intensidade
5 |                                   ######
4 |                 ####   #####      ######
3 |        ####     ####   #####      ######
2 | ####   ####     ####   #####      ######
1 | ####   ####     ####   #####      ######
  +--------------------------------------------
    átrio  embosc.  denso  elite      chefe  -> portal (reino 6)
```

**Tempo estimado do reino:** 3–5 min sem a luta do chefe; 5–7 min com ela.

---

## 8. Narrativa ambiental (Lore Freeze)

**Mostra:** pedras e árvores calcificadas paradas no ar, em alturas diferentes; troncos
sem marcas de machado; degraus naturais gastos por vento, não por pés; a máscara de seis
olhos do Vigia sem pálpebras nem expressão.

**Proibido aqui (proposta de nomes §4; Art Bible 6.5):**
- nenhuma cidade, muralha, Bastião, coroa, trono ou heráldica — a "Cidade-Bastião caída"
  está rejeitada;
- nenhum texto legível, rosto em estátua ou forma de Doutrina em ruína;
- os seis olhos ficam **só no visual**: nenhuma ligação declarada com as Seis Vozes;
- nada de destruição radial nem "centro" no horizonte; o fundo mostra mais penhasco.

**Linha de cânone (para o usuário registrar):** *Escarpas Suspensas — Zona de Beira —
penhascos onde a gravidade hesita; rochas e árvores petrificadas pairam sobre o vazio de
ar.* `Canon level: Under Review`. **Mistério e resposta verdadeira (interna, nunca dita):**
as pedras pararam onde a gravidade hesitou pela primeira vez neste rasgo e nunca terminou
de voltar; o Vigia é uma Anomalia que se fixou no ponto mais alto, sem nada a guardar.

---

## 9. Dados (`RegionDef`)

| Campo | Valor | Fonte |
|---|---|---|
| `id` | ~~`escarpas_copa_quebrada`~~ `escarpas_suspensas` (emenda Alpha, 2026-11-24, decisão 6) | Conteúdo R2-A |
| `ordem` / `tier` | 5 / 2 | Run R10-A |
| `d` / `a` | 3 / +1 | Run R10-A |
| `conexoes` | [~~`santuario_partido`~~ `observatorio_despedacado`] (emenda Alpha, 2026-11-24) | Run R10-A |
| `hp_mult` / `dmg_mult` | 2,81 / 1,63 | Run F4-A (código 2,80 / 1,60) |
| `fragmentos_chefe` | ~~3~~ **2** | ~~Run F2-A~~ Economia F3-A (corrigido em 2026-11-29) |
| `comuns` | `gargula_de_escarpa`, `atirador_de_lasca`, `abutre_basaltico` | §2 |
| `guarda` | ~~`sentinela_hexagonal`~~ `ibex_de_basalto` (emenda Alpha, 2026-11-24) | §2 |
| `chefe` / `arena_chefe` | `vigia_coroa_partida` / `arena_escarpas_copa` | §3 |
| `mecanicas` | `hesitacao_gravidade` (evento), `beirada_queda` (contínua) [PROPOSTA; substituem `ondas_sismicas_periodicas` e `knockback_letal_beirada` com os mesmos números na arena] | §1 |
| `camera_zoom_sala` | 1,00 | Câmera R13-A |
| `arena_escala` | 1,00 | Câmaras F7-A |
| `paleta` | `paleta_escarpas` (fundo `#0D0F17`, chão `#242936`, acento `#D4A373`, borda `#41485C`, névoa `#5E6878`) | código + §4 |
| `props` | rocha suspensa, tronco petrificado, coluna de basalto | Câmaras R5b-A |
| `posicao_arvore` | (0,78; 0,42) | código |
| chaves | `REGION_ESCARPAS_COPA_QUEBRADA_NAME/SUBTITLE/HINT`; subtítulo [PROPOSTA] "Platôs dos Seis Olhos" | Conteúdo R7-A |

**Tuning knobs [PROPOSTA]:**

| Knob | Inicial | Faixa segura | O que muda / o que quebra fora |
|---|---|---|---|
| `hesitacao_intervalo_s` | 9,0 (arena 8,0) | 7–12 | < 7: o reino vira só a regra; > 12: some da memória |
| `hesitacao_preparo_s` | 0,80 | 0,60–1,00 | < 0,60: viola Chefes R13-A.3 |
| `hesitacao_duracao_s` | 1,2 | 0,8–1,6 | > 1,6: janela livre demais |
| `hesitacao_mult_empurrao` | 1,6 | 1,3–2,0 | > 2,0: empurrão de inimigo vira morte certa na borda |
| `hesitacao_mult_dash` | 1,3 | 1,1–1,5 | > 1,5: atravessa paredes de sala (colisão) |
| `aterrado_s` | 1,0 | 0,6–1,5 | — |
| `beirada_largura_px` | 160 | 120–220 | < 120: queda injusta por 1 passo |
| `dano_queda_frac_sala` | 0,15 | 0,10–0,25 | > 0,25: o ramo arriscado vira armadilha |
| `invuln_queda_s` | 1,0 | 0,6–1,5 | — |

### 9.1 Fórmulas (emenda Alpha, 2026-11-24)

Regras numéricas que este GDD já define, juntas num lugar. Passo = 1/60 s.

**F-R5-1. Relógio da Hesitação.** `passos_intervalo = hesitacao_intervalo_s × 60` = 540
(arena 480); `passos_preparo = hesitacao_preparo_s × 60` = 48; `passos_efeito =
hesitacao_duracao_s × 60` = 72. Conta só em combate (§1.4).

**F-R5-2. Empurrão na Hesitação.** `empurrao_final = round(empurrao_base ×
hesitacao_mult_empurrao)`, só para empurrões aplicados dentro dos 72 passos de efeito.
Exemplo: Garra que Empurra 80 → `round(80 × 1,6) = 128` (AC-R5-02); Varredura de Beirada
140 → 224.

**F-R5-3. Dash na Hesitação.** `dash_final = dash_base × hesitacao_mult_dash` (1,3), só
para dash iniciado na janela.

**F-R5-4. Queda do jogador.** `dano_queda = round(vida_max × f)`, com `f =
dano_queda_frac_sala` (0,15) nas salas e `dano_queda_frac` (0,25) na arena;
`vida_nova = max(1, vida_atual − dano_queda)`. Exemplos: 100 máx., 40 atuais → 25
(AC-R5-04); 10 atuais → 1 (AC-R5-05).

**F-R5-5. Orçamento de onda.** Câmaras F1-A com `d` 3, `t` 2 (tabela do §2):
`orcamento = (3 + 0,9 × p + 1,5) × k_modelo`. Exemplo: `combate_denso`, `p` 4 →
`(3 + 3,6 + 1,5) × 1,30 = 10,53`.

**F-R5-6. Vida do chefe.** `vida_chefe = round(700 × vida_rel × hp_mult(5))` =
`round(700 × 1,00 × 2,81)` = **1 967** (decisão 1; Chefes F8-A, Run F4-A).

**F-R5-7. Fragmento do chefe.** `frag_chefe = base_chefe + bonus_pactuavel` =
`1 + 1` = **2** (corrigido em 2026-11-29) (Economia F3-A, citada pela Run).

---

## Edge Cases

- **Hesitação durante o dash do jogador:** o multiplicador vale só para dash iniciado
  dentro da janela; um dash em curso termina com a distância original.
- **Jogador empurrado para a beirada durante a invulnerabilidade da esquiva:** a queda é
  avaliada no fim do passo; se o jogador está invulnerável, **não cai** e é corrigido para
  fora da faixa (a esquiva sempre salva, P3).
- **Último inimigo da onda cai:** conta como abate; a onda seguinte segue a regra normal.
- **Inimigo em preparo cai:** o telégrafo some no mesmo passo; nenhum golpe sai depois.
- **Voador aterrado em cima da beirada:** cai (é comum). O guarda nunca é voador.
- **Duas Hesitações seguidas por espera do chefe (R13-A.2):** a espera não acumula; a
  próxima conta do momento em que a adiada disparou.
- **Queda com Vida ≤ dano de queda:** fica com 1 de Vida; não há morte por queda.
- **Sala limpa durante o telégrafo da Hesitação:** o evento é cancelado.
- **Rocha Solta caindo no guarda:** dano normal; a rocha nunca empurra.

## Dependencies

| Sistema | Direção | O quê |
|---|---|---|
| `run-e-regioes.md` | depende | `d`, `t`, `a`, `hp_mult`, `dmg_mult`, grafo |
| `camaras-e-ondas.md` | depende / pede | ondas F1-A; **pede** faixa de beirada por sala no fluxo `sala` e props não bloqueantes (R5b-A) |
| `chefes.md` | depende / pede | R4-A, R5-A, R7-A, R9-A (~~pactuável na opção B~~ pactuável, decisão 3 — emenda Alpha, 2026-11-24), R13-A; **pede** a fusão da onda sísmica com a Hesitação |
| `ia-de-inimigos-e-elites.md` | pede | padrões 2 e 3 refinados (§2), estado `aterrado`, evitar faixa de beirada, IA10 da Sentinela |
| `conteudo-orientado-a-dados.md` | pede | ids de mecânica `hesitacao_gravidade`, `beirada_queda` |
| `combate`/`modificadores` | pede | multiplicador de empurrão por evento de arena |
| `maldicoes.md` | ~~condicional~~ pede | Primordial do Vigia ~~, se R9-A = B~~ (decisão 3, emenda Alpha, 2026-11-24) |
| `economia-de-fragmentos.md` | pede | Fragmento do segredo 2 (fonte nova) |
| Art Bible / áudio | pede | linha de matiz 4.4 e canal da Hesitação |

## Acceptance Criteria

- **AC-R5-01:** **GIVEN** uma sala de combate do reino 5, **WHEN** passam 540 passos de
  combate, **THEN** começa o telégrafo da Hesitação (48 passos) e depois 72 passos de
  efeito.
- **AC-R5-02:** **GIVEN** um comum a 100 px da beirada, **WHEN** o jogador o empurra com
  80 px durante a Hesitação, **THEN** o empurrão é 128 px, o comum cai e conta como abate.
- **AC-R5-03:** **GIVEN** o guarda empurrado para a faixa, **WHEN** termina o passo,
  **THEN** ele fica na borda, fora da faixa, e não cai.
- **AC-R5-04:** **GIVEN** o jogador com 100 de Vida máxima e 40 atuais, **WHEN** cai numa
  sala comum, **THEN** fica com 25, volta ao último chão seguro e fica 60 passos
  invulnerável.
- **AC-R5-05:** **GIVEN** o jogador com 10 de Vida, **WHEN** cai, **THEN** fica com 1.
- **AC-R5-06:** **GIVEN** a mesma seed, **WHEN** a sala 0 do reino 5 monta duas vezes,
  **THEN** a beirada está do mesmo lado.
- **AC-R5-07:** **GIVEN** a catalogação, **WHEN** a validação roda, **THEN** 4 padrões no
  Vigia (CH1), trio com 2 classes (WV12) e 0 erros IA10.
- **AC-R5-08 (visual):** captura de cada sala e da arena em `production/qa/evidence/`
  mostrando beirada, pedras suspensas e a Hesitação em curso.
- **AC-R5-09 (Lore):** grep de "Coroa", "Bastião", "Hexagonal" no texto exibido do reino 5
  dá 0.
- **AC-R5-10 (Playtest; emenda Alpha, 2026-11-24):** **GIVEN** 3 jogadores sem tutorial,
  **WHEN** terminam as Escarpas, **THEN** ≥ 2 de 3 dizem a regra do reino com as próprias
  palavras e ≥ 2 de 3 derrubam ≥ 1 inimigo na beirada de propósito; nenhum morre por queda.
- **AC-R5-11 (F-R5-6; emenda Alpha, 2026-11-24):** **GIVEN** os dados de fábrica, **WHEN**
  o catálogo imprime o Vigia, **THEN** Vida 1 967 e `pactuavel = true`.

## Open Questions

1. **Arena acima do limite da Cena** (3200 × 1880 contra 2880 × 1620 da Câmaras R2-A; o
   Conteúdo aceita até 3800 × 2100). Cortar para 2880 × 1620 em frações ou abrir o limite
   na Cena (tarefa 43)? Afeta também os reinos 7 e 8.
2. `combate_denso` bate o teto de 9: aceitar como pico ou criar um `k_modelo` por reino?
3. Queda na arena: 0,25 (Chefes) contra 0,15 das salas — manter dois valores?
4. O segredo 2 dá Fragmento: a Economia aceita uma fonte fora das portas?
5. Pactuável depende da R9-A (opção B recomendada, ainda **[a confirmar]**).
6. Duração da luta do código (4–5 min) contra o alvo de Chefes (60–150 s): decisão no
   `/balance-check`.
