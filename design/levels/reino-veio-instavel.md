# Reino 2 — Veio Instável (*As Profundezas*)

> **Status**: Designed
> **Author**: level-designer (subagente) — 2026-11-22
> **Last Updated**: 2026-11-23 (criação; marco A2; segue o modelo de `reino-limiar-da-beira.md`; inclui a anomalia maior como encontro, decisão do usuário de 2026-11-22) · 2026-11-24 (emenda Alpha: OQ-VI1 adotada — o jato deixa a fauna Sangrada × 1,30 em vez de ferir; chefe pactuável (decisão 3); Vida fechada (decisão 1); conexão pelo slug novo)
> **Tipo**: GDD de reino (`design/levels/reino-<id>.md`, proposta Alpha §9.3)
> **Id de dado**: `veio_instavel` · **Ordem**: 2 · **Profundidade**: 3 · `d` 1 · `t` 1 · `a` +1 (ramo arriscado) · **Filhos**: 3
> **Canon level das invenções**: Under Review. Toda invenção deste documento é **[PROPOSTA]**. "Reino" só na interface; no texto do mundo, **zona**. Quem registra no repo Khaeros é o usuário.
> **Fontes**: `proposta-alpha.md` §9.3; `design/narrative/proposta-nomes-9-reinos.md` §1–§4, §7; `design/art/asset-specs/mapa-renomeacao-canonica.md` §4.1; `design/world/bestiario-oficial.md` Região 2; `chefes.md` R4-A, R5-A, R7-A, R9-A, R11-A, R13-A, F7-A, F8-A; `camaras-e-ondas.md` F1-A, F5-A; `run-e-regioes.md` R3-A, R10-A, R12-A, F2-A, F4-A; `art-bible.md` §2.3, §3.2, §4.4, §4.5, §6.3–§6.5; `reino-limiar-da-beira.md` (modelo); cânone `GDD_Expedicoes_Beira.md` §1.1, §4.1-bis, §4.1-ter; COMPILADO (Guardião do Rito como função/título; Combat Bible §5.8).
> **Código lido (só leitura)**: `bioma_fauna.gd:5-151`, `arvore_dos_reinos.gd:84-98`, `padroes_de_chefe.gd:204-225`.

**Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada das 7 salas e da arena em `production/qa/evidence/`; playtest com veredito (≥ 3 jogadores; ≥ 2 de 3 ~~matam um inimigo com a Sangria~~ batem num inimigo Sangrado (emenda Alpha, 2026-11-24) de propósito sem tutorial); revisão do CD; Lore Freeze OK (§10); testes gdUnit de AC-VI-01 a AC-VI-11 verdes; AC-VI-12 a AC-VI-14 aprovados.

---

## 1. Summary

O **Veio Instável** é a zona canônica funda (`BEIRA_VEIO_INSTAVEL`) e o ramo arriscado da primeira escolha. Galerias cor de petróleo, iluminadas de baixo pelos veios de Fluxo cru. A regra própria é o **Pulso em Dois Tempos com Sangria** [PROPOSTA]: o veio bate num compasso fixo e audível, e a cada três batidas fortes uma fissura do chão solta um jato em linha que ~~fere jogador e fauna. Quem lê o compasso usa o jato como arma.~~ fere o jogador e deixa a fauna **Sangrada** (recebe dano × 1,30 por 3 s). Quem lê o compasso usa o jato para preparar o golpe (emenda Alpha, 2026-11-24). A fauna é o pool canônico do Veio, com um **encontro especial**: a **anomalia maior** sem título, que **bebe** a Sangria em vez de sofrer com ela. O chefe é o **Guardião do Rito**, num hexagrama de três pilares.

> **Quick reference** — Camadas: 5 · Salas visitadas: 5 de 7 · Tempo: 2,5–5 min · Intensidade: 2 → 5 · Regra: `pulso_sangria` · Encontro especial: `anomalia_maior_veio` · Chefe: `chefe_reino_2` (~~pactuável se Chefes R9-A = B~~ pactuável — decisão 3, emenda Alpha, 2026-11-24)

## 2. Overview

Escolher o Veio custa mais (`hp_mult` 1,58, `dmg_mult` 1,24) e paga mais (`frag_chefe` 2). Ele ensina **ritmo**: ouvir o pulso, contar até a Sangria e puxar inimigos para a linha do jato. A sala densa pode trazer a anomalia maior, que pune quem usa a Sangria sem olhar o alvo. A elite apresenta a Anomalia do Veio, que conduz a Sangria a seu favor. A câmara do chefe junta tudo: o Guardião só abre a guarda quando cruza um jato.

**Confirmado pela inspeção do código:** índice 2 em `arvore_dos_reinos.gd` (rank "B", `hp_mult` 1,65, `dmg_mult` 1,25, conexão `[3]`); comuns `anomalia_menor`, `espreitador_da_fenda`, `escaravelho_geodo` e guarda `condutor_de_veio`; a Anomalia Menor e o Escaravelho usam o mesmo `leque`. **Nenhuma mecânica de arena nem de zona** (proposta Alpha §9.3). Chefe com 3 fases × 3–4 golpes por sorteio ponderado (`padroes_de_chefe.gd:204-225`). O `anomalia_maior.tres` existe como tipo chefe (`mapa-renomeacao-canonica.md` §4.1).

**Proposta deste GDD:** a regra (§3), o encontro especial e o 2º padrão da fauna (§4), a mecânica, o ponto fraco e a arena do chefe, que a R13-A deixou "a definir" (§5), eventos (§8) e o `RegionDef` (§11).

## 3. Identidade e regra mecânica própria

### 3.1 Identidade

- **Emoção-alvo:** tensão, hostilidade, a sensação de um lugar que machuca (Art Bible §2.3).
- **Uma frase:** *a Beira mostrando os dentes, mas no compasso.*
- **Âncoras canônicas:** o pool do Veio (anomalia menor, anomalia maior, veio exposto; `GDD_Expedicoes_Beira.md` §1.1). O Bestiário já descreve o "Pulso em Dois Tempos" e a "Sangria de Veio" como ambiente, sem regra.
- **O que só existe aqui:** um relógio de zona que o jogador ouve e pode usar.

### 3.2 Diferença para o Limiar

~~A Fenda Calma do Limiar também fere todos, mas responde a **onde o jogador mata** (contagem de mortes, círculo). A Sangria responde a **quando o jogador está onde** (relógio fixo, linha reta). Verbo diferente: no Limiar, escolher o local da morte; no Veio, contar e posicionar. Se o CD achar as duas próximas demais, a alternativa está na OQ-VI1.~~

(emenda Alpha, 2026-11-24 — OQ-VI1 adotada) A Fenda Calma do Limiar **fere todos** no raio. A Sangria **não fere a fauna**: ela a **marca**. Fauna no jato fica **Sangrada** por `sangrada_duracao_s` (3 s) e recebe dano × `sangrada_mult` (1,30) de qualquer fonte. Verbos diferentes: no Limiar, **matar no lugar certo**; no Veio, **preparar no tempo certo** e depois bater. O jogador continua levando o dano do jato.

**Pilar(es): Identidade, Profundidade — Evidência de conclusão:** AC-VI-02 e AC-VI-15 verdes; AC-VI-13 aprovado no playtest.

### 3.3 Regra: **Pulso em Dois Tempos com Sangria** [PROPOSTA] (id de mecânica `pulso_sangria`)

**R-VI1. Pulso.** Um relógio de sala bate a cada `batida_s`, alternando fraca e forte (forte a cada `2 × batida_s`). Começa no passo em que nasce a 1ª onda. Cada batida tem som e um pulso visual nas bordas (ciclo ≥ 2 s, amplitude ≤ 10% de valor, nunca no ritmo de um telégrafo; Art Bible §4.5). Não consome RNG.

**R-VI2. Fissuras.** Cada sala de combate tem `fissuras_por_modelo` fissuras retas (comprimento da sala), nas âncoras do layout, a `≥ margem_seguranca_px` (180) da entrada e das portas. No chão, apagadas e ramificadas nas pontas (zona de silêncio). Sem âncora válida, não nasce (aviso `VI-FISSURA-OMITIDA`).

**R-VI3. Sangria.** A cada `sangria_a_cada_fortes` batidas fortes, a próxima fissura da rotação (0 → 1 → 2 → 0) telegrafa por `sangria_preparo_s` (retângulo de `sangria_largura_px`, canal de telégrafo, crescimento do centro para as pontas) e solta o jato.

**R-VI4. O jato.** Jogador e Maldição aliada: `dano_sangria_jogador` (F-VI2). Fauna: ~~`dano_sangria_fauna`~~ 0 de dano e estado **Sangrada** (dano recebido × `sangrada_mult` por `sangrada_duracao_s`; um 2º jato renova a duração, não soma) (emenda Alpha, 2026-11-24). Anomalia maior: 0 de dano, **carrega** (§4.4). Chefe: 0 de dano; gatilho do ponto fraco (§5). Invulnerável (esquiva) não é atingido.

**R-VI5. Sem duas fontes no mesmo disparo.** Se a Sangria vencer com uma **elite, a anomalia maior ou o chefe** em `Preparo` ou `Execucao`, ela espera a `Recuperacao` dele (Chefes R13-A.2). Comuns não adiam.

**R-VI6. Estados da fissura.**

| Estado | Entra quando | Sai para |
|---|---|---|
| `Quieta` | montagem; fim de `Sangrando` | `Telegrafando` (vez dela na rotação) |
| `Aguardando` | vez dela com elite, anomalia maior ou chefe em `Preparo`/`Execucao` | `Telegrafando` quando ele entra em `Recuperacao` |
| `Telegrafando` | vez dela, sem bloqueio | `Sangrando` após `sangria_preparo_s` |
| `Sangrando` | disparo (`sangria_execucao_s` 0,2 s) | `Quieta` |
| `Apagada` | `camara_limpa` | — (fim; telégrafo cancelado sem dano) |

**Por que esta regra:** é a tradução jogável da Art Bible ("o magenta está em toda parte porque o custo está em toda parte"). Premia escuta e ritmo, cria risco e recompensa (ficar perto da fissura para puxar inimigos) e não muda nenhum sistema central. **Ensino:** no `atrio`, o 1º jato sai a 6 s, longe do jogador, com 2 "tiques" de contagem antes.

## 4. Fauna e encontros

### 4.1 Espécies

| Espécie (id proposto · id atual) | Tipo | Patamar | Custo | Papel |
|---|---|---|---|---|
| **Anomalia Menor** (`anomalia_menor`) | cânone | 1 | 1,0 | controladora que recua e atira; a dobradiça canônica Limiar–Veio |
| **Estilhaço Vivo** (`estilhaco_vivo` · `escaravelho_geodo`) | cânone | 1 | 1,5 | corredor que pune quem fica na linha |
| **Espreitador da Fenda** (`espreitador_da_fenda`) | Maldição aprovada | 2 | 2,0 | emboscador; ataca **pelas costas** ~~(o da Névoa, de lado)~~ — único Espreitador do Alpha (emenda fauna exclusiva, 2026-11-24) |
| ★ **Anomalia do Veio** (`anomalia_do_veio` · `condutor_de_veio`) | cânone | 3 | guarda | conduz a Sangria a seu favor |
| ◆ **Anomalia Maior** (`anomalia_maior_veio`) | cânone (entrada do pool) | 3 | 3,0 | **encontro especial** (§4.4) |

### 4.2 Padrões (≥ 2 por espécie)

| Espécie | Padrão 1 (código) | Padrão 2 [PROPOSTA] |
|---|---|---|
| Anomalia Menor | `leque` — Agulha de Fluxo, preparo 0,66 s | **Estilhaço de Sobrecarga**: abaixo de 50% de Vida, anel de 120 px, preparo 0,40 s |
| Estilhaço Vivo | `lunge` — dispara o corpo em linha, preparo 0,50 s **(troca o `leque` do código, que repetia a Anomalia Menor)** | ao morrer, 3 lascas em leque curto (`leque_proj`, 300 px/s) |
| Espreitador da Fenda | `shadow_blink` — Salto da Costura, preparo 0,50 s | **Rastro Cortante**: anel de 120 px no ponto que abandona, abaixo de 50% de Vida |
| Anomalia do Veio ★ | `leque` largo, preparo 0,82 s | **Sangria Conduzida**: faz a fissura mais próxima sangrar fora do relógio (preparo 0,80 s; recarga 8 s); ~~o jato fere a fauna também~~ o jato deixa a fauna Sangrada também (emenda Alpha, 2026-11-24) |
| Anomalia Maior ◆ | **Salto do Fluxo Cru** (`quake` no ponto de pouso, r 200 px), preparo 0,80 s | **Leque de Cristais** (`leque`, 5 proj. em 70°), preparo 0,70 s; carregada: **Anel de Estilhaços** (`ring_6`), preparo 0,75 s |

### 4.3 Matriz de ondas por orçamento (Câmaras F1-A, `d` 1, `t` 1)

Mesmos orçamentos da Floresta; a diferença vem dos multiplicadores, da composição e do encontro especial.

| Sala | `p` | Orçamento/onda | Ondas | Exemplo (custo) | Fissuras |
|---|---|---|---|---|---|
| `atrio` | 0 | 3,50 | 1 | 2 Anomalias Menores + 1 Estilhaço (3,5) | 2 |
| `emboscada` | 1 | 3,30 | 2 | onda 1: 1 Espreitador + 1 Anomalia Menor (3,0); onda 2: 2 Estilhaços (3,0) | 2 |
| `combate_denso` | 2 | 6,89 | 2 | 2 Anomalias + 1 Estilhaço + 1 Espreitador (5,5); em ~50% das salas, a última onda é a anomalia maior + 2 Anomalias Menores + 1 Estilhaço (6,5) | 3 |
| `elite_guarda` | 3 | 4,96 / guarda + 3,10 | 2 | onda 1: 2 Estilhaços + 1 Anomalia Menor (4,0); última: Anomalia do Veio + 1 Espreitador + 1 Anomalia Menor (3,0) | 3 |

Vida = `vida_base × 1,58 × (1 + 0,05 p)`. Exemplo: Espreitador (40) no `combate_denso`: `round(40 × 1,58 × 1,10) = 70`.

**Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** Decisão do usuário (2026-11-24): o Espreitador da Fenda fica no Veio, como inimigo e como Maldição, com o atlas atual (`espreitador_da_fenda`). A "família Espreitador" (nomes §4.7) sai: a Floresta troca o Espreitador da Névoa pelo Rastejador de Espinho. Arte, silhueta e o padrão de sumir e reaparecer do Espreitador não podem ser usados por fauna de outro reino. Anomalia Menor, Estilhaço Vivo, Anomalia do Veio e a anomalia maior de encontro são só do Veio; o texto do Bestiário que leva Anomalias Menores ao Limiar e Fendas Errantes ao Veio não vale para o Alpha. A anomalia maior de encontro (arte `bos_anomalia_maior_*`) não é reuso do Soberano do Limiar: arte, silhueta e kit são outros (decisão do usuário de 2026-11-22).
Pilar(es): Identidade — Evidência de conclusão: grep sem "Espreitador" fora do Veio (exceto texto riscado).

### 4.4 Encontro especial — **anomalia maior** (não chefe)

**Decisão do usuário (2026-11-22, aba de Arte; `mapa-renomeacao-canonica.md` §4.1):** a arte da massa baixa e larga, parecida com um sapo (`bos_anomalia_maior_*`), é a entrada canônica "anomalia maior" do Veio: um **encontro**, não chefe. O chefe do Veio continua o Guardião do Rito. O chefe do Limiar é o Soberano do Limiar, a Anomalia Maior **titulada** (nomes §2.1); esta é uma das Anomalias Maiores **sem título**. Papel, padrões e camada abaixo são [PROPOSTA].

| Campo | Valor [PROPOSTA] |
|---|---|
| id | `anomalia_maior_veio`. O `anomalia_maior.tres` de hoje (tipo chefe) passa a `EnemyDef` de encontro (história de programação) |
| Nome exibido | **Anomalia Maior** (sem epíteto; "Soberano" é só do Limiar) |
| Patamar / papel | 3 · **Devoradora de Sangria**: bruto lento que controla área |
| Vida base / custo | 140 / 3,0 (teto da faixa de `custo_onda`) |
| Silhueta (Art Bible §3.2) | massa baixa, larguíssima e arredondada; cristais irradiando no plano horizontal; núcleo magenta L* ≤ 70 |
| Pactuável | não (é fauna) |

- **Passiva — Bebe a Sangria:** o jato não a fere; a **carrega**. Carregada, o próximo padrão vira o **Anel de Estilhaços**. A carga dura até o próximo ataque e não acumula.
- **Por que este papel:** é a única criatura do Veio que **inverte** a regra. Depois de aprender a puxar inimigos para o jato, o jogador encontra uma que fica mais perigosa com ele. A Sangria deixa de ser resposta automática (Profundidade).
- **Onde aparece:** **camada 2, só no `combate_denso`**, como última onda, em `chance_anomalia_maior` (0,5) das salas, pelo fluxo `sala` do RNG (chave região 2, Run R12-A). Quando aparece, ocupa 3,0 do orçamento da onda. Não aparece na elite (não soma com a Anomalia do Veio) nem na arena. Quem escolhe o `altar_preco` na camada 2 não a encontra: parte do risco da porta.
- **Vida no `combate_denso`:** `round(140 × 1,58 × 1,10) = 243`.
- **Recompensa:** registro "Anomalia Maior (Veio)" no Bestiário na 1ª derrota; nenhum material sem consumidor (Chefes R11-A).

## 5. Chefe — **Guardião do Rito** (`chefe_reino_2`)

- **O que é:** nome canônico; função/título, não biografia. Patamar 4 — Chefe de Zona. Epíteto aprovado: **"o Hexagrama que Não Cede"**.
- **Vida:** `round(700 × 1,00 × 1,58) = 1 106` (Chefes F8-A com a `hp_mult` da Run F4-A; com 1,65 do código, 1 155). ~~Depende da OQ-LB6.~~ Fechado: **1 106** (decisão 1, emenda Alpha, 2026-11-24).
- **Dano** (F7-A, `dmg_mult` 1,24): 20 / 22 / 23 / 23; projétil 15.
- **Movimento [PROPOSTA]:** em `Aproximacao`, desliza ao vértice interno do hexagrama mais distante do jogador. Todo deslize cruza uma fissura. Pedido ao Chefes R4 (exceção de dados `EnemyDef.movimento = vertices`).
- **Ciclo fixo 0 → 1 → 2 → 3** (R4-A). Padrões 0–2 da R5-A; o 3 alinha com o cânone:

| # | id | Nome exibido | Forma | `exec` | Preparo | Recarga | `dano_mult` | proj F1→F2 | Leitura e punição |
|---|---|---|---|---|---|---|---|---|---|
| 0 | `sentenca_leque_triplo` | Sentença em Leque Triplo | setor | `leque_proj` | 0,58 s | 1,15 s | 1,00 | 3→5 | abrigo no pilar ou diagonal pelo leque |
| 1 | `hexagrama_incompleto` | Hexagrama Incompleto | círculo | `onda_terreno` | 0,74 s | 1,30 s | 1,10 | 6→10 | **padrão de arena** |
| 2 | `lanca_contrato` | Lança do Contrato | retângulo | `investida_linha` | 0,60 s | 1,10 s | 1,15 | 2→6 | sair do eixo; o fim da lança é a janela |
| 3 | `rugido_colapso` **[PROPOSTA, troca `espiral_veio_cru`]** | Rugido de Colapso (nome do cânone) | anel | `pulso_sismico` | 0,70 s | 1,30 s | 1,15 | 10→14 | anel de 140–360 px; colar ou afastar. No cânone aplica Abalado; aqui, só se `efeitos-de-status.md` tiver o status |

- **Fase 2** (`limiares_fase` [0,50]): transição de 30 passos; recargas × 0,60; deslize × 1,15; `variante_f2` na quantidade de projéteis; Sangria × 0,75. Preparo não encurta.
- **Mecânica de arena** (preenche a R13-A): `pulso_dois_tempos` (contínuo, só o relógio) e `sangria_hexagrama` (periódica, 6,0 s; Fase 2 4,5 s; telégrafo 0,90 s). As 3 fissuras são os lados do triângulo dos pilares.
  - **Padrão de arena — 1:** os círculos do Hexagrama Incompleto nascem sobre a fissura mais próxima do jogador. Tira o jogador da linha do jato.
  - **Ponto fraco:** um jato atinge o Guardião → `exposto` 1,5 s, dano × 1,25, recarga 12 s.
- **`ArenaDef veio_arena` [PROPOSTA]:** 2400 × 1350, zoom 1,12 (largura ≥ 2580/1,12 + 80 = 2 384 e altura ≥ 1 044: ok).

```text
      0        600       1200      1800      2400
   0  +-----------------[PORTAL 1200,80]-----------+
 280  |                 (P1 pilar 1200,280)          |
 460  |      <g 888,460>   \      /   <g 1512,460>   |
      |                  fissura  fissura            |
 640  |                  \ centro 1200,640 /         |
 820  |     (P2 888,820) -----fissura----- (P3 1512,820)
1000  |                   <g 1200,1000>              |
1250  |                    P = 1200,1250             |
1350  +----------------------------------------------+
  (Pn) pilar r 60, bloqueia   <g> vértice do Guardião   fissura = lado entre pilares
```
Spawn do jogador a 250 px do vértice mais próximo e a ≈ 520 px de P2/P3 (WV13 ok).

- **Desfecho / pactuável:** ~~**sim, se a Chefes R9-A ficar com a opção B** (recomendada).~~ **sim** (decisão 3, emenda Alpha, 2026-11-24: pactuáveis são os chefes dos reinos 0, 2 e 5). Exige `CurseDef` Primordial com `chefe_origem_id = chefe_reino_2` (ficha em Maldições, paridade ±5%) e revisão do kit, que diverge do cânone (Garra do Guardião, Rugido de Colapso; troca do padrão 3 é Open Question em Chefes, decisão 14). ~~Com a opção A, não.~~
- **Espólios** (R11-A): `fragmentos` = `frag_chefe` 2; `registro` "Guardião do Rito".

## 6. Atmosfera e camadas

**Paleta da Art Bible §2.3/§4.4, sem mudança:** ar petróleo `#2C4F50`, luz de baixo vinda dos veios só nas paredes, ar `#5E8A86`, sombra `#0A1517`, contraste alto, magenta abundante nas paredes e bordas, sempre abaixo do teto de L* 45. Energia 3–4.

| Camada | Conteúdo |
|---|---|
| Fundo / teto de névoa | 2 faixas petróleo, iluminadas de baixo |
| Névoa distante | galerias que descem; pilares de obsidiana engolidos |
| Parede e borda | veios ramificados de Fluxo cru pulsando no compasso; crostas de cristal |
| Chão | pedra escura; fissuras apagadas e ramificadas, sem brilho no miolo |
| Objetos | pilares de obsidiana (3 px, bloqueiam); cristais baixos na borda |
| Primeiro plano | rocha em mancha de tinta, ≤ 15% |
| Partículas | poeira de cristal que **sobe**; faíscas curtas a cada batida forte, só nas paredes |
| Luz | de baixo para cima nas paredes; o telégrafo do jato é o único topo de valor no chão |

Implementação com o technical-artist; nenhuma API citada. Orçamento de partículas **NOT ASSESSED**.

## 7. Música e ambiência

| Momento | Música / som [PROPOSTA] | Gancho de jogo |
|---|---|---|
| Entrada da zona | zumbido elétrico em dois tempos | `reino_entrou(2)` |
| Combate (int. 2–3) | 120 BPM (2 tempos por batida de 1,0 s); percussão metálica; a forte cai no tempo 1 | relógio R-VI1 |
| Contagem da Sangria | "tique" agudo nas 2 fortes antes do jato | R-VI3 |
| Jato | estalo de vidro + rugido curto | `Sangrando` |
| Anomalia maior carregada | grave que sobe meio tom até o ataque | §4.4 |
| Combate (int. 4) | + cordas em ostinato | denso, elite |
| Chefe | os veios se apagam e a música cai para silêncio metálico por 1,5 s; depois metais graves e coro cerimonial sem palavras | `camara_chefe` |
| Câmara limpa | o pulso continua só como ambiência, sem tique | `camara_limpa` |

Todo cue tem par visual (pulso das bordas, telégrafo do jato). Jogar sem som não perde informação, só antecipação.

## 8. Eventos e segredos (≥ 3 tipos)

Pedido ao sistema 45 (sem GDD).

| # | Tipo | Sala | O que acontece | Risco / recompensa | Âncora canônica |
|---|---|---|---|---|---|
| E1 | Interativo em combate | `combate_denso` | **Veio Exposto**: nó de cristal na borda; 3 golpes pesados extraem; cada golpe adianta a próxima Sangria em uma forte | +2 Fragmentos; risco: jatos mais frequentes | entrada "veio exposto" (§1.1) |
| E2 | Descoberta de lore | `atrio` ou `santuario_cura` | **Registro Lacrado**: papel endurecido com lacre intacto; texto do cânone, sem edição | registro no Grimório | `lore_beira_registro_selado` (§4.1-bis) |
| E3 | Variante pacífica | `santuario_cura` | **Santuário Esquecido**: a névoa para na soleira, os veios escurecem | identidade | `encounter_beira_santuario_esquecido` |
| S1 | Segredo de ritmo | qualquer sala de combate | limpar a sala com ≥ 3 inimigos mortos pela Sangria | registro do veio + 1 Fragmento | Bestiário, Condução de Fissura |
| S2 | Segredo visual | `emboscada` | luzes organizadas ao fundo, longe demais de qualquer patrulha; sem acesso | curiosidade | Enclave Silente (§4.1-bis); **não é a Cratera** (§4.1-ter) |

## 9. Layout e pacing

### 9.1 Grafo (Run R3-A, fixo)

`atrio` → (`emboscada` | `santuario_cura`) → (`combate_denso` | `altar_preco`) → `elite_guarda` → `camara_chefe`.

### 9.2 Leitura espacial por sala

| Modelo | Nome de sala [PROPOSTA] | Vestimenta | Fissuras |
|---|---|---|---|
| `atrio` | Galeria da Descida | larga | 2, paralelas; 1º jato longe do jogador |
| `emboscada` | Costura Estreita | corredor em curva; o Espreitador reaparece atrás perto delas | 2, cruzadas |
| `santuario_cura` | Santuário Esquecido | arco baixo, braseiro único | 0 |
| `combate_denso` | Salão do Veio | 2 pilares; pode trazer a anomalia maior | 3, em "Y" |
| `altar_preco` | Laje Petróleo | anel de obsidiana | 0 |
| `elite_guarda` | Anel de Obsidiana | a Anomalia do Veio fica atrás de uma fissura | 3 |
| `camara_chefe` | Hexagrama | §5 | 3 lados do triângulo |

### 9.3 Gráfico de intensidade (Câmaras F5-A)

```text
5 |                          #
4 |              ##    ##    #
3 |       ##     ##    ##    #
2 |  ##   ##     ##    ##    #
1 |  ##   ##(0)  ##(0) ##    #
  +-----------------------------
    atrio emb/san denso/alt elite chefe
```
Mesma curva da Floresta, um degrau mais dura nos números. Com a anomalia maior, o `combate_denso` encosta em 5 no fim (pico antes da elite: aceito, porque é a sala que o jogador escolheu).

## 10. Narrativa ambiental e checagem do Lore Freeze

**Pode:** veios que ferem o lugar; pilares de obsidiana; o Santuário Esquecido com cuidado visível e cuidador ausente; o Registro Lacrado (texto do cânone).
**Verdade oculta [PROPOSTA, para o narrative-director]:** o hexagrama foi traçado por alguém que tentou conter o Veio; a tentativa não terminou, e o Guardião é o que ficou executando a função. Sem autor, data nem instituição.
**Fala de entrada [PROPOSTA]:** "Escute o veio. Ele bate duas vezes, e na terceira forte, sangra."

| Risco | Onde está hoje | Resolução |
|---|---|---|
| "três selos dourados orbitam"; golpe "Órbita dos Três Selos" | Bestiário; `padroes_de_chefe.gd:223` | nenhum objeto se chama Selo (nomes §4.2): **três placas douradas**; o golpe da fase 3 não entra (R5-A) |
| "a Lei do Hexagrama Perpétuo" | Bestiário | "o Hexagrama que Não Cede" (aprovado) |
| "primeiros arcanistas", "contrato perpétuo", "Contrato Sem Cláusula de Saída" com "três nomes da fundação da Academia raspados", "erro institucional" | Bestiário | inventa história de fundação: sai |
| Mestres nomeados nos ganchos de espólio; "Insígnia da 3ª Turma" | Bestiário | pertence de Iniciado morto sem decisão do narrative-director (Art Bible §6.5): sai ou vira anônimo |
| Anomalia maior com título | arte/`.tres` | sem epíteto; título só no Limiar (nomes §2.1) |
| Enclave × Cratera | — | só luzes distantes; nenhum texto liga os dois |

**Veredito:** Lore Freeze OK com as trocas acima aplicadas.

## 11. Dados — `RegionDef veio_instavel`

```
RegionDef veio_instavel
  ordem              = 2                 # profundidade = 3
  tier               = 1
  d / a              = 1 / +1
  hp_mult / dmg_mult = 1.58 / 1.24       # Run F4-A (código: 1.65 / 1.25)
  fragmentos_chefe   = 2                 # Economia F3-A (corrigido em 2026-11-29)
  paleta             = &"veio"
  camera_zoom_sala   = 1.12
  posicao_arvore     = Vector2(0.76, 0.72)
  conexoes           = [&"fornalha_morta"]                # era fosso_das_cinzas (emenda Alpha, 2026-11-24)
  mecanicas          = [&"pulso_sangria"]
  arena_chefe        = &"veio_arena"
  chefe              = &"guardiao_do_rito"            # chefe_reino_2
  comuns             = [&"anomalia_menor", &"estilhaco_vivo", &"espreitador_da_fenda"]
  guarda             = &"anomalia_do_veio"
  encontros_especiais = [{id = &"anomalia_maior_veio", modelo = &"combate_denso", onda = "ultima", chance = 0.5, custo = 3.0}]   # campo novo
  camadas            = 5
  arena_escala       = 1.00
  chaves             = REGION_VEIO_NAME | REGION_VEIO_SUBTITLE | REGION_VEIO_HINT
```

**`SangriaTuning`** [PROPOSTA]:

| Campo | Inicial | Faixa segura | O que quebra fora dela |
|---|---|---|---|
| `batida_s` | 1,0 | 0,75–1,5 | < 0,75: contagem impossível |
| `sangria_a_cada_fortes` | 3 | 2–5 | 2: sala vira campo minado |
| `sangria_preparo_s` | 0,90 | 0,60–1,20 | < 0,60: viola o mínimo de mecânica (R13-A.3) |
| `sangria_largura_px` | 64 | 48–96 | > 96: difícil sair da linha a tempo |
| `dano_sangria_base` | 10 | 6–14 | > 14: pune mais que um golpe de chefe |
| ~~`mult_sangria_fauna`~~ | ~~3,0~~ | ~~1,5–4,0~~ | ~~> 4: a Sangria limpa a sala sozinha~~ — sai com a OQ-VI1 (emenda Alpha, 2026-11-24) |
| `sangrada_mult` (emenda Alpha, 2026-11-24) | 1,30 | 1,15–1,50 | > 1,50: a Sangria vira obrigatória; < 1,15: ninguém percebe |
| `sangrada_duracao_s` (emenda Alpha, 2026-11-24) | 3,0 | 2,0–4,0 | < 2: não dá tempo de chegar; > 4: dura até o próximo jato |
| `fissuras_por_modelo` | 2/2/3/3 | 1–4 | 4: corredores cortados demais |
| `chance_anomalia_maior` | 0,5 | 0–1 | 1: perde a surpresa; 0: o encontro some |

### 11.1 Fórmulas

**F-VI1. Intervalo.** `intervalo_sangria = 2 × batida_s × sangria_a_cada_fortes` = 6,0 s (Fase 2 do chefe: × 0,75 = 4,5 s).
**F-VI2. Dano do jato.** `dano_sangria_jogador = round(dano_sangria_base × dmg_mult(r))` = round(10 × 1,24) = **12**; ~~`dano_sangria_fauna = dano_sangria_jogador × mult_sangria_fauna` = **36**.~~
~~**Exemplo:** Anomalia Menor no `atrio`: `round(38 × 1,58) = 60` de Vida → 2 jatos. Estilhaço Vivo: `round(55 × 1,58) = 87` → 3 jatos. O jato é forte, mas raro (1 a cada 6 s, numa linha).~~
**F-VI3. Sangrada (emenda Alpha, 2026-11-24).** `dano_recebido_sangrada = round(dano × sangrada_mult)`, aplicado depois dos Modificadores do atacante; não acumula com outra Sangrada. **Exemplo:** golpe de 20 numa Anomalia Menor Sangrada → `round(20 × 1,30) = 26`. A janela é de 3 s a cada 6 s, numa linha: puxar a sala para a fissura vale a pena, mas não é obrigatório.

## 12. Edge Cases

- **Sangria Conduzida e relógio na mesma fissura e passo:** dispara só a do relógio; a conduzida não avança a rotação.
- **Sangria aguardando uma elite que morre:** telegrafa no passo seguinte.
- **Jato atinge a anomalia maior já carregada:** nada muda; o jato segue e ~~fere quem está atrás na linha~~ fere o jogador ou marca a fauna atrás na linha (emenda Alpha, 2026-11-24).
- **Fauna Sangrada morre:** o estado some com ela (emenda Alpha, 2026-11-24).
- **Anomalia maior carregada morre antes de atacar:** a carga some; nenhum anel.
- **Anomalia maior e Anomalia do Veio na mesma sala:** não ocorre por dado; se um dado errado as juntar, erro de validação (pedido às Câmaras).
- **Guardião em `TransicaoFase` atingido:** sem `exposto` (R13-A.6). Atingido em `Execucao`: o `exposto` começa no fim da execução.
- **Veio Exposto (E1) quebrado a 1 batida da Sangria:** o telégrafo completo (0,9 s) sempre aparece; a Sangria nunca adianta para dentro do preparo.
- **`camara_limpa` com fissura `Telegrafando`:** vai a `Apagada`, sem dano; o relógio para.
- **Hitstop:** relógio e recargas andam só em passos vivos.

## 13. Dependencies

| Sistema | Direção | O que este GDD usa / pede | Precisa citar este GDD? |
|---|---|---|---|
| `run-e-regioes.md` | upstream | `d`, `t`, `a`, filhos, multiplicadores, `frag_chefe`; RNG R12-A | sim |
| `camaras-e-ondas.md` | upstream | F1-A; **pede:** fissuras como objeto de layout, relógio na 1ª onda, `encontros_especiais` na última onda, validação anomalia maior × guarda | sim |
| `chefes.md` | upstream | **pede:** linha `chefe_reino_2` da R13-A; `rugido_colapso`; movimento por vértices; pactuável se R9-A = B | sim |
| `ia-de-inimigos-e-elites.md` | upstream | **pede:** padrão secundário; Estilhaço para `lunge`; Sangria Conduzida; passiva da anomalia maior | sim |
| `efeitos-de-status.md` | upstream | Abalado do Rugido, se existir | sim |
| `conteudo-orientado-a-dados.md` | upstream | **pede:** id `pulso_sangria`, `SangriaTuning`, `encontros_especiais`, `EnemyDef` de encontro para `anomalia_maior_veio` | sim |
| `rng-com-seed.md` | upstream | **pede:** sorteio da anomalia maior no fluxo `sala` | sim |
| `maldicoes.md` | downstream | Primordial do Guardião, se pactuável | sim |
| Eventos e segredos (45) | downstream | E1–E3, S1–S2 | sim (quando existir) |
| Art Bible / `mapa-renomeacao-canonica.md` §4.1 | upstream | arte `bos_anomalia_maior_*` como encontro | sim (art-director) |
| Bestiário / códex | downstream | limpeza do §10; ficha da anomalia maior | sim (narrative-director) |

## 14. Acceptance Criteria

- **AC-VI-01 (R-VI1, R-VI3):** **GIVEN** uma sala com 3 fissuras, **WHEN** a 1ª onda nasce, **THEN** as fortes caem nos passos 120, 240, 360…, a 1ª Sangria telegrafa no passo 360 na fissura 0 e a 2ª no 720 na fissura 1.
- **AC-VI-02 (R-VI4, F-VI2):** **GIVEN** o jato, **WHEN** atinge o jogador e uma Anomalia Menor, **THEN** o jogador perde 12 e a Anomalia ~~perde 36~~ perde 0 e fica Sangrada por 180 passos (fábrica, sem Modificadores) (emenda Alpha, 2026-11-24).
- **AC-VI-15 (R-VI4, F-VI3; emenda Alpha, 2026-11-24):** **GIVEN** uma Anomalia Menor Sangrada, **WHEN** recebe um golpe de 20, **THEN** perde 26; um 2º jato no meio da janela reinicia os 180 passos e o golpe seguinte continua × 1,30 (não × 1,69).
- **AC-VI-03 (R-VI5):** **GIVEN** a Anomalia do Veio em `Preparo` quando vence a Sangria, **WHEN** ela entra em `Recuperacao`, **THEN** a fissura passa de `Aguardando` a `Telegrafando` nesse passo.
- **AC-VI-04 (§4.4):** **GIVEN** a anomalia maior, **WHEN** um jato a atinge, **THEN** perde 0 de Vida e o próximo padrão é o Anel de Estilhaços (6 proj.); um 2º jato antes do ataque não muda nada.
- **AC-VI-05 (§4.4):** **GIVEN** a mesma seed duas vezes, **WHEN** a run passa pelo `combate_denso` do Veio, **THEN** a anomalia maior aparece (ou não) nas duas; ela nunca aparece em `elite_guarda` nem na arena.
- **AC-VI-06 (§4, WV12):** **GIVEN** o `RegionDef` de fábrica, **WHEN** a validação roda, **THEN** custos 1,0 / 1,5 / 2,0, guarda exclusivo, 2 padrões por espécie e nenhum padrão 1 repetido entre comuns.
- **AC-VI-07 (§5):** **GIVEN** `chefe_reino_2`, **WHEN** completa 8 padrões na Fase 1, **THEN** a ordem é 0,1,2,3,0,1,2,3, todos com preparo ≥ 0,58 s.
- **AC-VI-08 (§5):** **GIVEN** os dados de fábrica, **WHEN** o catálogo imprime, **THEN** Vida 1 106 e golpes 20/22/23/23.
- **AC-VI-09 (ponto fraco):** **GIVEN** o Guardião deslizando sobre a fissura ativa, **WHEN** o jato o atinge, **THEN** `exposto` 90 passos, dano × 1,25, sem novo `exposto` por 720 passos e sem dano do jato.
- **AC-VI-10 (Fase 2):** **GIVEN** o Guardião a 553 de Vida, **WHEN** a transição termina, **THEN** o intervalo da Sangria é 270 passos e nenhum `preparo_s` mudou.
- **AC-VI-11 (Edge):** **GIVEN** uma fissura `Telegrafando`, **WHEN** a sala emite `camara_limpa`, **THEN** ela vai a `Apagada` no mesmo passo e ninguém é ferido.
- **AC-VI-12 (Visual, BLOCKING):** **GIVEN** o jogo rodando no Veio, **WHEN** se captura cada camada da §6 no `atrio`, no `combate_denso` com a anomalia maior e na arena, **THEN** as capturas ficam em `production/qa/evidence/`, nenhum veio forma geometria fechada e o telégrafo do jato se distingue do magenta ambiente.
- **AC-VI-13 (Playtest):** **GIVEN** 3 jogadores sem tutorial, **WHEN** terminam o Veio, **THEN** ≥ 2 ~~mataram ≥ 1 inimigo com a Sangria de propósito~~ puxaram inimigos para o jato de propósito e bateram neles Sangrados (emenda Alpha, 2026-11-24) e ≥ 1 evitou mandar o jato na anomalia maior depois de vê-la carregada.
- **AC-VI-14 (Lore Freeze):** **GIVEN** os textos da zona, **WHEN** se busca "selo" (fora do Selo do jogador), "Lei do", "fundação", "Ruptura" como evento e "Contrato Sem Cláusula", **THEN** não há ocorrência fora de histórico.

## 15. Open Questions

1. **OQ-VI1 — Proximidade com a Fenda Calma:** as duas ferem todos. Se o CD quiser mais distância, alternativa: o jato **não fere** a fauna, mas a deixa **Sangrada** (recebe dano × 1,30 por 3 s), e o verbo vira "preparar" em vez de "matar". ~~Recomendo manter (verbos de §3.2).~~ **Fechada (emenda Alpha, 2026-11-24): adotada** (R-VI4, F-VI3, AC-VI-15).
2. **OQ-VI2 — Padrão 3:** trocar `espiral_veio_cru` por `rugido_colapso` (cânone) agora? Recomendo trocar.
3. **OQ-VI3 — Pactuável:** depende da R9-A (opção B). Se sim, o kit Primordial nasce dos golpes canônicos.
4. **OQ-VI4 — Movimento por vértices:** aceitar a exceção de dados na R4?
5. **OQ-VI5 — Abalado** existe no `efeitos-de-status.md`? Se não, o Rugido fica sem efeito extra.
6. **OQ-VI6 — Anomalia maior:** `chance` 0,5 ou presença fixa em toda sala densa? Recomendo 0,5 (rejogabilidade, surpresa).
7. **OQ-VI7 — Enclave Silente** só como paisagem, ou tirar de vez? (CD)
8. **OQ-VI8 — Vida do chefe:** 1 106 × 1 155 × código; depende da OQ-LB6. **Fechada (emenda Alpha, 2026-11-24, decisão 1):** 1 106.
