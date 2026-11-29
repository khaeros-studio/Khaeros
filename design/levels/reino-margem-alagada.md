# Reino 4 — Margem Alagada

> **Status**: Designed
> **Author**: level-designer (subagente) — 2026-11-23
> **Last Updated**: 2026-11-23 (criação; marco A2; segue o modelo de `reino-limiar-da-beira.md`) · 2026-11-24 (emenda Alpha: id `margem_alagada`; Casco de Lodo sem atordoamento no marco; Vida do chefe fechada pela decisão 1)
> **Tipo**: GDD de reino (`design/levels/reino-<id>.md`, proposta Alpha §9.3)
> **Id de dado**: ~~`costa_abissal` (id novo proposto `margem_alagada`)~~ `margem_alagada` (emenda Alpha, 2026-11-24; o id do código vira migração na story-015) · **Ordem**: 4 · **Profundidade**: 5 · `d` 3 · `t` 2 · `a` −1 (ramo seguro) · **Filhos**: 6
> **Canon level das invenções**: Under Review. Toda invenção deste documento é **[PROPOSTA]**, inclusive o nome da zona (aprovado pelo usuário, registro no cânone pendente). "Reino" só na interface; no texto do mundo, **zona**. **Não é mar.**
> **Fontes**: `proposta-alpha.md` §9.3; `design/narrative/proposta-nomes-9-reinos.md` §1–§5, §7; `design/levels/novos-bosses-e-mapas.md` Mapa 2; `chefes.md` R4-A, R5-A, R7-A, R9-A, R11-A, R13-A, F7-A, F8-A, AC-CH-32; `camaras-e-ondas.md` F1-A, F5-A; `run-e-regioes.md` R3-A, R10-A, F2-A, F4-A; `art-bible.md` §4.4, §4.5, §6.3–§6.5; `design/art/asset-specs/mapa-renomeacao-canonica.md` §4.2; `reino-limiar-da-beira.md` (modelo); cânone COMPILADO Nº 017 §2.3 (Zonas de Beira).
> **Código lido (só leitura)**: `bioma_fauna.gd:5-151`, `catalogo_mapas_bosses.gd:469-780`, `arvore_dos_reinos.gd:114-131`, `padroes_de_chefe.gd:258-279`.

**Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada das 7 salas e da arena (maré baixa e alta) em `production/qa/evidence/`; playtest com veredito (≥ 3 jogadores; ≥ 2 de 3 dizem que a água sobe "no pulso" e trocam de chão antes da maré alta sem tutorial); revisão do CD; Lore Freeze OK (§10); testes gdUnit de AC-MA-01 a AC-MA-10 verdes; AC-MA-11 a AC-MA-13 aprovados.

---

## 1. Summary

A **Margem Alagada** é o ramo seguro da segunda escolha. Uma baixada **interior** alagada sobre um rasgo ativo: a água sobe e desce no **pulso do Fluxo**, não da lua. A regra própria é a **Maré Errante** [PROPOSTA]: cada sala tem baixios que inundam num ciclo fixo e anunciado; na água, todos andam mais devagar, e a Água-Viva do Pulso conduz a descarga por ela, ferindo também os inimigos. A fauna é toda nova [PROPOSTA] (Afogado da Margem, Água-Viva do Pulso, Eremita de Lodo e o guarda Casco de Lodo). O chefe é a **Serpente da Maré Errante**, um corpo segmentado que emerge e afunda no ritmo do pulso e fica exposta quando bate num marco de pedra.

> **Quick reference** — Camadas: 5 · Salas visitadas: 5 de 7 · Tempo: 3–5 min · Intensidade: 2 → 5 · Regra: `mare_errante` · Chefe: `chefe_reino_4` (não pactuável)

## 2. Overview

Depois da Fornalha, o jogador escolhe a Margem (mais branda: `hp_mult` 2,40, `dmg_mult` 1,51) ou as Escarpas (mais duras). A Margem ensina **ler o chão no tempo**: o mesmo lugar é seguro agora e lento daqui a 14 s. As salas têm chão firme (lajes, passarelas de pedra) e baixios. O jogador aprende a puxar a luta para o firme antes da maré alta, ou a puxar inimigos para a água e usar a Água-Viva contra eles. A elite (Casco de Lodo) ensina o ponto fraco do chefe: avanço que para num marco de pedra. Paga `frag_chefe` = 2 (Run F2-A).

**Confirmado pela inspeção do código:** índice 4 em `arvore_dos_reinos.gd` ("Costa Abissal", "Cais da Água Negra", rank "A+", conexão `[6]`); comuns `afogado_da_mare`, `medusa_abissal`, `eremita_cracas`, guarda `colosso_de_craca`; arena completa em `catalogo_mapas_bosses.gd` (píeres, recifes, 3 quebra-mares de farol, maré e correnteza). A R13-A do `chefes.md` já registra a mecânica (`ciclo_mare_alta_tempestade`, `correnteza_agua_profunda`), o padrão de arena (0) e o ponto fraco (avanço no marco).

**Proposta deste GDD:** a regra nas salas (§3), nomes e 2º padrão da fauna (§4), nomes exibidos, ciclo e arena sem mar (§5), paleta (§6), eventos (§8) e o `RegionDef` (§11).

## 3. Identidade e regra mecânica própria

### 3.1 Identidade

- **Emoção-alvo:** inquietação líquida; o chão em que você confia agora não vai durar.
- **Uma frase:** *a água obedece ao Fluxo, não à lua.*
- **Âncora canônica:** Zonas de Beira (Nº 017 §2.3): "som que chega antes da imagem que o causou", "luz que se comporta como se estivesse sendo testada". *Margem* = *beira*.
- **O que só existe aqui:** o mapa muda sozinho, num ritmo que se aprende.

### 3.2 Diferença para os outros reinos

O Veio também tem relógio, mas o relógio do Veio **dispara um golpe** numa linha. O da Margem **muda o terreno** inteiro por um período. Um é evento; o outro é estado.

### 3.3 Regra: **Maré Errante** [PROPOSTA] (id de mecânica `mare_errante`)

**R-MA1. Baixios.** Cada sala de combate tem baixios (`fracao_baixio`, 30–45% do chão), desenhados no layout, e chão firme no resto. A entrada e as portas ficam sempre no firme.

**R-MA2. Ciclo.** Um relógio de sala começa na 1ª onda, em `Baixa`, e roda: `Baixa` (`mare_baixa_s`) → `Aviso` (`mare_aviso_s`) → `Alta` (`mare_alta_s`) → `Vazante` (`mare_vazante_s`). Determinístico, sem RNG.

**R-MA3. Aviso.** Em `Aviso`, uma espuma pálida avança pela borda dos baixios, de fora para dentro, durante todo o aviso (≥ 0,6 s; 3,0 s de partida). O **som da água chega 0,5 s antes** da espuma (o cânone: som antes da imagem); a informação visual sozinha basta.

**R-MA4. Água.** Em `Alta`, os baixios viram água: corpos andam a `fator_agua` da velocidade, e o jogador tem a recarga da esquiva × `fator_esquiva_agua`. O Afogado da Margem ignora a lentidão (habitat) e anda × 1,20.

**R-MA5. Condução.** Na `Alta`, a **Descarga** da Água-Viva do Pulso (§4.2) atinge todo corpo na mesma água contígua: jogador e Maldição aliada com o dano normal; outros inimigos com `dano × mult_conducao_fauna`. Fora da água, a descarga é só o anel normal.

**R-MA6. Estados.**

| Estado | Entra quando | Sai para |
|---|---|---|
| `Baixa` | 1ª onda; fim de `Vazante` | `Aviso` após `mare_baixa_s` |
| `Aviso` | fim de `Baixa` | `Alta` após `mare_aviso_s` |
| `Alta` | fim de `Aviso` | `Vazante` após `mare_alta_s` |
| `Vazante` | fim de `Alta` (lentidão some no 1º passo) | `Baixa` após `mare_vazante_s` |
| `Parada` | `camara_limpa` | — (a água recua e fica baixa) |

**Por que esta regra** (pilares):
- **Profundidade:** posicionar no tempo (luta no firme antes da `Alta`) e usar a água como arma (Água-Viva + inimigos na água). Lâmina sente a lentidão; Ressonância tem conforto à distância, mas atiradores também.
- **Identidade:** maré do Fluxo, não do mar; responde ao risco de Lore Freeze sem perder a mecânica que o código já tem.
- **Ensino:** no `atrio` (1 onda), a 1ª `Alta` chega a 17 s: com sorte o jogador já limpou a sala, e a água sobe sem perigo. Na `emboscada` (3 ondas) ela pesa.

## 4. Fauna e encontros

### 4.1 Espécies

| Espécie (id proposto · id atual) | Tipo | Patamar | Custo | Papel |
|---|---|---|---|---|
| **Afogado da Margem** (`afogado_da_margem` · `afogado_da_mare`) | [PROPOSTA] | 1 | 1,0 | vestígio de quem tentou atravessar; corpo a corpo, rápido na água |
| **Água-Viva do Pulso** (`agua_viva_do_pulso` · `medusa_abissal`) | [PROPOSTA] | 2 | 1,5 | translúcida, pulsa com o Fluxo; conduz pela água |
| **Eremita de Lodo** (`eremita_de_lodo` · `eremita_cracas`) | [PROPOSTA] | 2 | 2,0 | carapaça de lodo endurecido; lenta e resistente |
| ★ **Casco de Lodo** (`casco_de_lodo` · `colosso_de_craca`) | [PROPOSTA] | 3 | guarda | massa blindada; ensina o marco de pedra |

### 4.2 Padrões (≥ 2 por espécie)

| Espécie | Padrão 1 (código) | Padrão 2 [PROPOSTA] |
|---|---|---|
| Afogado da Margem | `strike`, preparo 0,66 s | **Agarrão**: retângulo curto (60 × 140 px), preparo 0,60 s, puxa 60 px |
| Água-Viva do Pulso | `eco_duplo`, preparo 0,66 s | **Descarga**: anel de 0–150 px, preparo 0,80 s; na `Alta`, conduz pela água (R-MA5) |
| Eremita de Lodo | `quake`, preparo 0,66 s | **Fechar e Rolar**: fecha a carapaça (dano frontal × 0,5 por 1,2 s) e rola em `lunge` de 220 px, preparo 0,70 s |
| Casco de Lodo ★ | `quake`, preparo 0,82 s | **Arrasto de Lodo**: investida em linha (90 × 520 px), preparo 0,85 s; ~~se bate num marco de pedra, fica atordoado 1,2 s~~ (emenda Alpha, 2026-11-24) a investida **para** no marco de pedra: quem está atrás do marco não é atingido e o marco solta uma onda de lodo curta para os lados (sem dano). Sem atordoamento: o Casco faz a recuperação normal. O marco ensina **cobertura**, não punição do guarda |

### 4.3 Matriz de ondas por orçamento (Câmaras F1-A, `d` 3, `t` 2)

| Sala | `p` | Orçamento/onda | Ondas | Exemplo (custo) | Baixios |
|---|---|---|---|---|---|
| `atrio` | 0 | 4,50 | 1 | 3 Afogados + 1 Água-Viva (4,5) | 30% |
| `emboscada` | 2 | 4,73 | 3 | 3 Afogados + 1 Água-Viva (4,5); 1 Eremita + 1 Água-Viva + 1 Afogado (4,5); 4 Afogados (4,0) | 40% |
| `combate_denso` | 4 | 10,53 | 2 | 3 Afogados + 2 Águas-Vivas + 2 Eremitas (10,0; 7 corpos) | 45% |
| `elite_guarda` | 6 | 7,92 / guarda + 4,95 | 3 | ondas 1–2: 2 Afogados + 2 Águas-Vivas + 1 Eremita (7,0); última: Casco + 2 Águas-Vivas + 1 Afogado (4,0) | 35%, com 2 marcos de pedra |

Vida = `vida_base × 2,40 × (1 + 0,05 p)`. Exemplo: Eremita (58) no `combate_denso`: `round(58 × 2,40 × 1,20) = 167`.

**Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** Auditado contra os 9 reinos: Afogado da Margem, Água-Viva do Pulso, Eremita de Lodo e Casco de Lodo aparecem só aqui. Sem mudança. Cuidado de arte: o Afogado é resto humano e não pode usar a gramática dos Ecos (capuz vazio, metade inferior em fiapos, Art Bible §3.2), para não ler como variação do Eco Perdido do Limiar; o corpo é preso ao lodo, com pés e peso.

## 5. Chefe — **Serpente da Maré Errante** (`chefe_reino_4`)

- **O que é [PROPOSTA]:** Anomalia segmentada que emerge e afunda no ritmo do pulso da Margem (nomes §5). Patamar 4 — Chefe de Zona. Corpo modular (cabeça, segmentos, sombra submersa; doc de mapas, padrão global 3). Id do código `leviata_mare_morta` até a troca de ids.
- **Vida:** `round(700 × 1,00 × 2,40) = 1 680` (F8-A). Código: 2 400; doc de mapas: 3 600. ~~Depende da OQ-LB6.~~ Fechado: **1 680** (decisão 1, emenda Alpha, 2026-11-24).
- **Dano** (F7-A, `dmg_mult` 1,51): 29 / 25 / 27 / 28; projétil 18. CH9 no tier 2 (Vida de referência 100): `ceil(100 / 29) = 4` golpes, ok.
- **Ciclo fixo 0 → 1 → 2 → 3** (R4-A; padrões da R5-A, nomes exibidos novos):

| # | id | Nome exibido [PROPOSTA] | Forma | `exec` | Preparo | Recarga | `dano_mult` | proj F1→F2 | Leitura e punição |
|---|---|---|---|---|---|---|---|---|---|
| 0 | `investida_quebra_mare` | Investida Errante | retângulo | `investida_linha` | 0,82 s | 1,30 s | 1,20 | 3→5 | **padrão de arena**; atrair contra um marco = **ponto fraco** |
| 1 | `ruptura_pressao` | Jato de Pressão | setor | `leque_proj` | 0,62 s | 1,15 s | 1,05 | 5→7 | abrigo atrás de um marco |
| 2 | `rugido_abissal` | Rugido da Baixada | anel | `pulso_sismico` | 0,72 s | 1,25 s | 1,10 | 8→12 | colar ou afastar; empurra para a água |
| 3 | `vaga_mare_negra` | Vaga Errante | círculo | `onda_terreno` | 0,70 s | 1,25 s | 1,15 | 8→10 | sair do círculo para o firme |

- **Fase 2** (`limiares_fase` [0,50]): transição de 30 passos; recargas × 0,60; andar × 1,15; `variante_f2` na quantidade de projéteis; ciclo de maré × 0,75. Preparo não encurta.
- **Mecânica de arena** (tabela da R13-A; ids do código, nomes exibidos novos):
  - `ciclo_mare_alta_tempestade` → exibido "maré alta". **Proposta de ciclo da arena:** `Baixa` 18 s → `Aviso` 4 s → `Alta` 14 s → `Vazante` 4 s = 40 s (Fase 2: 30 s). O código registra `intervalo` 10,0 s (OQ-MA2).
  - `correnteza_agua_profunda` (7,0 s): na água profunda, faixas de espuma telegrafam 0,80 s e empurram 120 px na direção da faixa (rotação fixa de 4 direções).
  - Eventos periódicos esperam a `Recuperacao` do chefe (R13-A.2; AC-CH-32).
  - **Padrão de arena — 0:** na `Alta`, o percurso da Investida Errante cresce 20%.
  - **Ponto fraco:** a investida bate num **marco de pedra** → `exposto` 1,5 s, dano × 1,25, recarga 12 s.
- **`ArenaDef margem_arena`** (código como partida, com troca de vocabulário): 3400 × 1920, zoom 0,92; passarelas de pedra (ex-píeres) ao sul, oeste e leste, sempre secas; 2 lajes altas (ex-recifes) ao norte; 3 baixios inundáveis (ex-bancos de areia); 3 **marcos de pedra** (ex-quebra-mares de farol); água profunda ao norte e no fundo.

```text
      0        850       1700      2550      3400
   0  +--------------------[PORTAL]--------------------+
 380  | ~ ~ ~ água profunda ~ ~ SERPENTE 1700,380 ~ ~ ~ ~|
 560  |  (laje alta NO 880,560)        (laje alta NE 2520,560)
 680  |                  [M3 marco 1700,680]              |
1020  |   (baixio O)       (baixio C 1700,1060)   (baixio L)|
1340  | ==pass. O==  [M1 1160,1340]   [M2 2240,1340]  ==pass. L==
1670  |            ======= passarela sul =======          |
1690  |                   P = 1700,1690                   |
1920  +---------------------------------------------------+
  [Mn] marco de pedra r 58-64 (para a investida)   == passarela sempre seca
```

- **Desfecho:** Morto. **Pactuável: não** (opção B da R9-A, recomendada).
- **Espólios** (R11-A): `fragmentos` = `frag_chefe` 1 (corrigido em 2026-11-29); `registro` "Serpente da Maré Errante". Núcleo Abissal e Escama de Ruína saem (sem consumidor e com vocabulário de mar).

## 6. Atmosfera e camadas

**Paleta [PROPOSTA, para o art-director]** (a Art Bible §4.4 não tem linha para a Margem):

| Elemento | Valor | Nota |
|---|---|---|
| Matiz (névoa/ar) | azul-ardósia `#4A5B66` | baixada, não oceano |
| Luz-chave | difusa e rasante `#9FB3BF`, que muda de brilho **em degraus** no pulso (luz "testada", Nº 017 §2.3), nunca em piscada rápida | fotossensibilidade: degraus ≥ 2 s |
| Sombra | `#0A1218` | — |
| Água | L* 18–30, escura, reflexo chapado | sempre abaixo do chão firme em valor |
| Acentos | ciano do código `#38BDF8` → dessaturar para `#5E8EA6` (pedido) | o ciano saturado disputa com o telégrafo |

| Camada | Conteúdo |
|---|---|
| Fundo / teto de névoa | 2 faixas ardósia; horizonte **fechado** pela névoa (nada de mar aberto, nada de "centro") |
| Névoa distante | marcos de pedra antigos em fila, meio submersos |
| Parede e borda | margens de lodo, juncos petrificados, passarelas quebradas |
| Chão | firme: pedra úmida (L* 28–38); baixio: lodo (L* 22–28); textura só nas bordas |
| Objetos | marcos de pedra (3 px, bloqueiam), troncos alagados |
| Primeiro plano | juncos em mancha de tinta, ≤ 15% |
| Partículas | gotas que sobem da água no pulso (gravidade que hesita); espuma pálida no `Aviso` |
| Luz | degraus de brilho no pulso; nenhuma luz de farol |

Implementação com o technical-artist; nenhuma API citada. Água com reflexo: orçamento **NOT ASSESSED**.

## 7. Música e ambiência

| Momento | Música / som [PROPOSTA] | Gancho de jogo |
|---|---|---|
| Entrada da zona | água parada; um pulso grave e lento | `reino_entrou(4)` |
| Combate (int. 2–3) | 70 BPM, percussão abafada como sob a água; harmonia que sobe com a maré | `Baixa` |
| Aviso | o som da água subindo começa **0,5 s antes** da espuma | R-MA3 |
| Maré alta | tudo ganha passa-baixa leve; graves crescem | `Alta` |
| Descarga conduzida | estalo elétrico que corre pela água | R-MA5 |
| Chefe | submersão: corte passa-baixa (450 Hz) enquanto a sombra desliza; emersão: o som chega antes da cabeça | `camara_chefe` |
| Ponto fraco | pedra rachando + exalação longa da Serpente | `exposto` |
| Câmara limpa | a água recua; o pulso fica | `Parada` |

Todo cue tem par visual (espuma, sombra submersa).

## 8. Eventos e segredos (≥ 3 tipos)

Pedido ao sistema 45 (sem GDD).

| # | Tipo | Sala | O que acontece | Risco / recompensa | Âncora canônica |
|---|---|---|---|---|---|
| E1 | Segredo cronometrado | `combate_denso` ou `atrio` | **Vazante Funda**: numa sala limpa, a última vazante desce mais e abre por 8 s uma passagem num baixio | urna com Fragmentos; se a água voltar, o jogador sai empurrado sem dano | pulso do Fluxo (nomes §1) |
| E2 | Escolha | `atrio` | **Afogado Parado**: um Afogado que não ataca, olhando para um ponto. Deixá-lo vivo e seguir o olhar revela um nicho; matá-lo dá 1 Fragmento | um ou outro | Afogado como vestígio (nomes §5) |
| E3 | Descoberta de lore | qualquer sala | **Marcos de Travessia**: marcos de pedra sem texto de quem tentou atravessar; tocar 3 na mesma run | registro "Marcos de Travessia" | píeres e faróis viram marcos (nomes §1) |
| S1 | Segredo de movimento | `emboscada` | deixar a correnteza levar o jogador, sem esquivar, até uma laje alta escondida | urna + registro | física que hesita (Nº 017 §2.3) |
| E4 | Variante pacífica | `santuario_cura` | **Laje Seca**: o único lugar que a água nunca alcança; a névoa para na borda | identidade | Santuário (Art Bible §2.4) |

## 9. Layout e pacing

### 9.1 Grafo (Run R3-A, fixo)

`atrio` → (`emboscada` | `santuario_cura`) → (`combate_denso` | `altar_preco`) → `elite_guarda` → `camara_chefe` → portal para 6.

### 9.2 Leitura espacial por sala

| Modelo | Nome de sala [PROPOSTA] | Vestimenta | Baixios / firme |
|---|---|---|---|
| `atrio` | Passarela da Chegada | passarela larga ao sul, baixio ao norte | 30% |
| `emboscada` | Juncal | juncos na borda; ilhas de firme espalhadas | 40% |
| `santuario_cura` | Laje Seca | ilha de pedra, braseiro único | 0% |
| `combate_denso` | Baixada Larga | 2 ilhas de firme ligadas por passarela | 45% |
| `altar_preco` | Marco Alto | anel de marcos | 0% |
| `elite_guarda` | Fila de Marcos | 2 marcos no eixo do Casco | 35% |
| `camara_chefe` | Margem da Serpente | §5 | arena |

### 9.3 Gráfico de intensidade (Câmaras F5-A)

```text
5 |                          #
4 |       ##     ###   ###   #
3 |       ##     ###   ###   #
2 |  ##   ##     ###   ###   #
1 |  ##   ##(0)  ###(0)###   #
  +-----------------------------
    atrio emb/san denso/alt elite chefe
```
Dentro de cada sala, a intensidade sobe um degrau na `Alta` e cai na `Vazante`: a maré é um mini-ciclo de tensão.

## 10. Narrativa ambiental e checagem do Lore Freeze

**Pode:** marcos de pedra em fila, sem texto; passarelas quebradas; juncos petrificados; troncos alagados; a Laje Seca com cuidado visível.
**Verdade oculta [PROPOSTA, para o narrative-director]:** gente tentou atravessar a baixada marcando o caminho com pedras; a água muda de ritmo e os marcos ficaram no meio do nada.
**Fala de entrada [PROPOSTA]:** "A água aqui obedece ao Fluxo. Ouça ela subir antes de ver."

| Risco | Onde está hoje | Resolução |
|---|---|---|
| mar, litoral, navios | código, doc de mapas | baixada **interior**; horizonte fechado; nenhuma geografia macro (World Bible §7) |
| "Costa Abissal", "Cais da Água Negra", "abissal" | código | Margem Alagada; nomes de sala do §9.2 |
| píer, farol, quebra-mar, bacias com "óleo da Academia" | código, doc de mapas | passarelas e marcos de pedra; sem Academia |
| "Leviatã da Maré Morta" | código | Serpente da Maré Errante |
| "Medusa", "cracas", "Colosso de Craca" | código | Água-Viva do Pulso, Eremita de Lodo, Casco de Lodo |
| "tempestade" como clima marinho | código (mecânica e passiva) | id mantido; texto exibido "maré alta" |
| Afogado como pessoa identificável | — | vestígio sem rosto nem pertence (Art Bible §6.5) |

**Veredito:** Lore Freeze OK com as trocas acima aplicadas.

## 11. Dados — `RegionDef margem_alagada` (emenda Alpha, 2026-11-24; era `costa_abissal`)

```
RegionDef margem_alagada               # decisão 6; era costa_abissal (migração na story-015)
  ordem              = 4                 # profundidade = 5
  tier               = 2
  d / a              = 3 / -1
  hp_mult / dmg_mult = 2.40 / 1.51       # Run F4-A (código: 2.40 / 1.48)
  fragmentos_chefe   = 1                 # era 2; Economia F3-A (corrigido em 2026-11-29)
  paleta             = &"margem"
  camera_zoom_sala   = 1.12
  posicao_arvore     = Vector2(0.22, 0.42)
  conexoes           = [&"observatorio_despedacado"]      # era santuario_partido (emenda Alpha, 2026-11-24)
  mecanicas          = [&"mare_errante"]              # arena: ciclo_mare_alta_tempestade, correnteza_agua_profunda
  arena_chefe        = &"margem_arena"
  chefe              = &"leviata_mare_morta"          # chefe_reino_4
  comuns             = [&"afogado_da_margem", &"agua_viva_do_pulso", &"eremita_de_lodo"]
  guarda             = &"casco_de_lodo"
  camadas            = 5
  arena_escala       = 1.00
  chaves             = REGION_MARGEM_NAME | REGION_MARGEM_SUBTITLE | REGION_MARGEM_HINT
```

**`MareTuning`** [PROPOSTA]:

| Campo | Inicial (sala / arena) | Faixa segura | O que quebra fora dela |
|---|---|---|---|
| `mare_baixa_s` | 14 / 18 | 8–24 | < 8: a sala vive alagada |
| `mare_aviso_s` | 3 / 4 | 2–5 | < 2: troca de chão impossível na sala grande |
| `mare_alta_s` | 9 / 14 | 6–16 | > 16: Lâmina presa na lentidão |
| `mare_vazante_s` | 4 / 4 | 2–6 | — |
| `fracao_baixio` | 0,30–0,45 | 0,20–0,50 | > 0,50: não há firme para todos |
| `fator_agua` | 0,75 | 0,60–0,90 | < 0,60: viola a sensação de controle |
| `fator_esquiva_agua` | 1,25 | 1,00–1,40 | > 1,40: esquiva some na `Alta` |
| `mult_conducao_fauna` | 2,0 | 1,0–3,0 | > 3: a Água-Viva limpa a sala pelo jogador |
| `empurrao_correnteza_px` | 120 | 80–180 | > 180: joga o jogador fora da passarela |

### 11.1 Fórmulas

**F-MA1. Ciclo.** `T_mare = baixa + aviso + alta + vazante` = 14 + 3 + 9 + 4 = **30 s** nas salas; 18 + 4 + 14 + 4 = **40 s** na arena; Fase 2 × 0,75 = **30 s**. Fração alagada do tempo nas salas: `(alta) / T` = 9/30 = **30%**.
**F-MA2. Descarga conduzida.** `dano_fauna = round(dano_descarga × mult_conducao_fauna)`. Água-Viva: dano base `9 + índice 4 = 13` × 1,51 = 19,6 → 20 no jogador; 40 nos inimigos.
**Exemplo:** um Afogado na sala densa (`round(42 × 2,40 × 1,20) = 121` de Vida) morre em 4 descargas conduzidas, ou em 1 descarga + golpes do jogador.

## 12. Edge Cases

- **Jogador na borda baixio/firme quando a água sobe:** vale o centro do corpo.
- **Descarga fora da `Alta`:** só o anel normal; nada de condução.
- **Duas águas separadas por firme:** a condução só corre na água contígua à Água-Viva.
- **`camara_limpa` na `Alta`:** a água recua em 1 s (`Parada`); a lentidão some no 1º passo.
- **Correnteza com o chefe em `Preparo`/`Execucao`:** espera a `Recuperacao` (AC-CH-32).
- **Investida bate num marco durante `TransicaoFase`:** sem `exposto` (R13-A.6).
- ~~**Casco de Lodo atordoado por marco e a Água-Viva descarrega:** sem regra especial; leva o dano conduzido se estiver na água.~~
- **Casco de Lodo parado num marco e a Água-Viva descarrega (emenda Alpha, 2026-11-24):** sem regra especial; leva o dano conduzido se estiver na água.
- **E1 com o jogador dentro da passagem quando a água volta:** empurrado ao firme mais próximo, sem dano.
- **Hitstop:** relógio da maré só anda em passos vivos.

## 13. Dependencies

| Sistema | Direção | O que este GDD usa / pede | Precisa citar este GDD? |
|---|---|---|---|
| `run-e-regioes.md` | upstream | `d`, `t`, `a`, filhos, multiplicadores, `frag_chefe` | sim |
| `camaras-e-ondas.md` | upstream | F1-A; **pede:** baixios e marcos como layout; relógio da maré na 1ª onda; `Parada` no `camara_limpa` | sim |
| `movimento-e-esquiva.md` | upstream | **pede:** `fator_agua` e `fator_esquiva_agua` como modificadores de terreno | sim |
| `chefes.md` | upstream | R13-A já tem a mecânica; **pede:** ciclo de 40 s em vez do intervalo de 10 s, nomes exibidos, Vida 1 680 | sim |
| `ia-de-inimigos-e-elites.md` | upstream | **pede:** padrão secundário; condução da Descarga; Afogado sem lentidão | sim |
| `conteudo-orientado-a-dados.md` | upstream | **pede:** id `mare_errante` e `MareTuning` | sim |
| Eventos e segredos (45) | downstream | E1–E4, S1 | sim (quando existir) |
| Art Bible / `mapa-renomeacao-canonica.md` §4.2 | upstream | arena sem mar, navio, píer nem farol (regerar) | sim (art-director) |
| Bestiário / códex | downstream | nomes e textos do §10 | sim (narrative-director) |

## 14. Acceptance Criteria

- **AC-MA-01 (R-MA2):** **GIVEN** uma sala com baixios, **WHEN** a 1ª onda nasce, **THEN** `Aviso` começa no passo 840, `Alta` no 1 020, `Vazante` no 1 560 e `Baixa` de novo no 1 800.
- **AC-MA-02 (R-MA4):** **GIVEN** a `Alta`, **WHEN** o jogador anda num baixio, **THEN** a velocidade é × 0,75 e a recarga da esquiva × 1,25; no 1º passo da `Vazante`, voltam ao normal.
- **AC-MA-03 (R-MA4):** **GIVEN** a `Alta`, **WHEN** um Afogado anda na água, **THEN** a velocidade é × 1,20.
- **AC-MA-04 (R-MA5):** **GIVEN** a `Alta`, uma Água-Viva e um Eremita na mesma água, **WHEN** a Descarga dispara, **THEN** o jogador na água perde 20 e o Eremita perde 40; um Afogado no firme não é atingido.
- **AC-MA-05 (Edge):** **GIVEN** a `Alta`, **WHEN** a sala emite `camara_limpa`, **THEN** a maré vai a `Parada` e a lentidão some no mesmo passo.
- **AC-MA-06 (§4, WV12):** **GIVEN** o `RegionDef` de fábrica, **WHEN** a validação roda, **THEN** custos 1,0 / 1,5 / 2,0, guarda exclusivo e 2 padrões por espécie.
- **AC-MA-07 (§5):** **GIVEN** `chefe_reino_4`, **WHEN** completa 8 padrões na Fase 1, **THEN** a ordem é 0,1,2,3,0,1,2,3, todos com preparo ≥ 0,62 s.
- **AC-MA-08 (§5):** **GIVEN** os dados de fábrica, **WHEN** o catálogo imprime, **THEN** Vida 1 680 e golpes 29/25/27/28.
- **AC-MA-09 (ponto fraco):** **GIVEN** a Investida Errante, **WHEN** bate num marco de pedra, **THEN** `exposto` 90 passos, dano × 1,25, sem novo `exposto` por 720 passos.
- **AC-MA-10 (padrão de arena):** **GIVEN** a arena na `Alta`, **WHEN** a Investida Errante executa, **THEN** o percurso é 20% maior que na `Baixa`, e o ciclo da arena dura 2 400 passos (1 800 na Fase 2).
- **AC-MA-11 (Visual, BLOCKING):** **GIVEN** o jogo rodando na Margem, **WHEN** se captura cada camada da §6 no `atrio` e na arena, em `Baixa` e em `Alta`, **THEN** as capturas ficam em `production/qa/evidence/`, o horizonte é fechado (sem mar), não há píer nem farol e o telégrafo se lê sobre a água.
- **AC-MA-12 (Playtest):** **GIVEN** 3 jogadores sem tutorial, **WHEN** terminam a Margem, **THEN** ≥ 2 trocam para o firme durante o `Aviso` e ≥ 1 usa a Descarga conduzida contra inimigos.
- **AC-MA-13 (Lore Freeze):** **GIVEN** os textos da zona, **WHEN** se busca "mar", "Costa", "Abissal", "Leviatã", "Medusa", "craca", "farol", "píer" e "cais", **THEN** não há ocorrência fora de histórico.

## 15. Open Questions

1. **OQ-MA1 — Fotossensibilidade:** a luz em degraus no pulso precisa de checagem de acessibilidade (frequência e contraste); opção de desligar.
2. **OQ-MA2 — Ciclo da arena:** 40 s (este GDD, perto dos 48 s do doc de mapas) contra o `intervalo` de 10 s do código registrado na R13-A. Recomendo 40 s; 10 s não deixa a água sentar.
3. **OQ-MA3 — Água com reflexo:** custo de desempenho **NOT ASSESSED**; reflexo chapado é o plano mínimo.
4. **OQ-MA4 — Vida do chefe:** 1 680 (F8-A) × 2 400 (código) × 3 600 (doc); depende da OQ-LB6. **Fechada (emenda Alpha, 2026-11-24, decisão 1):** 1 680.
5. **OQ-MA5 — Afogado da Margem** como "vestígio de quem tentou atravessar" fica perto dos Ecos (humano subtraído). O narrative-director aprova, ou ele vira lodo animado sem origem humana?
6. **OQ-MA6 — Troca de id** para `margem_alagada`: história de código (nomes §7).
