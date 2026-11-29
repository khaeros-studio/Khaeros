# Reino 7 — Fendas Cinzentas

> **Status**: Designed (marco A2)
> **Author**: level-designer (subagente), 2026-11-22, a pedido da aba de Produção (tarefas 48–49)
> **Last Updated**: 2026-11-22 (criação) · 2026-11-24 (emenda Alpha: Lacraia de Elos com 2º padrão e silhueta próprios; `lacraia_de_elos` nos Dados; conexão `garganta_da_beira`; não pactuável (decisão 3); Vida fechada (decisão 1); §9.1 Fórmulas)
> **Canon level**: Under Review — toda invenção deste documento é **[PROPOSTA]**; nomes aprovados em `design/narrative/proposta-nomes-9-reinos.md` (§1–§3).
> **Ordem na árvore**: 7 · `d` 5 · `t` 3 · `a` 0 (nó obrigatório) · Profundidade 8 · filho: reino 8
> **Id no código**: `fendas_cinzentas` (mantido)
> **Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada (salas 0–6 e arena) + playtest com veredito ("o jogador atrai uma investida para um monólito de propósito" em ≥ 2 de 3) + revisão do CD + Lore Freeze OK.

---

## Summary

As Fendas Cinzentas são Terras Cicatrizadas: fendas que não erodem, poeira parada no ar,
cor de fotografia desbotada. No meio delas, **monólitos** que sobreviventes sem nome
ergueram para segurar uma criatura. A regra do reino é **Monólitos e Correntes**: correntes
partidas no chão prendem o passo, e todo corpo que investe contra um monólito para e fica
exposto. O chefe é o **Quebra-Grilhões**, a criatura que partiu as correntes e ficou.

## Overview

O reino 7 é o penúltimo nó, obrigatório em toda run vencedora. É o reino do **touro e do
matador**: a fauna e o chefe atacam em linha reta, e o jogador vence usando o cenário como
arma, atraindo investidas para os monólitos. As mecânicas do código
(`terreno_dificil_correntes`, `ressonancia_monolito_atordoamento`,
`catalogo_mapas_bosses.gd`) existem só na arena. Aqui elas viram regra de todas as salas,
para que o chefe seja o exame de algo treinado no reino inteiro.

Âncora canônica: Terras Cicatrizadas (Nº 017 §2.1), *"fendas que não erodem, poeira que
paira em pontos fixos do ar como se o tempo tivesse hesitado"*. O subtítulo antigo
"Fosso-Prisão" sai: não há instituição carcerária (proposta de nomes §1 reino 7).

---

## 1. Identidade e regra mecânica própria

**Dica de entrada [PROPOSTA]:** "As correntes ainda seguram o passo. Os monólitos ainda seguram o golpe."

**Regra: Monólitos e Correntes [PROPOSTA].**

1. **Correntes Partidas (zona contínua).** Toda sala de combate tem `faixas_por_sala`
   (1 em `atrio` e `emboscada`, 2 em `combate_denso` e `elite_guarda`) faixas de correntes
   partidas no chão, retângulo 520 × 140 px, horizontais, posição pelas âncoras de pilar
   (fluxo `sala`), nunca na linha entrada → portas.
   - Jogador andando na faixa: velocidade × `mult_vel_correntes` (0,78). **O dash ignora**
     a faixa (cruza 140 px em ≈ 0,10 s).
   - Inimigo comum andando na faixa: × 0,78 também. **Em investida** (padrão com `exec`
     `investida`), o inimigo **ignora** a faixa: as correntes são trilhos visuais que
     anunciam por onde as investidas vêm.
2. **Monólitos (obstáculo).** Em toda sala de combate, `monolitos_por_sala` (1 em `atrio`,
   2 nas outras) dos pilares do sorteio (Câmaras R5-A) são **monólitos**: raio 68 px, bloqueiam
   corpos e projéteis, têm `cargas_monolito` (2).
3. **Monólito segura o golpe.** Um inimigo em `Execucao` de investida cujo corpo encosta
   num monólito com carga:
   - para no mesmo passo;
   - fica **exposto** por `exposto_monolito_s` (1,0 s): sem preparo novo, dano recebido
     × `mult_exposto` (1,25);
   - o monólito perde 1 carga (racha na primeira, quebra na segunda: vira escombro baixo,
     sem colisão, até o fim da sala).
   - No chefe, valem os números de Chefes R13-A.6 (1,5 s, × 1,25, recarga 12 s).
4. **Investida do jogador:** a regra **não** vale para o jogador (ele não fica exposto
   ao bater num monólito): a assimetria é de propósito, o lugar segura criaturas.

**Leitura:** monólito intacto com argolas vazias; rachado com fendas de magenta contido
(L* ≤ 45); faixas de corrente com elos grandes, traço 1,5 px, sem brilho. A poeira parada
do reino **se alinha** à linha de uma investida durante o preparo dela: um reforço
ambiental ao telégrafo, nunca um substituto.

**Pilar(es): Profundidade, Identidade — Evidência de conclusão:** teste gdUnit (parada no
monólito, 60 passos de exposto, × 1,25, 2 cargas, faixa × 0,78, dash imune, investida
imune) verde; captura de um monólito intacto, rachado e quebrado; playtest em que ≥ 2 de
3 jogadores usam um monólito sem tutorial.

---

## 2. Fauna e encontros

| Espécie (id) | Papel | Custo de onda | Padrão 1 (código) | Padrão 2 [PROPOSTA] | Padrão 3 (guarda) [PROPOSTA] | Liga com a regra |
|---|---|---|---|---|---|---|
| **Flagelado de Ferro** (`flagelado_de_ferro`) | comum | pesado 2,0 | Açoite (strike → setor, P 0,66 s) | **Chicote Longo**: retangulo 70 × 380 px, `longe` 220 px, P 0,80 s | — | alcança quem está preso na faixa |
| **Arremessador de Elo** (`arremessador_de_elo`) | comum | atirador 1,5 | Elo arremessado (acelerado → disparo, P 0,66 s) | **Elo que Puxa**: retangulo 60 × 520 px, P 0,75 s, puxa 45 px (o `puxar` no jogador é **[a confirmar]** no Combate; sem ele, o padrão só causa dano) | — | puxa o jogador para a faixa |
| ~~**Mastim dos Grilhões** (`mastim_grilhoes`)~~ | ~~comum~~ | — | — | — | — | sai: quadrúpede canino, repetia o arquétipo do Vulto Mudo do Limiar (emenda fauna exclusiva, 2026-11-24) |
| **Lacraia de Elos** (`lacraia_de_elos` · hoje `mastim_grilhoes`) [PROPOSTA] (emenda fauna exclusiva, 2026-11-24) | comum | enxame 1,0 | **Investida de Elos** (lunge → retangulo, P 0,48 s): encolhe os elos como mola e dispara em linha | ~~**Enrolar**: círculo r 110 px, `perto` 120 px, P 0,55 s; ergue a frente e fecha o corpo em espiral~~ **Rabo de Argola** (emenda Alpha, 2026-11-24): setor de 160° **para trás**, r 140 px, só quando o jogador está atrás dela (`atras`, ≤ 150 px), P 0,60 s; telégrafo: a cauda sobe em gancho e os elos chacoalham com som de corrente | — | investe: para nos monólitos (alvo da regra); o Rabo pune quem a contorna em vez de usar o monólito |
| **Carcaça Acorrentada** ★ (`carcereiro_acorrentado`) | guarda | fora do orçamento | **Investida Pesada** (lunge → retangulo, P 0,82 s) | **Correntes em Anel**: anel r 220, P 0,90 s | **Arremesso de Correntes**: leque de 5 elos, P 1,00 s; elo que cai numa faixa a **tensiona** por 3,0 s (× 0,60 de velocidade nela) | investe (monólito) e piora as correntes |

- **Classes:** enxame, atirador, pesado (WV12 OK). **IA10:** formas distintas por espécie;
  guarda retangulo/anel/setor: OK.
- O ~~Mastim~~ **a Lacraia** (emenda fauna exclusiva, 2026-11-24) é o comum mais barato e o que mais ensina a regra: aparece em toda onda pelo
  sorteio por custo.
- **Padrão 2 da Lacraia:** Rabo de Argola vale como na tabela, com a condição `atras` da IA R23-A — decidido por recomendação (2026-11-24).
- **Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** A **Lacraia de Elos** é uma
  centopeia longa e chata de elos de corrente partidos, patas de ferro e cabeça de argola com
  dois cristais magenta: corrente que ganhou vida e bate no monólito como as correntes que ele
  segurou. Números e formas iguais aos do Mastim; a matriz não muda. Onde §1, Dados e ACs
  dizem "Mastim"/`mastim_grilhoes`, leia Lacraia de Elos.
  Pilar(es): Identidade — Evidência de conclusão: nenhum quadrúpede canino fora do Limiar.
- **Lacraia × Rastejador de Espinho (emenda Alpha, 2026-11-24).** O par "investida em
  linha + círculo de perto r 110" já é do Rastejador de Espinho (Floresta): o Enrolar sai e
  entra o **Rabo de Argola** (setor para trás, só com o jogador atrás). **Silhueta:** a
  Lacraia **não é rasteira**. Anda com o terço da frente ~~**erguido em gancho** (contorno de
  "?"), sobre seis pares de patas de ferro longas e finas~~ **erguido reto e inclinado, sem curvar em "?"** (o "?" é o contorno do Verme-Lanterna), com uma **pinça de dois ganchos** sob a cabeça de argola, sobre seis pares de **patas de ferro grossas** (patas finas somem a 48 px) (emenda Alpha, 2026-11-24, revisão de silhueta da Arte), que deixam o corpo acima do chão;
  o corpo é uma fila de **argolas grossas e redondas**, metálicas e cinzentas, com dois
  cristais magenta na argola da cabeça. O Rastejador é baixo, sem patas visíveis, de raiz
  trançada e espinhos. Leitura de contorno: alto e segmentado × chato e eriçado.
  Pilar(es): Identidade — Evidência de conclusão: revisão de silhueta lado a lado pelo
  art-director; AC-R7-10 verde.
- **Ondas por orçamento (Câmaras F1-A, `d` 5, `t` 3):**

| Sala | `p` | Orçamento por onda | Ondas | Inimigos típicos (custo médio 1,5) |
|---|---|---|---|---|
| `atrio` | 0 | (3 + 0 + 2,5) × 1,00 = **5,5** | 1 | 3–4 |
| `emboscada` | 3 | (3 + 2,7 + 2,5) × 0,75 = **6,15** | 3 | 4 |
| `combate_denso` | 6 | (3 + 5,4 + 2,5) × 1,30 = **14,17** | 3 | 9 (teto) |
| `elite_guarda` | 9 | 13,6 × 0,80 = **10,88** (2 ondas) + guarda + 13,6 × 0,50 = **6,8** | 3 | 7, depois guarda + 4–5 |

---

## 3. Chefe — Quebra-Grilhões

- **Id:** `tirano_quebra_grilhoes` (código). Nome na tela: **Quebra-Grilhões**. Patamar 4
  — Chefe de Zona. Bruto de ~25 m, braçadeiras partidas, garras. "Tirano" sai.
- **Pactuável:** **não** ~~na opção B da R9-A (recomendada) nem na C. Só na D (fora do Alpha).~~ (decisão 3, emenda Alpha, 2026-11-24: pactuáveis são só os chefes dos reinos 0, 2 e 5).
- **Vida:** Chefes F8-A, `hp_mult` 4,03 → 2 821 (`vida_rel` 1,00; o código tem 6 400). Fechado pela decisão 1 (emenda Alpha, 2026-11-24): **2 821**.
  **Limiares:** `[0,50]`.

**4 padrões próprios (Chefes R5-A; nomes de tela [PROPOSTA]):**

| # | Nome na tela | Id | Forma | `exec` | Preparo | Recarga | `dano_mult` | Proj F1→F2 | Leitura |
|---|---|---|---|---|---|---|---|---|---|
| 0 | **Rasgo das Garras** | `rasgo_tirano` | setor 330 / 100° | pulso_sismico | 0,65 | 1,15 | 1,15 | 4→6 | as garras sobem acima da cabeça |
| 1 | **Investida de Compressão** | `investida_compressao` | retangulo 280 × 1180 | investida_linha | 0,80 | 1,40 | 1,30 | 3→5 | abaixa o ombro e arrasta o pé; **padrão de arena**: não desacelera nas correntes |
| 2 | **Pressão do Pátio** | `pressao_soberana` | circulo 380 | pulso_sismico | 0,78 | 1,35 | 1,20 | 6→10 | ergue os dois punhos fechados |
| 3 | **Frenesi Quebra-Grilhões** | `frenesi_quebra_grilhoes` | anel 450 | anel_proj | 0,82 | 1,40 | 1,30 | 12→14 | as últimas braçadeiras estalam |

- "Soberana" e "Tirano" saem do texto exibido. Todos com preparo ≥ 0,65 s.
- **Ponto fraco:** Investida bate num monólito → `exposto` 1,5 s, × 1,25, recarga 12 s
  (AC-CH-33). O monólito perde 1 carga (2 por monólito; 4 monólitos = até 8 usos, limitados
  pela recarga). **Divergência com o código:** stagger 2,5/3,5 s e × 2,0 — vale o Chefes.
- **Fase 2 (≤ 50%):** `TransicaoFase` de 30 passos, as braçadeiras restantes estouram.
  Recargas × 0,60, andar × 1,15, `variante_f2`. **O código dá +25% de dano, +22% de
  velocidade e investida dupla:** fora da R7-A (a variante só mexe em projéteis, telégrafo
  até +20% e `dano_mult` até +0,10). A investida dupla fica como OQ 2.
- **Arena (`ArenaDef`, forma `retangular`, "Pátio dos Monolitos"):** 3500 × 1840 px, zoom
  0,90 (Bloco 4.1 de `novos-bosses-e-mapas.md`, coordenadas mantidas). Jogador no portão
  sul (1750, 1600); chefe ao norte (1750, 460); **4 monólitos** r 68, 2 cargas, em
  (1160, 640), (2340, 640), (1160, 1200), (2340, 1200); **3 faixas de correntes** (centro
  820 × 140 em y 780; oeste e leste 520 × 140 em y 920); **2 corredores laterais** de 440 px.
  Mecânicas do código: `terreno_dificil_correntes` (contínua) e
  `ressonancia_monolito_atordoamento` (5,0 s; **proposta:** sai como evento periódico — o
  monólito só atordoa quando a investida bate, que já é o ponto fraco; um pulso periódico
  a mais seria um segundo vínculo, contra R13-A.5). Tamanho acima do limite da Cena: OQ 1.
- **Sulco de investida:** investida que bate na parede sem acertar monólito deixa sulco de
  8,0 s que é **uma faixa de correntes temporária** (× 0,78) na linha dela. Reaproveita a
  regra do reino em vez de criar terreno novo.

```
  +------------------------------------------------------------+
  |                     [ PORTAL NORTE ]                       |
  |  C          QUEBRA-GRILHÕES (1750, 460)                 C  |
  |  O      [M1]                              [M2]          O  |
  |  R              ======== correntes ========             R  |
  |  R    === corr. ===                   === corr. ===     R  |
  |  E                                                      E  |
  |  D      [M3]                              [M4]          D  |
  |  O                                                      O  |
  |  R              JOGADOR (1750, 1600)                    R  |
  +------------------------------------------------------------+
  [M] Monólito (2 cargas)   === faixa de correntes   CORREDOR = 440 px livres
```

---

## 4. Atmosfera e camadas

Matiz [PROPOSTA] (Art Bible 4.4): ar **cinza pálido quente** `#8E8A84`, luz-chave
**difusa e desbotada** `#E4DFD6` vinda de cima, sem sombra dura, sombra `#1B1C21`,
contraste **baixo** no fundo e **médio** no chão (cor de "fotografia exposta à luz por
tempo demais", Nº 017 §2.1). Acento: o cinza-metal `#9CA3AF` do código nas correntes;
magenta só nos monólitos rachados (L* ≤ 45). Distinção do Limiar: lá o cinza é azulado e
frio; aqui é quente e lavado.

| # | Camada | Conteúdo |
|---|---|---|
| 1 | Fundo / teto de névoa | 2 faixas quase brancas, pálidas; nenhum céu definido |
| 2 | Névoa distante | fendas paralelas que cortam a paisagem e não têm fundo visível; bordas nítidas (não erodem) |
| 3 | Parede e borda traseira | muros de basalto cinza com argolas grandes, várias arrancadas de dentro para fora |
| 4 | Chão de combate | lajotas cinza `L*` 22–32 com sulcos lineares antigos, todos na mesma direção |
| 5 | Objetos | monólitos (3 px), elos soltos (1,5 px, flanco) |
| 8 | Primeiro plano | corrente pendurada desfocada num canto superior |

**Partículas:** **poeira parada em pontos fixos do ar** (não cai, não flutua: fica); ela
se desloca só quando um corpo passa por ela, e volta ao lugar. Estilhaço de pedra e
faísca branco-dourada quando um monólito é atingido.

---

## 5. Música e ambiência

- **Ambiente:** arrastar distante de ferro sobre pedra; eco seco e curto (pátio aberto,
  não fosso).
- **Combate:** bigornas surdas e sopros graves, 112 BPM.
- **Investida (qualquer inimigo):** arrastar de elos que cresce no preparo; é o aviso
  sonoro (acessibilidade).
- **Impacto em monólito:** estrondo grave + tilintar longo de pedra rachando; na segunda
  carga, o tilintar corta seco.
- **Chefe:** Fase 2 sobe para 134 BPM.
- **Pós-chefe:** silêncio de ferro; a poeira volta a cair pela primeira vez no reino
  (o tempo destrava ali).

---

## 6. Eventos e segredos

| # | Nome [PROPOSTA] | Tipo | Onde | Regra | Recompensa |
|---|---|---|---|---|---|
| 1 | **Monólito Cansado** | evento | `atrio` ou `emboscada` (fluxo `sala`) | um dos monólitos já começa rachado (1 carga) | ensina que a carga acaba |
| 2 | **Sulcos Antigos** | narrativa tática | `elite_guarda` | os sulcos do chão mostram a linha preferida da Carcaça; um monólito está nela | o jogador que lê o chão ganha o primeiro `exposto` |
| 3 | **Argola Arrancada** | segredo | `santuario_cura` | uma argola caída no flanco; interagir mostra que ela foi arrancada de dentro do monólito | registro de Codex "De dentro para fora" |
| 4 | **Entre Dois Monólitos** | segredo | `combate_denso` | se os dois monólitos da sala forem quebrados por investidas inimigas, um nicho atrás deles se abre com um baú | baú (efeito: OQ 16 das Câmaras) + registro de Bestiário |
| 5 | **Eco das Fendas** | monólito de eco | `atrio`, `santuario_cura`, `altar_preco` | os 3 ecos do reino | registro de Codex |

- **Pilar(es): Rejogabilidade, Profundidade — Evidência de conclusão:** segredo 4 aberto
  por ≥ 1 de 3 jogadores sem dica; evento 1 presente em ≈ 50% de 20 seeds.

---

## 7. Layout e pacing

| Sala | Vestimenta do reino [PROPOSTA] | Monólitos / faixas | Intensidade | Tempo-alvo |
|---|---|---|---|---|
| 0 `atrio` | pátio com um monólito alto ao centro-alto | 1 / 1 | 2 | 10–25 s |
| 1 `emboscada` | corredor entre muros de argolas | 2 / 1 | 3 | 15–35 s |
| 1 `santuario_cura` | canto de pátio com poeira parada; Argola Arrancada | 0 / 0 | 0–1 | 5–20 s |
| 2 `combate_denso` | pátio largo; Entre Dois Monólitos | 2 / 2 | 4 | 25–60 s |
| 2 `altar_preco` | monólito quebrado servindo de base | 0 / 0 | 0–1 | 5–20 s |
| 3 `elite_guarda` | Sulcos Antigos | 2 / 2 | 4 | 30–60 s |
| 4 `camara_chefe` | Pátio dos Monolitos | 4 / 3 | 5 | 60–150 s (código: 255–315 s) |

**Flow:** monólitos sempre entre o ponto de nascimento dos inimigos e o jogador recém-
entrado, para que a primeira investida da sala possa bater em um. Faixas de correntes
horizontais (perpendiculares à linha entrada → portas): o jogador as cruza, nunca anda
nelas por acaso.

```
5 |                                   ######
4 |                 ####   #####      ######
3 |        ####     ####   #####      ######
2 | ####   ####     ####   #####      ######
  +--------------------------------------------
    átrio  embosc.  denso  elite      chefe  -> portal (reino 8)
```

**Tempo estimado do reino:** 3–5 min sem o chefe; 4,5–7,5 min com ele.

---

## 8. Narrativa ambiental (Lore Freeze)

**Mostra:** monólitos erguidos com esforço visível (pedras mal encaixadas, calços);
argolas arrancadas de dentro para fora; sulcos de dezenas de investidas na mesma direção,
anteriores à chegada do Iniciado; poeira que não cai.

**Proibido aqui:**
- nada de prisão, carcereiro, cela, jaula, império, tirano ou "Fosso-Prisão Imperial";
- os monólitos **não são Selos** e não "selaram" nada com sucesso: seguraram uma criatura
  por um tempo, e ela saiu (Inviolável VII intocado);
- nenhum autor: quem ergueu foi "sobreviventes sem nome" da Era da Ruína Imediata;
  nenhuma Doutrina, emblema ou texto;
- os monólitos seguraram **uma criatura, não o Colapso**.

**Linha de cânone:** *Fendas Cinzentas — Terras Cicatrizadas — fendas que não erodem ao
redor de monolitos que sobreviventes anônimos ergueram para conter uma criatura.*
`Canon level: Under Review`. **Resposta verdadeira (interna):** a criatura cresceu com o
tempo parado do lugar; os monólitos a seguraram enquanto a poeira não caía. Ela partiu as
correntes uma a uma, sempre na mesma direção, até a última. O Quebra-Grilhões não guarda
nada: ficou porque o lugar ainda o reconhece.

---

## 9. Dados (`RegionDef`)

| Campo | Valor | Fonte |
|---|---|---|
| `id` | `fendas_cinzentas` | Conteúdo R2-A |
| `ordem` / `tier` / `d` / `a` | 7 / 3 / 5 / 0 | Run R10-A |
| `conexoes` | [~~`terras_baldias_subterraneas`~~ `garganta_da_beira`] (emenda Alpha, 2026-11-24, decisão 6) | Run R10-A |
| `hp_mult` / `dmg_mult` | 4,03 / 1,95 | Run F4-A (código 3,90 / 1,92) |
| `fragmentos_chefe` | ~~2~~ **1** | ~~Run F2-A~~ Economia F3-A (corrigido em 2026-11-29) |
| `comuns` | `flagelado_de_ferro`, `arremessador_de_elo`, ~~`mastim_grilhoes`~~ `lacraia_de_elos` (emenda Alpha, 2026-11-24) | §2 |
| `guarda` | `carcereiro_acorrentado` | §2 |
| `chefe` / `arena_chefe` | `tirano_quebra_grilhoes` / `arena_fendas_cinzentas` | §3 |
| `mecanicas` | `terreno_dificil_correntes` (contínua, em todas as salas), `monolito_segura_investida` (contínua) [PROPOSTA; substitui `ressonancia_monolito_atordoamento`] | §1 |
| `camera_zoom_sala` | 1,00 | Câmera R13-A |
| `arena_escala` | 1,00 | Câmaras F7-A |
| `paleta` | `paleta_fendas` (fundo `#0E0F14`, chão `#232630`, acento `#9CA3AF`, borda `#424756`, névoa `#8E8A84`) | código + §4 |
| `props` | elo solto, argola caída, calço de pedra | Câmaras R5b-A |
| `posicao_arvore` | (0,32; 0,17) | código |
| chaves | `REGION_FENDAS_CINZENTAS_NAME/SUBTITLE/HINT`; subtítulo **"Pátio dos Monolitos"** (proposta de nomes §1) | Conteúdo R7-A |

**Tuning knobs [PROPOSTA]:**

| Knob | Inicial | Faixa | Efeito / risco |
|---|---|---|---|
| `mult_vel_correntes` | 0,78 | 0,65–0,90 | < 0,65: sala vira lama |
| `faixas_por_sala` | 1–2 | 0–3 | > 3: ocupa o miolo do chão |
| `monolitos_por_sala` | 1–2 | 1–3 | > 3: sala vira labirinto |
| `cargas_monolito` | 2 | 1–3 | 3+: o reino fica fácil |
| `exposto_monolito_s` | 1,0 | 0,6–1,5 | > 1,5: igual ao chefe, perde hierarquia |
| `tensao_correntes_s` / mult | 3,0 / 0,60 | 2–5 / 0,50–0,78 | — |
| `sulco_s` | 8,0 | 5–12 | — |

### 9.1 Fórmulas (emenda Alpha, 2026-11-24)

Regras numéricas que este GDD já define, juntas num lugar. Passo = 1/60 s.

**F-R7-1. Correntes.** `vel_final = vel × mult_vel_correntes` (0,78) para quem anda na
faixa; dash e inimigo em `Execucao` de investida: × 1,00. Exemplo: 380 px/s → 296 px/s
(AC-R7-03). Faixa tensionada ou sulco: `vel × min(mults)` = × 0,60, sem empilhar.

**F-R7-2. Monólito segura o golpe.** Comum: `exposto = exposto_monolito_s × 60` = 60
passos; `dano_recebido = round(dano × mult_exposto)` (1,25); `cargas = cargas − 1`;
`cargas = 0` → escombro sem colisão. Chefe: 90 passos, × 1,25, recarga 720 passos
(Chefes R13-A.6).

**F-R7-3. Sulco.** Investida do chefe que bate na parede: faixa temporária por
`sulco_s × 60` = 480 passos.

**F-R7-4. Orçamento de onda.** Câmaras F1-A com `d` 5, `t` 3 (tabela do §2):
`orcamento = (3 + 0,9 × p + 2,5) × k_modelo`. Exemplo: `combate_denso`, `p` 6 →
`(3 + 5,4 + 2,5) × 1,30 = 14,17`.

**F-R7-5. Vida do chefe.** `vida_chefe = round(700 × vida_rel × hp_mult(7))` =
`round(700 × 1,00 × 4,03)` = **2 821** (decisão 1).

**F-R7-6. Fragmento do chefe.** `frag_chefe = base_chefe` = **1** (corrigido em 2026-11-29) (Economia
F3-A, citada pela Run).

---

## Edge Cases

- **Investida que encosta em dois monólitos no mesmo passo:** só o primeiro na direção
  do movimento perde carga.
- **Investida contra monólito já quebrado:** escombro sem colisão; a investida segue.
- **Inimigo exposto empurrado:** o exposto continua; o empurrão segue as regras normais.
- **Jogador atrás de um monólito durante uma investida em linha:** o monólito para a
  investida antes do jogador; o retângulo do telégrafo continua mostrando o alcance total
  (o telégrafo não "sabe" do monólito; ele promete o máximo — P3).
- **Elo que Puxa sem o contrato `puxar`:** só dano; o padrão não some.
- **Faixa tensionada e sulco sobrepostos:** vale o menor multiplicador (0,60), sem empilhar.
- **Chefe em `TransicaoFase` encostado num monólito:** sem `exposto`, sem perda de carga.
- **Monólito na margem de segurança:** o pilar sorteado já respeita `margem_seguranca_px`;
  na arena, WV13 é erro.

## Dependencies

| Sistema | Direção | O quê |
|---|---|---|
| `chefes.md` | depende / pede | R5-A, R7-A, R13-A (AC-CH-33); **pede** retirar o evento periódico de 5,0 s |
| `camaras-e-ondas.md` | pede | tipo de pilar `monolito` com cargas (R5-A) e faixas no fluxo `sala` |
| `ia-de-inimigos-e-elites.md` | pede | estado `exposto` de comum ao bater em monólito; padrões 2 e 3 (§2) |
| `combate` | pede / [a confirmar] | `puxar` no jogador (Elo que Puxa) |
| `conteudo-orientado-a-dados.md` | pede | id `monolito_segura_investida`; obstáculo com `cargas` |
| `run-e-regioes.md` | depende | `d`, `t`, multiplicadores |
| `camaras-e-ondas.md` OQ 16 | depende | efeito do baú (segredo 4) |
| narrativa / Bestiário | pede | "Carcereiro" → Carcaça; sem prisão |

## Acceptance Criteria

- **AC-R7-01:** **GIVEN** ~~um Mastim~~ uma Lacraia de Elos (emenda fauna exclusiva, 2026-11-24) em investida rumo a um monólito com 2 cargas,
  **WHEN** encosta, **THEN** para no passo, fica 60 passos exposto e o monólito fica com 1.
- **AC-R7-02:** **GIVEN** o monólito com 1 carga, **WHEN** outra investida bate, **THEN**
  ele quebra e perde a colisão até o fim da sala.
- **AC-R7-03:** **GIVEN** o jogador andando a 380 px/s numa faixa, **WHEN** anda, **THEN**
  a velocidade é 296 px/s; em dash, a velocidade do dash não muda.
- **AC-R7-04:** **GIVEN** um inimigo em `Execucao` de investida sobre uma faixa, **WHEN**
  passa por ela, **THEN** não desacelera.
- **AC-R7-05:** **GIVEN** o Quebra-Grilhões em investida, **WHEN** bate num monólito,
  **THEN** fica exposto 90 passos e não tem outro exposto por 720 passos (AC-CH-33).
- **AC-R7-06:** **GIVEN** a investida do chefe sem monólito na linha, **WHEN** bate na
  parede, **THEN** surge uma faixa temporária na linha por 480 passos.
- **AC-R7-07:** **GIVEN** a catalogação, **WHEN** valida, **THEN** WV12, IA9, IA10, CH1 e
  CH10 com 0 erros para o reino 7.
- **AC-R7-08 (visual):** captura de cada sala, dos 3 estados do monólito e da poeira parada.
- **AC-R7-09 (Lore):** texto exibido sem "Tirano", "Carcereiro", "Prisão", "Soberana".
- **AC-R7-10 (§2; emenda Alpha, 2026-11-24):** **GIVEN** uma Lacraia de Elos com o
  jogador a 120 px **atrás** dela, **WHEN** escolhe o padrão, **THEN** usa o Rabo de Argola
  (setor 160°, r 140, preparo 36 passos); com o jogador à frente, nunca o usa. Nenhum par de
  padrões da Lacraia é igual ao do Rastejador de Espinho.

## Open Questions

1. Arena 3500 × 1840 acima do limite da Cena (2880 × 1620): cortar ou abrir o limite
   (mesma questão dos reinos 5 e 8).
2. A investida dupla da Fase 2 (código) é o momento mais forte da luta: abrir exceção na
   R7-A para uma `variante_f2` de "repetir investida se não bater em monólito"?
3. `puxar` no jogador: o Combate aceita?
4. Vida do chefe: 2 821 (F8-A) contra 6 400 (código), e `run-e-regioes.md` F4-A diz que
   chefes não multiplicam pelo reino enquanto `chefes.md` F8-A multiplica: conflito entre
   GDDs a resolver no `/balance-check`. **Fechada (emenda Alpha, 2026-11-24, decisão 1):**
   o chefe multiplica pela `hp_mult` da Run F4-A; **2 821**. O 6 400 do código vira ajuste
   de dados.
