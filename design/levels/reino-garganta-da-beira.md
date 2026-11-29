# Reino 8 — Garganta da Beira

> **Status**: Designed (marco A2)
> **Author**: level-designer (subagente), 2026-11-22, a pedido da aba de Produção (tarefas 48–49)
> **Last Updated**: 2026-11-22 (criação) · 2026-11-24 (emenda Alpha: Larva Pálida no texto e nos Dados; Sineiro Cego com 2 padrões novos; Tremor vira Tremor de Escuta (cadência por escavações); id `garganta_da_beira`; Vida fechada (decisão 1); §9.1 Fórmulas; playtest com número de jogadores)
> **Canon level**: Under Review — toda invenção deste documento é **[PROPOSTA]**; nomes aprovados em `design/narrative/proposta-nomes-9-reinos.md` (§1–§4).
> **Ordem na árvore**: 8 · `d` 6 · `t` 3 · `a` 0 · Profundidade 9 · **folha**: o chefe deste reino fecha a run (Run R4-A)
> **Id no código**: ~~`terras_baldias_subterraneas` (mantido; nome pela chave de tradução)~~ **Id de dado**: `garganta_da_beira` (emenda Alpha, 2026-11-24, decisão 6; `terras_baldias_subterraneas` vira migração na story-015)
> **Pilar(es): Identidade, Rejogabilidade, Sensação de jogo — Evidência de conclusão:** captura por camada (salas 0–6, arena e tela de vitória) + playtest com veredito (~~"o final parece final" em ≥ 2 de 3~~ ≥ 3 jogadores sem tutorial; ≥ 2 de 3 dizem que "o final parece final" e ≥ 2 de 3 ficam na luz contra enterrados, AC-R8-11 — emenda Alpha, 2026-11-24) + revisão do CD + Lore Freeze OK.

---

## Summary

A Garganta da Beira é o ponto onde um rasgo desceu terra adentro e **nunca
desacelerou**: a Zona de Beira mais funda do Alpha. O chão é areia fendida que se move,
e as criaturas escavam por baixo dela. A regra do reino é **Areia e Luz Estável**: o que
está enterrado não emerge dentro das frestas de Luz Estável, e um tremor ~~periódico~~ que
responde às escavações (emenda Alpha, 2026-11-24) expulsa tudo da areia. O chefe é o **Pesadelo da Garganta**, entidade escavadora de três fases.
Vencê-lo vence a run.

## Overview

O reino 8 é a última página. Tudo que a run ensinou aparece junto: telégrafo, posição
(Escarpas), risco com prazo (Observatório), uso do cenário (Fendas). A regra própria
acrescenta uma coisa nova: **o inimigo que não se vê**. Na areia, a ameaça é um rastro; na
luz, o jogador está a salvo de emboscadas. O tremor vira a janela de ataque.

Âncora canônica: Zonas de Beira (Nº 017 §2.3) e Nº 018 §5 (o rasgo que nunca
desacelerou). A Garganta **não é** nenhum outro lugar do cânone: não é enclave, não tem
lilás, cratera nem relação com qualquer maldição primordial (proposta de nomes §4.8).
"Abismo dos Selos", "Luz Sagrada", "Selos Antigos" e "Vazio" saem (§4.2, §4.3, §4.5).

---

## 1. Identidade e regra mecânica própria

**Dica de entrada [PROPOSTA]:** "Aqui a terra escuta. Fique na luz quando não puder ver."

**Regra: Areia e Luz Estável [PROPOSTA].**

1. **Areia fendida (contínua).** O chão das salas de combate é areia, exceto:
   - uma **laje de rocha** em volta da entrada (raio `rocha_entrada_px` 220): nada emerge nela;
   - `frestas_por_sala` (1 em `atrio`, 2 nas outras) **frestas de Luz Estável** (raio 130),
     pelas âncoras de pilar (fluxo `sala`), nunca na linha entrada → portas.
2. **Enterrar.** ~~O Eco do Veio~~ A Larva Pálida (emenda Alpha, 2026-11-24) e o Olho Escavador podem **escavar** entre padrões: somem
   por `enterrado_s` (1,5 s), andam sob a areia (só um rastro de grãos, L* ≤ 40, sem
   brilho), não recebem dano e não atacam. Emergem com um padrão telegrafado.
   - **Emersão nunca dentro de Luz Estável nem na rocha:** o ponto é empurrado para a
     borda mais próxima + `folga_emersao_px` (45), como a regra do chefe (Chefes R13-A).
   - **Enterrado que passa sob uma fresta** é expulso: emerge na borda, **exposto** por
     `exposto_areia_s` (1,0 s), dano × 1,25.
3. ~~**Tremor (evento).** A cada `tremor_intervalo_s` (9,0 s) de combate:~~
   ~~- **Telégrafo** `tremor_preparo_s` (0,80 s): a areia vibra e os grãos saltam em toda a
     sala (canal ambiental, nunca magenta) + grave sub (~42 Hz) que se sente antes de se ver.~~
   ~~- **Efeito:** todo enterrado emerge **exposto** 1,0 s. O jogador **na areia** (fora da
     rocha e da luz) anda × `tremor_mult_vel` (0,85) por 1,0 s.~~

   **Tremor de Escuta (evento; emenda Alpha, 2026-11-24) [PROPOSTA].** A terra **escuta**
   quem cava. Não há relógio fixo (isso era a Hesitação das Escarpas).
   - **Cadência:** cada escavação (um inimigo que se enterra) soma 1 à `escuta` da sala. Em
     `escuta ≥ tremor_escavacoes` (3), o tremor começa e a `escuta` zera. Se houver ≥ 1
     enterrado e passarem `tremor_teto_s` (12 s) sem tremor, ele começa também (a sala nunca
     prende). Entre dois tremores, no mínimo `tremor_minimo_s` (5 s).
   - **Telégrafo** `tremor_preparo_s` (0,80 s): uma **onda de grãos** nasce no ponto da
     última escavação e corre pela sala até as bordas (canal ambiental, nunca magenta) + grave
     sub (~42 Hz). A origem diz ao jogador de onde vem a ameaça.
   - **Efeito (verbo: revelar):** todo enterrado é **arrancado** da areia e fica **exposto**
     1,0 s. O jogador **na areia** (fora da rocha e da luz) anda × `tremor_mult_vel` (0,85)
     por 1,0 s. Nenhum empurrão muda.
   - **Diferença para a Hesitação:** a Hesitação é um relógio que **amplifica empurrões**
     (verbo: posicionar na beirada); o Tremor de Escuta é uma resposta às escavações que
     **revela** (verbo: contar quem cavou e punir na saída). O jogador controla o ritmo
     matando antes que cavem.
   - **Pilar(es): Identidade, Profundidade — Evidência de conclusão:** AC-R8-03 verde; no
     playtest (AC-R8-11), nenhum jogador descreve o tremor como "igual ao das Escarpas".
4. **Luz Estável** é uma fresta onde o Fluxo fica estável e protege (proposta de nomes
   §5). Não cura, não dá dano, não tem origem divina. Leitura: luz osso-quente vertical,
   chão claro sob ela, o único ponto claro do reino.
5. **Relógio:** como nos outros reinos (só em combate; arena por Chefes R13-A).

**Pilar(es): Profundidade, Identidade — Evidência de conclusão:** teste gdUnit (emersão
empurrada para a borda + 45 px, expulsão sob a luz, ~~tremor a cada 540 passos~~ tremor na 3ª escavação (emenda Alpha, 2026-11-24) com 48 de
preparo, exposto de 60 passos) verde; captura de rastro, fresta e tremor; playtest em que
≥ 2 de 3 jogadores ficam na luz contra enterrados sem tutorial.

---

## 2. Fauna e encontros

| Espécie (id) | Papel | Custo de onda | Padrão 1 (código) | Padrão 2 [PROPOSTA] | Padrão 3 (guarda) [PROPOSTA] | Liga com a regra |
|---|---|---|---|---|---|---|
| ~~**Eco do Veio** (`larva_do_vazio`)~~ | ~~comum, escava~~ | ~~enxame 1,0 (família dos Ecos)~~ | — | — | — | sai: variação do Eco Perdido do Limiar (Art Bible §3.2) e nome ligado ao Veio (emenda fauna exclusiva, 2026-11-24) |
| **Larva Pálida** (`larva_palida` · hoje `larva_do_vazio`) [PROPOSTA] (emenda fauna exclusiva, 2026-11-24) | comum, escava | enxame 1,0 | **Bote** (lunge → retangulo, P 0,48 s): recua o corpo em sanfona | **Emergir sob o Jogador**: circulo r 110 no ponto marcado ao enterrar, `longe` 260 px, P 0,70 s; a areia rodopia e sobe | — | escava; a luz o nega |
| **Olho Escavador** (`olho_escavador`) | comum, escava | atirador 1,5 | Disparo (acelerado → disparo, P 0,66 s) | **Raio**: retangulo 60 × 700 px, P 0,85 s, só emerso | — | emerge longe e atira |
| **Verme-Lanterna** (`verme_lanterna`) | comum | **pesado 2,0** [PROPOSTA: Vida base 51 → 70, velocidade 166 → 135] | Eco duplo: 2 disparos (P 0,66 s) | **Pulso de Luz**: anel r 180, `perto` 160 px, P 0,75 s | — | sua luz própria (r 220, cor osso-frio) **revela** a silhueta dos enterrados, mas **não protege** |
| **Sineiro Cego** ★ (`oraculo_do_abismo`) | guarda | fora do orçamento | ~~Anel de 6 (ring_6 → anel, P 0,82 s)~~ **Pancada do Badalo** (emenda Alpha, 2026-11-24): circulo r 160 px com centro 140 px à frente, P 0,85 s; telégrafo: o sino inclina para trás e o badalo para no alto | ~~Leque (setor, P 0,85 s)~~ **Zumbido na Areia** (emenda Alpha, 2026-11-24): anel no chão de 140 a 280 px em volta do guarda, P 0,90 s, só sobre areia: os trechos do anel na rocha ou na luz não ferem; telégrafo: os grãos do anel vibram e o sino zune baixo | **Badalada Cega**: retangulo 120 × 900 px, P 1,00 s; o retângulo **termina na borda** de uma fresta de Luz Estável (a luz corta o golpe) | ensina que a luz também protege de golpe em linha |

- **Classes:** enxame, atirador, pesado (WV12 OK). **IA10:** OK.
- **Sineiro Cego × Coro Fraturado (emenda Alpha, 2026-11-24).** O par "anel de 6 P 0,82 +
  leque P 0,85" era idêntico ao do Coro Fraturado (que também saiu do Observatório). O
  Sineiro fica com círculo, anel de chão e retângulo (três formas; IA10 OK), e os três
  padrões leem a regra: rocha e luz cortam o Zumbido e a Badalada. Telégrafos ≥ 0,85 s.
  Pilar(es): Identidade — Evidência de conclusão: nenhum guarda com o mesmo par de padrões
  de outro reino (AC-R8-12).
- **Padrão 2 da Larva:** Emergir sob o Jogador vale como na tabela — decidido por recomendação (2026-11-24).
- **Lacaio do Pesadelo:** id definitivo `larva_palida` — decidido por recomendação (2026-11-24).
- **Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** A **Larva Pálida** é uma larva
  gorda e segmentada, cor de areia-osso, com mandíbulas de cristal pálido; os anéis do corpo se
  abrem ao escavar. Números e formas iguais aos do antigo Eco do Veio. Onde §1 ("Enterrar"),
  §3 (lacaio do *Chamado das Fendas*), Dados e AC-R8-01 dizem "Eco do Veio"/`larva_do_vazio`,
  leia Larva Pálida. O Eco do Veio continua no cânone, fora do Alpha.
  Pilar(es): Identidade — Evidência de conclusão: nenhum Eco na Garganta; lacaio do Pesadelo
  só com fauna da Garganta.
- **O Verme-Lanterna é uma escolha:** matá-lo cedo tira a pressão do pulso, mas apaga a
  luz que mostra os enterrados. Profundidade sem texto.
- **Ondas por orçamento (Câmaras F1-A, `d` 6, `t` 3; exemplo do próprio GDD):**

| Sala | `p` | Orçamento por onda | Ondas | Inimigos típicos (custo médio 1,5) |
|---|---|---|---|---|
| `atrio` | 0 | **6,0** | 1 | 4 |
| `emboscada` | 3 | **6,53** | 3 | 4 |
| `combate_denso` | 6 | **14,82** | 3 | 9 (teto; o pico de fauna da run, WV5 avisa de propósito) |
| `elite_guarda` | 9 | **11,28** (2 ondas) + guarda + **7,05** | 3 | 7, depois guarda + 4–5 |

---

## 3. Chefe — Pesadelo da Garganta

- **Id:** `pesadelo_fendas_subterraneas` (código). Nome na tela: **Pesadelo da Garganta**.
  Patamar 4 — Chefe de Zona. Corpo modular de ~50 m (cabeça, segmentos dorsais), núcleo
  magenta (L* ≤ 70), sombra sob a areia.
- **Pactuável:** **nunca** (Chefes R9-A: pactuar o último chefe não tem run seguinte).
- **Vida:** Chefes F8-A, `hp_mult` 4,84 → 3 388 (`vida_rel` 1,00; o código tem 9 500). Fechado pela decisão 1 (emenda Alpha, 2026-11-24): **3 388**.
- **Limiares:** `[0,66; 0,33]` (**3 fases**, Chefes R7-A, **[a confirmar]**) → 2 236 e 1 118.

**4 padrões próprios (Chefes R5-A; nomes de tela [PROPOSTA]):**

| # | Nome na tela | Id | Forma | `exec` | Preparo | Recarga | `dano_mult` | Proj F1→F2 | Leitura |
|---|---|---|---|---|---|---|---|---|---|
| 0 | **Tentáculos da Fenda** | `tentaculos_vazio` | circulo 220 | onda_terreno | 0,74 | 1,25 | 1,10 | 6→9 | a areia se ergue em 5 pontos em arco em volta do jogador; não nascem na rocha nem na luz |
| 1 | **Escavação** | `escavacao_abissal` | retangulo 300 × 1360 | investida_linha | 0,82 | 1,40 | 1,20 | 5→7 | a cabeça afunda e a sombra corre; **padrão de arena** (abaixo) |
| 2 | **Olhar da Garganta** | `olhar_abismo` | anel 520 | anel_proj | 1,10 | 1,50 | 1,25 | 10→14 | os olhos da cabeça se abrem todos de uma vez |
| 3 | **Chamado das Fendas** | `chamado_fendas` | circulo 310 | invocar_adds | 0,76 | 1,35 | 1,15 | lacaio: ~~Eco do Veio~~ Larva Pálida (`larva_palida`; emenda Alpha, 2026-11-24) | o corpo vibra e a areia em volta se abre |

- "Vazio", "Abismo" e "Selos" saem do texto exibido. Preparos ≥ 0,74 s.
- **Padrão de arena — Escavação (R13-A.5):** se o fim do percurso cair dentro de uma
  fresta de Luz Estável, o Pesadelo emerge **na borda** dela e fica **exposto** 1,5 s,
  dano × 1,25 (ponto fraco da tabela R13-A). O jogador ganha ficando **na luz, na linha**
  da escavação: a defesa vira ataque.
- **Ponto fraco 2 — Sinos [PROPOSTA]:** golpear ou interagir com um dos 3 **Sinos de
  Cristal** da arena com o chefe em `Execucao` da Escavação → ele emerge no ponto em que
  está, **exposto** 1,5 s. Os dois gatilhos dividem a mesma recarga (12 s).
- **Âncoras de Pedra [PROPOSTA; antes "Selos Antigos"]:** 4 interativos (canal de
  0,5 s cada). Com as 4 acesas, a **Corrente das Âncoras** prende o Pesadelo à superfície
  por `corrente_ancoras_s` (8,0 s): no ciclo, a Escavação é trocada pelos Tentáculos.
  Depois as 4 apagam e só religam após 20 s. As Âncoras **seguram por um tempo, não
  selam** (Inviolável VII intocado).
- **Fora do Alpha (do código):** Regeneração de 120 HP/s sob a areia, × 2,0 da luz, ×
  1,65 do sino, +35% das Âncoras e a Devoração Total de 75 de dano — passam dos tetos da
  R13-A (só `exposto`, × 1,25–1,50). Ver OQ 2.
- **Fases:**
  - **Fase 2 (≤ 66%):** `TransicaoFase` de 30 passos; recargas × 0,60, andar × 1,15,
    `variante_f2`; ~~tremor da arena × 0,75 (9,0 → 6,75 s)~~ `tremor_escavacoes` da arena 3 → 2 (emenda Alpha, 2026-11-24).
  - **Fase 3 (≤ 33%):** `TransicaoFase`; recargas × 0,50, ~~tremor × 0,75 de novo (≈ 5,1 s)~~ `tremor_escavacoes` 2 → 1, com o mínimo de 5 s (emenda Alpha, 2026-11-24). Na arena, as escavações do chefe (Escavação) e dos lacaios contam.
    Preparos nunca encurtam. Dois limiares num golpe: pula a Fase 2 (Chefes edge case).
- **Arena (`ArenaDef`, forma `caverna`):** 3800 × 2100 px, zoom 0,82 (Bloco 5.1,
  coordenadas mantidas). Jogador na laje de rocha sul (1900, 1860); chefe no chão de areia
  (1900, 960). 4 lajes de rocha (sul, oeste, leste, norte); **3 frestas de Luz Estável**
  (r 130) em (840, 1050), (2960, 1050), (1900, 540); **4 Âncoras de Pedra** em (1180,
  600), (2620, 600), (1180, 1500), (2620, 1500); **3 Sinos de Cristal** em (540, 1050),
  (3260, 1050), (1900, 260). **Sem portal norte**: a vitória não abre saída (abaixo).
  Mecânicas do código: `escavacao_solo_arenoso` (3,0 s), `tremor_tectonico_periodico`
  (9,0 s; ~~mantido~~ vira `tremor_de_escuta` [PROPOSTA de id], emenda Alpha, 2026-11-24), `ressonancia_luz_sagrada_contencao` → **`ressonancia_luz_estavel_contencao`**
  [PROPOSTA de id]. Tamanho acima do limite da Cena: OQ 1.

```
  +------------------------------------------------------------------+
  |                    (SINO N) rocha norte                          |
  |                    [LUZ N]                                       |
  |        <ÂNC NW>                            <ÂNC NE>              |
  | (SINO W) rocha O  [LUZ W]   areia   PESADELO   [LUZ E] rocha L (SINO E)
  |        <ÂNC SW>                            <ÂNC SE>              |
  |                    rocha sul — JOGADOR (1900, 1860)              |
  +------------------------------------------------------------------+
  areia = onde tudo emerge   rocha / LUZ = onde nada emerge
```

- **Fim da run (Run R4-A):** zerar o Pesadelo dispara `camara_limpa` com `r = 8`,
  `i = 6`: `fim_da_run`, `fragmentos_vitoria` (6), resumo de 15 campos e tela final, **sem
  Transição e sem portal**. Pós-luta (Art Bible 2.9): o tremor para, a areia assenta, as
  três frestas de luz se alargam devagar; a câmera recua **para cima**, mostrando mais
  rocha e mais névoa, **nunca um fundo, centro ou buraco** (Art Bible 6.5).

---

## 4. Atmosfera e camadas

**Paleta trocada [PROPOSTA]:** a do código (`#1A1724`, `#372C4A`, violáceos) sai, porque a
Garganta **não pode ter traço lilás** (proposta de nomes §4.8). Matiz novo: ar **terra
queimada escura** `#3A3328`, luz-chave **vertical de cima, só nas frestas** `#E8DCC0`
(osso quente), sombra `#0B0A08`, contraste **máximo** (o reino mais escuro, o único com
luz só pontual). Magenta só no núcleo do chefe; a luz do Verme-Lanterna é osso-frio, para
não se confundir nem com o telégrafo nem com a Luz Estável. Profundidade dentro do reino: cada sala escurece um passo; a arena é a
mais escura da run.

**Descida sem cratera:** a fundura se lê por **paredes que sobem para fora da tela** e pela
luz que só chega de cima, **nunca** por um chão em funil, uma bacia ou um ponto central
para onde tudo aponta. "Bacia arenosa" do código vira **chão de areia**.

| # | Camada | Conteúdo |
|---|---|---|
| 1 | Fundo / teto de névoa | faixas chapadas quase pretas; no alto, a fresta de luz distante por onde se desceu |
| 2 | Névoa distante | paredões verticais em camadas, areia escorrendo em cascatas finas |
| 3 | Parede e borda traseira | rocha estriada, raízes secas penduradas, veios apagados |
| 4 | Chão de combate | areia plana `L*` 22–30, fendas secas ramificadas; rocha mais clara (`L*` 36) onde nada emerge |
| 5 | Objetos | Âncoras de Pedra (3 px), Sinos de Cristal (3 px), pedras soltas (1,5 px, flanco) |
| 8 | Primeiro plano | areia caindo do alto em cortinas finas nos cantos (≤ 15%) |

**Partículas:** areia escorrendo das paredes sem parar; grãos que saltam no tremor; pó em
suspensão iluminado só dentro das frestas.

---

## 5. Música e ambiência

- **Ambiente:** grave sub-tectônico contínuo (~42 Hz, com versão audível em ~84 Hz para
  alto-falantes pequenos); areia deslizando.
- **Combate:** pulso lento de 88 BPM em tambores enterrados (abafados) e cordas graves em
  cluster.
- **Enterrado por perto:** chiado de areia que se desloca, panorâmico na direção do rastro
  (aviso para quem não enxerga o rastro: acessibilidade).
- **Tremor:** o grave sobe 0,8 s antes; no efeito, estalo seco geral.
- **Luz Estável:** dentro da fresta, a mixagem filtra os graves (a sala "respira").
- **Sinos:** acorde puro de cristal (440 + 660 Hz), sem reverberação de igreja.
- **Chefe:** Fase 2 entra uma camada de batimento lento e viscoso; Fase 3 tira a
  percussão e deixa só o grave e o batimento.
- **Vitória:** 3 s de silêncio total (o único silêncio da run), depois um tema curto de
  cordas, sem metais triunfais (o mundo não foi salvo; a run terminou).

---

## 6. Eventos e segredos

| # | Nome [PROPOSTA] | Tipo | Onde | Regra | Recompensa |
|---|---|---|---|---|---|
| 1 | **Sino Perdido** | segredo | `combate_denso` | um Sino de Cristal meio enterrado no flanco; golpear força todos os enterrados a emergir expostos 1,0 s; 1 uso por sala | ferramenta + registro de Codex "Sino sem afinador" |
| 2 | **Fresta que Pisca** | evento | `emboscada` (≈ 50% das seeds) | a luz alterna entre as 2 frestas a cada 6,0 s, com 0,6 s de esmaecimento antes de apagar | obriga a mudar de abrigo |
| 3 | **Âncora Apagada** | segredo | `santuario_cura` | uma Âncora de Pedra tombada; interagir 2 s a faz soar uma vez | registro de Codex "Âncora de Pedra" |
| 4 | **Rastro Grande** | evento | `elite_guarda` | ao entrar, um rastro enorme passa sob a sala e some; nada ataca (antecipa o chefe) | narrativa, sem recompensa |
| 5 | **Eco da Garganta** | monólito de eco | `atrio`, `santuario_cura`, `altar_preco` | os 3 ecos do reino | registro de Codex |

- **Pilar(es): Rejogabilidade, Sensação de jogo — Evidência de conclusão:** ≥ 1 de 3
  jogadores usa o Sino Perdido sem dica; evento 2 em ≈ 50% de 20 seeds.

---

## 7. Layout e pacing

| Sala | Vestimenta do reino [PROPOSTA] | Frestas | Intensidade | Tempo-alvo |
|---|---|---|---|---|
| 0 `atrio` | patamar de rocha que dá para areia; a 1ª fresta perto da entrada (ensina) | 1 | 2 | 10–25 s |
| 1 `emboscada` | galeria baixa; Fresta que Pisca | 2 | 3 | 15–35 s |
| 1 `santuario_cura` | gruta de rocha sem areia; Âncora Apagada | 1 (decorativa) | 0–1 | 5–20 s |
| 2 `combate_denso` | salão de areia; Sino Perdido | 2 | 4 | 25–60 s |
| 2 `altar_preco` | laje de rocha isolada no meio da areia parada | 0 | 0–1 | 5–20 s |
| 3 `elite_guarda` | Rastro Grande; Sineiro no alto | 2 | 4 | 30–60 s |
| 4 `camara_chefe` | caverna | 3 | 5 → 5+ | 60–150 s (Chefes); código 330–420 s |

**Flow:** cada sala começa na rocha da entrada (abrigo garantido) e termina com as portas
numa laje de rocha (Câmaras R13-A): o jogador sempre cruza a areia, nunca a evita. As
frestas são o ponto mais claro da tela e puxam o olho para os abrigos.

```
5+|                                   ########
5 |                                   ########
4 |                 ####   #####      ########
3 |        ####     ####   #####      ########
2 | ####   ####     ####   #####      ########
0 |                                           ..  (silêncio, vitória)
  +--------------------------------------------------
    átrio  embosc.  denso  elite      chefe (3 fases) -> fim da run
```

**Tempo estimado do reino:** 3–5 min sem o chefe; 5–8 min com ele (a luta mais longa da run).

---

## 8. Narrativa ambiental (Lore Freeze)

**Mostra:** areia que escorre das paredes sem acabar; Âncoras de Pedra antigas, várias
tombadas, sem marca de autor; sinos de cristal que soam numa nota que ninguém afinou (não
se diz quem); rastros enormes que passam por baixo das salas.

**Proibido aqui:**
- nenhum lugar além da Garganta é mostrado, nomeado ou sugerido: nada de lilás, cratera,
  enclave, cidade ou "centro"; o fundo da vitória mostra mais rocha e névoa;
- nada de "Selo" em objeto de cenário (Âncoras de Pedra, Corrente das Âncoras); nada
  "sela" a criatura com sucesso;
- nada de "Luz Sagrada": a Luz Estável não tem origem divina;
- nada de "Vazio" como plano ou lugar;
- nenhuma runa legível, Doutrina, Universidade, Academia ou assinatura nas rochas (o
  código fala em "runas anteriores à Universidade": sai; ficam marcas gastas sem
  alfabeto).

**Linha de cânone:** *Garganta da Beira — Zona de Beira — ponto onde um rasgo desceu terra
adentro sem desacelerar.* `Canon level: Under Review`. **Resposta verdadeira (interna):**
o rasgo continua descendo, devagar demais para ser visto; a areia é a terra que ele
arrasta. Quem fincou as Âncoras tentou segurar o que escava, não o rasgo. O Pesadelo é a
Anomalia que cresceu acompanhando a descida.

---

## 9. Dados (`RegionDef`)

| Campo | Valor | Fonte |
|---|---|---|
| `id` | ~~`terras_baldias_subterraneas`~~ `garganta_da_beira` (emenda Alpha, 2026-11-24, decisão 6) | Conteúdo R2-A |
| `ordem` / `tier` / `d` / `a` | 8 / 3 / 6 / 0 | Run R10-A |
| `conexoes` | [] (folha) | Run R10-A |
| `hp_mult` / `dmg_mult` | 4,84 / 2,14 | Run F4-A (código 4,80 / 2,15) |
| `fragmentos_chefe` | ~~3~~ **2** | ~~Run F2-A~~ Economia F3-A (corrigido em 2026-11-29) |
| `comuns` | ~~`larva_do_vazio`~~ `larva_palida`, `olho_escavador`, `verme_lanterna` (emenda Alpha, 2026-11-24) | §2 |
| `guarda` | `oraculo_do_abismo` | §2 |
| `chefe` / `arena_chefe` | `pesadelo_fendas_subterraneas` / `arena_garganta` [PROPOSTA; código `arena_abismo_dos_selos`] | §3 |
| `mecanicas` | `areia_escavavel` (contínua), `luz_estavel_contencao` (contínua), ~~`tremor_tectonico_periodico` (evento, 9,0 s)~~ `tremor_de_escuta` (evento, por escavações; emenda Alpha, 2026-11-24) [PROPOSTA] | §1 |
| `camera_zoom_sala` | 1,00 | Câmera R13-A |
| `arena_escala` | 1,00 | Câmaras F7-A |
| `paleta` | `paleta_garganta` [PROPOSTA]: fundo `#0B0A08`, chão `#24201B`, borda `#3D352B`, névoa `#3A3328`, seguro `#E8DCC0`, acento `#E0259C` só no núcleo do chefe | §4 |
| `props` | pedra solta, raiz seca pendurada, Âncora tombada (decorativa) | Câmaras R5b-A |
| `posicao_arvore` | (0,50; 0,08) | código |
| chaves | `REGION_TERRAS_BALDIAS_SUBTERRANEAS_NAME/SUBTITLE/HINT`; subtítulo [PROPOSTA] "Onde a Terra Escuta" | Conteúdo R7-A |

**Tuning knobs [PROPOSTA]:**

| Knob | Inicial | Faixa | Efeito / risco |
|---|---|---|---|
| `enterrado_s` | 1,5 | 0,8–2,5 | > 2,5: o jogador espera sem fazer nada |
| `folga_emersao_px` | 45 | 30–80 | < 30: emerge colado em quem está na borda da luz |
| `exposto_areia_s` | 1,0 | 0,6–1,5 | — |
| ~~`tremor_intervalo_s`~~ | ~~9,0~~ | ~~7–12~~ | ~~< 7: enterrar perde sentido~~ — sai (emenda Alpha, 2026-11-24) |
| `tremor_escavacoes` (emenda Alpha, 2026-11-24) | 3 (arena F2 2, F3 1) | 2–5 | 1 nas salas: enterrar perde sentido; > 5: o tremor some |
| `tremor_teto_s` (emenda Alpha, 2026-11-24) | 12,0 | 9–16 | < 9: volta a ser relógio; > 16: sala parada |
| `tremor_minimo_s` (emenda Alpha, 2026-11-24) | 5,0 | 4–8 | < 4: tremores em cadeia |
| `tremor_preparo_s` | 0,80 | 0,60–1,00 | < 0,60 viola R13-A.3 |
| `tremor_mult_vel` | 0,85 | 0,75–1,00 | < 0,75: punição dupla com o reino 7 |
| `frestas_por_sala` | 1–2 | 1–3 | 0: a regra some; > 3: nunca há risco |
| `rocha_entrada_px` | 220 | 160–300 | — |
| `corrente_ancoras_s` | 8,0 | 6–12 | > 12: a Escavação some da luta |
| `luz_verme_raio_px` | 220 | 160–300 | — |
| `sineiro_zumbido_anel_px` (emenda Alpha, 2026-11-24) | 140–280 | 120–320 | > 320: cobre a sala inteira |

### 9.1 Fórmulas (emenda Alpha, 2026-11-24)

Regras numéricas que este GDD já define, juntas num lugar. Passo = 1/60 s.

**F-R8-1. Emersão.** Se o ponto cai na luz ou na rocha: `ponto = borda_mais_proxima +
folga_emersao_px` (45) para fora. Enterrado sob a fresta: emerge na borda, `exposto =
exposto_areia_s × 60` = 60 passos, `dano_recebido = round(dano × 1,25)`.

**F-R8-2. Tremor de Escuta.** `escuta = escuta + 1` por escavação. Começa quando
`escuta ≥ tremor_escavacoes` **ou** (`enterrados ≥ 1` e `passos_sem_tremor ≥
tremor_teto_s × 60` = 720), e sempre com `passos_sem_tremor ≥ tremor_minimo_s × 60` =
300. Preparo: `tremor_preparo_s × 60` = 48 passos. Efeito: enterrados expostos 60 passos;
jogador na areia `vel × tremor_mult_vel` (0,85) por 60 passos.

**F-R8-3. Orçamento de onda.** Câmaras F1-A com `d` 6, `t` 3 (tabela do §2):
`orcamento = (3 + 0,9 × p + 3) × k_modelo`. Exemplos: `atrio` → 6,0; `emboscada`, `p` 3 →
`(3 + 2,7 + 3) × 0,75 = 6,53`; `combate_denso`, `p` 6 → `(3 + 5,4 + 3) × 1,30 = 14,82`.

**F-R8-4. Vida e fases do chefe.** `vida_chefe = round(700 × vida_rel × hp_mult(8))` =
`round(700 × 1,00 × 4,84)` = **3 388** (decisão 1). Limiares: `round(3 388 × 0,66)` =
2 236 e `round(3 388 × 0,33)` = 1 118.

**F-R8-5. Ponto fraco.** `exposto` 90 passos, × 1,25, recarga 720 passos (Chefes R13-A.6).
Corrente das Âncoras: `corrente_ancoras_s × 60` = 480 passos.

**F-R8-6. Fragmento do chefe.** `frag_chefe = base_chefe + bonus_final` = `1 + 1` = **2** (corrigido em 2026-11-29) (Economia
F3-A, citada pela Run); a vitória soma `fragmentos_vitoria` = 15 (decisão 5).

---

## Edge Cases

- **Jogador parado na fresta o tempo todo:** os comuns emergem na borda e atacam de lá;
  atiradores (Olho, Verme) acertam normalmente. A luz nega emboscada, não protege de tudo.
- **Todos os inimigos enterrados e a sala sem ninguém visível:** o tremor seguinte (pela
  `escuta` ou, no máximo, pelo teto de 12 s; emenda Alpha, 2026-11-24) expõe todos; a sala nunca fica presa (a onda só acaba com abates).
- **Enterrado quando a onda acaba por abate de outro:** a onda não acaba enquanto houver
  enterrado vivo.
- **Emersão sem ponto válido (borda da luz encostada na rocha):** emerge no ponto de areia
  válido mais perto do alvo, a ≥ `folga_emersao_px` do jogador.
- **Fresta que Pisca apagando com o jogador dentro:** a proteção dura até o fim do
  esmaecimento (0,6 s).
- **Âncoras acesas quando o chefe entra em `TransicaoFase`:** a Corrente continua; o tempo
  pausa na transição.
- **Sino golpeado fora da Escavação:** soa, não expõe, não gasta a recarga do ponto fraco.
- **Morte do jogador e do chefe no mesmo passo:** vale a ordem da Run (morte do jogador
  primeiro: run perdida), como no Limiar.
- **Chefe zerado com tremor em telégrafo:** a fila de eventos é limpa em `HitstopFinal`.

## Dependencies

| Sistema | Direção | O quê |
|---|---|---|
| `run-e-regioes.md` | depende | folha da árvore, vitória (R4-A), `fragmentos_vitoria` |
| `chefes.md` | depende / pede | R5-A, R7-A (3 fases), R9-A (não pactuável), R13-A; **pede** Sinos como 2º gatilho de ponto fraco e a Corrente das Âncoras como troca de padrão no ciclo |
| `camaras-e-ondas.md` | pede | areia, rocha de entrada e frestas no fluxo `sala`; onda que não acaba com enterrado vivo |
| `ia-de-inimigos-e-elites.md` | pede | estado `enterrado`, regras de emersão, luz do Verme, padrões 2 e 3 (§2) |
| `conteudo-orientado-a-dados.md` | pede | ids `areia_escavavel`, `luz_estavel_contencao`, `arena_garganta`, `paleta_garganta` |
| Art Bible / pipeline | pede | troca da paleta (sem lilás); linha de matiz 4.4; vitória sem fundo-centro |
| HUD | pede | 2 entalhes na barra do chefe (limiares 0,66 e 0,33, tarefa 38) |
| áudio | pede | panorâmica do rastro, silêncio da vitória |

## Acceptance Criteria

- **AC-R8-01:** **GIVEN** ~~um Eco do Veio~~ uma Larva Pálida (emenda fauna exclusiva, 2026-11-24) enterrada cujo ponto de emersão cai dentro de uma
  fresta, **WHEN** emerge, **THEN** aparece na borda + 45 px.
- **AC-R8-02:** **GIVEN** um enterrado passando sob uma fresta, **WHEN** entra nela,
  **THEN** emerge na borda e fica 60 passos exposto com dano × 1,25.
- ~~**AC-R8-03:** **GIVEN** 540 passos de combate, **WHEN** o tremor resolve depois de 48
  passos de preparo, **THEN** todo enterrado emerge exposto e o jogador na areia anda × 0,85
  por 60 passos; na rocha ou na luz, não.~~
- **AC-R8-03 (emenda Alpha, 2026-11-24):** **GIVEN** uma sala com `escuta` 2 e 400 passos
  sem tremor, **WHEN** um 3º inimigo se enterra, **THEN** o tremor telegrafa 48 passos a
  partir do ponto dessa escavação, todo enterrado emerge exposto 60 passos e o jogador na
  areia anda × 0,85 por 60 passos (na rocha ou na luz, não); **GIVEN** 1 enterrado e 0
  escavações novas, **WHEN** passam 720 passos, **THEN** o tremor começa.
- **AC-R8-04:** **GIVEN** o Pesadelo com 3 388 de Vida, **WHEN** cai a 2 236 e a 1 118,
  **THEN** rodam 2 `TransicaoFase`; na Fase 3 as recargas são × 0,50 e ~~o tremor ≈ 5,1 s~~
  `tremor_escavacoes` = 1, com 300 passos de mínimo (emenda Alpha, 2026-11-24).
- **AC-R8-05:** **GIVEN** a Escavação terminando dentro de uma fresta, **WHEN** o chefe
  emerge, **THEN** fica na borda, exposto 90 passos, × 1,25, e não tem outro exposto por
  720 passos.
- **AC-R8-06:** **GIVEN** as 4 Âncoras acesas, **WHEN** a Corrente começa, **THEN** por
  480 passos o ciclo usa Tentáculos no lugar da Escavação.
- **AC-R8-07:** **GIVEN** o chefe zerado, **WHEN** a câmara fica limpa, **THEN** sai
  `fim_da_run` com vitória, nenhum portal abre e o resumo mostra 35 câmaras limpas.
- **AC-R8-08:** **GIVEN** a catalogação, **WHEN** valida, **THEN** CH12 recusa
  `pactuavel = true` neste chefe; WV12, IA9, IA10, CH1 com 0 erros.
- **AC-R8-09 (visual):** captura de cada sala, da arena e da tela de vitória, sem lilás e
  sem fundo em funil.
- **AC-R8-10 (Lore):** texto exibido sem "Vazio", "Selo" (fora do Selo do jogador),
  "Sagrada", "Abismo dos Selos", "Universidade".
- **AC-R8-11 (Playtest; emenda Alpha, 2026-11-24):** **GIVEN** 3 jogadores sem tutorial,
  **WHEN** terminam a Garganta, **THEN** ≥ 2 de 3 ficam na luz contra enterrados de
  propósito, ≥ 2 de 3 dizem que "o final parece final" e nenhum descreve o tremor como
  igual ao das Escarpas.
- **AC-R8-12 (§2; emenda Alpha, 2026-11-24):** **GIVEN** o Sineiro Cego e o jogador na luz
  dentro do alcance do Zumbido na Areia, **WHEN** o golpe executa, **THEN** o jogador não
  leva dano; na areia, leva. A validação não acha outro guarda com o par
  `ring_6` P 0,82 + `leque` P 0,85.

## Open Questions

1. Arena 3800 × 2100 acima do limite da Cena (2880 × 1620): cortar ou abrir o limite.
2. Regeneração sob a areia e Devoração Total (código): entram no Alpha com uma exceção na
   R13-A, ou ficam para depois? Sem elas, a luta perde o "clímax de wipe" do código, mas
   ganha legibilidade.
3. Limiares `[0,66; 0,33]` estão **[a confirmar]** nos Chefes.
4. A troca de paleta (sem violáceo) precisa do art-director antes de qualquer arte nova.
5. A Escavação periódica de 3,0 s do código vira só o padrão 1 (proposta) ou continua
   como relógio próprio? Dois relógios de escavação seriam dois vínculos (R13-A.5).
