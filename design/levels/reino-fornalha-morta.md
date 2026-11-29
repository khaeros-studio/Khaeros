# Reino 3 — Fornalha Morta

> **Status**: Designed
> **Author**: level-designer (subagente) — 2026-11-23
> **Last Updated**: 2026-11-23 (criação; marco A2; segue o modelo de `reino-limiar-da-beira.md`; propõe a regra própria que o reino não tinha) · 2026-11-24 (emenda Alpha: id `fornalha_morta`; "Cratera de Cinza" vira "Anel de Cinza" e "Cratera" entra no AC-FM-13; Vida do chefe fechada pela decisão 1)
> **Tipo**: GDD de reino (`design/levels/reino-<id>.md`, proposta Alpha §9.3)
> **Id de dado**: ~~`fosso_das_cinzas` (id novo proposto `fornalha_morta`)~~ `fornalha_morta` (emenda Alpha, 2026-11-24; o id do código vira migração na story-015) · **Ordem**: 3 · **Profundidade**: 4 · `d` 2 · `t` 2 · `a` 0 · **Filhos**: 4, 5
> **Canon level das invenções**: Under Review. Toda invenção deste documento é **[PROPOSTA]**, inclusive o nome da zona (aprovado pelo usuário, registro no cânone pendente). "Reino" só na interface; no texto do mundo, **zona**.
> **Fontes**: `proposta-alpha.md` §9.3; `design/narrative/proposta-nomes-9-reinos.md` §1–§5, §7; `design/world/bestiario-oficial.md` Região 3; `chefes.md` R4-A, R5-A, R7-A, R9-A, R11-A, R13-A, F7-A, F8-A; `camaras-e-ondas.md` F1-A, F5-A, F7-A; `run-e-regioes.md` R3-A, R10-A, F2-A, F4-A; `art-bible.md` §4.4, §4.5, §6.3–§6.5; `reino-limiar-da-beira.md` (modelo); cânone COMPILADO Nº 017 §2.1 (Terras Cicatrizadas).
> **Código lido (só leitura)**: `bioma_fauna.gd:5-151`, `arvore_dos_reinos.gd:99-113`, `padroes_de_chefe.gd:231-252`.

**Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada das 7 salas e da arena em `production/qa/evidence/`; playtest com veredito (≥ 3 jogadores; ≥ 2 de 3 usam uma coluna de cinza para atrasar projéteis sem tutorial); revisão do CD; Lore Freeze OK (§10); testes gdUnit de AC-FM-01 a AC-FM-10 verdes; AC-FM-11 a AC-FM-13 aprovados.

---

## 1. Summary

A **Fornalha Morta** é o nó obrigatório do meio da árvore (todas as runs passam por aqui). Uma forja sem nome onde um rasgo cresceu mais rápido que o Primeiro Selamento: o fogo **envelheceu num instante**, e a cinza ficou **parada no ar**. A regra própria é a **Cinza Parada** [PROPOSTA]: colunas fixas de cinza suspensa seguram por um instante todo projétil que entra nelas, do inimigo ou do jogador. Elas servem de cobertura que vaza e de arma para quem atira. A fauna mantém os nomes do projeto (Brasa Errante, Cinzeiro Faminto, Salamandra da Forja e o guarda Baluarte de Cinza). O chefe é o **Colosso de Cinza**, que só hesita quando cai dentro do ar parado.

> **Quick reference** — Camadas: 5 · Salas visitadas: 5 de 7 · Tempo: 3–5 min · Intensidade: 2 → 5 · Regra: `cinza_parada` · Chefe: `chefe_reino_3` (não pactuável)

## 2. Overview

Depois do primeiro ramo, as duas trilhas se juntam aqui. A Fornalha é o primeiro reino de tier 2 (`p = camada × 2`): as ondas crescem (até ≈ 7 corpos na sala densa) e os números sobem (`hp_mult` 2,00, `dmg_mult` 1,38). O reino ensina **tempo**: os projéteis inimigos podem ser atrasados, e os do jogador podem ser **empilhados** para sair juntos. É uma zona de Terras Cicatrizadas, a única região do cânone onde a paisagem cobra um preço de quem só passa: um evento (§8) traduz isso em escolha. Paga `frag_chefe` = 1 e abre 2 portais (Margem Alagada, ramo seguro; Escarpas Suspensas, ramo arriscado).

**Confirmado pela inspeção do código:** índice 3 em `arvore_dos_reinos.gd` (nome "Fosso das Cinzas", subtítulo "A Fornalha Silenciosa", rank "A", conexões `[4, 5]`); comuns `brasa_errante`, `cinzeiro_faminto`, `salamandra_forja` e guarda `baluarte_de_cinza`; a Brasa e a Salamandra usam o mesmo `acelerado`. **Nenhuma mecânica de arena nem de zona**; a arena vem de `catalogo_campanha.gd` (região original). Chefe com 3 fases × 3–4 golpes por sorteio (`padroes_de_chefe.gd:231-252`).

**Proposta deste GDD:** a regra (§3), o 2º padrão da fauna (§4), a mecânica, o ponto fraco e a arena do chefe (§5), paleta (§6), eventos (§8) e o `RegionDef` (§11).

## 3. Identidade e regra mecânica própria

### 3.1 Identidade

- **Emoção-alvo:** estranhamento quieto; um lugar onde o tempo hesitou e nunca recuperou o ritmo.
- **Uma frase:** *o fogo envelheceu num instante, e a cinza esqueceu de cair.*
- **Âncora canônica:** Terras Cicatrizadas (Nº 017 §2.1): "poeira que paira em pontos fixos do ar como se o tempo tivesse hesitado", "objetos que envelhecem fora do ritmo", paleta "pálida, esmaecida, como uma fotografia exposta à luz por tempo demais".
- **O que só existe aqui:** o ar segura as coisas. Um projétil pode parar no meio do caminho.

### 3.2 Por que não a "Ficha de Ambiente" do Bestiário

O Bestiário propõe grelhas quentes (*Sobreaquecimento*), *Abertura de Fole* e *Queda de Escória*. Recomendo **não** adotar:
- é fogo ativo, e a zona aprovada é uma forja **morta**, onde o fogo envelheceu;
- três perigos de dano no chão repetem o que o Veio (Sangria) e o Limiar (Fenda) já fazem;
- nenhum tem âncora nas Terras Cicatrizadas. A cinza parada tem, palavra por palavra.
As *Válvulas de Têmpera* do Bestiário ficam, como interativo (§8, E2).

### 3.3 Regra: **Cinza Parada** [PROPOSTA] (id de mecânica `cinza_parada`)

**R-FM1. Coluna.** Uma coluna de cinza parada é uma área circular (`coluna_raio_px`) de partículas imóveis, borda irregular. Não bloqueia corpos, não é atingível. Nasce nas âncoras do layout (`colunas_por_modelo`), a `≥ margem_seguranca_px` (180) da entrada, das portas e do chefe, e a `≥ r_pilar + 92` dos pilares. Sem âncora válida, não nasce (aviso `FM-COLUNA-OMITIDA`). Não consome RNG.

**R-FM2. Projétil suspenso.** Todo projétil (inimigo, do jogador ou da Maldição aliada) cujo centro entra numa coluna `Firme` para no ponto de entrada por `pausa_proj_s`, depois segue com a mesma direção e velocidade. Durante a pausa: não causa dano, não colide e a vida do projétil (`proj_vida_passos`) não corre.

**R-FM3. Aviso de retomada.** Nos últimos `aviso_retomada_s` da pausa, o projétil treme e ganha rastro de cinza. Nada de telégrafo novo: o projétil já é visível.

**R-FM4. Uma pausa por projétil.** Cada projétil pausa no máximo uma vez na vida, mesmo que cruze outra coluna.

**R-FM5. Corpos.** Corpos dentro da coluna andam a `fator_lento_coluna` da velocidade. A esquiva mantém a distância (Movimento). Golpes corpo a corpo e telégrafos de área não são afetados.

**R-FM6. Teto.** No máximo `max_suspensos` projéteis suspensos por coluna; o excedente atravessa sem pausar.

**R-FM7. Estados da coluna.**

| Estado | Entra quando | Sai para |
|---|---|---|
| `Firme` | montagem; fim de `Dispersa` | `Dispersa` (Válvula de Têmpera, §8 E2) ; `Assentada` (`camara_limpa`) |
| `Dispersa` | válvula acionada | `Firme` após `coluna_recarga_s`; projéteis suspensos nela retomam no mesmo passo |
| `Assentada` | `camara_limpa` | — (a cinza cai devagar: o respiro da sala) |

**Por que esta regra** (pilares):
- **Profundidade:** a coluna é **cobertura que vaza** contra atiradores (Brasa, Salamandra) e **arma** para quem atira: a Ressonância pode disparar 3–4 projéteis numa coluna e soltá-los juntos sobre o inimigo que passa. A Lâmina usa a coluna para atravessar uma rajada.
- **Identidade:** é o cânone das Terras Cicatrizadas tornado regra, sem fogo ativo.
- **Sem duplicar:** o Limiar e o Veio põem dano no chão; a Fornalha mexe no **tempo dos projéteis**. Verbo novo.
- **Ensino:** no `atrio`, uma Brasa atira por dentro de uma coluna logo na entrada; o jogador vê o projétil parar antes de chegar.

## 4. Fauna e encontros

### 4.1 Espécies

| Espécie (id) | Tipo | Patamar | Custo | Papel |
|---|---|---|---|---|
| **Cinzeiro Faminto** (`cinzeiro_faminto`) | [PROPOSTA] | 1 | 1,0 | monte de cinza que esmaga; corpo a corpo |
| **Brasa Errante** (`brasa_errante`) | [PROPOSTA] | 2 | 1,5 | centelha que não se apagou; controla área à distância |
| **Salamandra da Forja** (`salamandra_forja`) | [PROPOSTA] (animal real) | 2 | 2,0 | réptil do calor residual; bote rápido |
| ★ **Baluarte de Cinza** (`baluarte_de_cinza`) | Maldição aprovada | 3 | guarda | bruto de frente blindada |

### 4.2 Padrões (≥ 2 por espécie)

| Espécie | Padrão 1 (código) | Padrão 2 [PROPOSTA] |
|---|---|---|
| Cinzeiro Faminto | `quake`, preparo 0,66 s | **Rolar**: `lunge` curto de 160 px na direção do jogador, preparo 0,55 s |
| Brasa Errante | `acelerado`, preparo 0,66 s | **Vazamento de Cadinho**: círculo de 110 px no chão (preparo 0,75 s) que deixa poça de dano por 4 s (Queimadura, se `efeitos-de-status.md` a tiver) |
| Salamandra da Forja | `lunge` — **Bote de Calor**, preparo 0,50 s **(troca o `acelerado` do código, que repetia a Brasa)** | cuspe de 3 projéteis lentos (`acelerado`, preparo 0,66 s) |
| Baluarte de Cinza ★ | `quake` — Golpe Sísmico, preparo 0,82 s | ~~**Cratera de Cinza**~~ **Anel de Cinza** (emenda Alpha, 2026-11-24: "Cratera" evoca a Cidade da Cratera, Lore Freeze): anel duplo (110–220 px, depois 220–330 px), preparo 0,70 s, depois de 3 golpes frontais recebidos |

Todo preparo ≥ 0,50 s.

### 4.3 Matriz de ondas por orçamento (Câmaras F1-A, `d` 2, `t` 2)

| Sala | `p` | Orçamento/onda | Ondas | Exemplo (custo) | Colunas |
|---|---|---|---|---|---|
| `atrio` | 0 | 4,00 | 1 | 2 Cinzeiros + 1 Salamandra (4,0) | 2 |
| `emboscada` | 2 | 4,35 | 3 | 2 Cinzeiros + 1 Brasa (3,5); 1 Salamandra + 1 Brasa (3,5); 4 Cinzeiros (4,0) | 2 |
| `combate_denso` | 4 | 9,88 | 2 | 4 Cinzeiros + 2 Brasas + 1 Salamandra (9,0; 7 corpos) | 3 |
| `elite_guarda` | 6 | 7,52 / guarda + 4,70 | 3 | ondas 1–2: 2 Cinzeiros + 2 Brasas + 1 Salamandra (7,0); última: Baluarte + 1 Brasa + 1 Salamandra (3,5) | 2 |

Vida = `vida_base × 2,00 × (1 + 0,05 p)`. Exemplo: Salamandra (56) no `combate_denso`: `round(56 × 2,00 × 1,20) = 134`.

**Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** Auditado contra os 9 reinos: Cinzeiro Faminto, Brasa Errante, Salamandra da Forja e Baluarte de Cinza aparecem só aqui, com id, nome e arte próprios. Sem mudança. Nenhuma espécie destas pode ser recolorida para outro reino.

## 5. Chefe — **Colosso de Cinza** (`chefe_reino_3`)

- **O que é [PROPOSTA]:** Anomalia; "corpo de forja, ferro e cinza fundidos no instante em que a Fornalha Morta envelheceu" (nomes §5). Patamar 4 — Chefe de Zona. Gigante monolítico (~2,2× o Iniciado), grade de fornalha no peito.
- **Vida:** `round(700 × vida_rel × 2,00)` = `round(700 × 1,15 × 2,00) = 1 610` (`vida_rel` 1,15 [PROPOSTA]: lento, janelas longas). ~~Depende da OQ-LB6.~~ Fechado: **1 610** (decisão 1, emenda Alpha, 2026-11-24).
- **Dano** (F7-A, `dmg_mult` 1,38): 25 / 23 / 26 / 29; projétil 17.
- **Ciclo fixo 0 → 1 → 2 → 3** (R4-A; padrões da R5-A):

| # | id | Nome exibido [PROPOSTA] | Forma | `exec` | Preparo | Recarga | `dano_mult` | proj F1→F2 | Leitura e punição |
|---|---|---|---|---|---|---|---|---|---|
| 0 | `martelo_escoria` | Martelo de Escória | setor | `pulso_sismico` | 0,78 s | 1,25 s | 1,15 | 3→5 | sair do arco; punir a grade peitoral na recuperação |
| 1 | `onda_ignea` | Onda de Cinza Rasteira | anel | `onda_terreno` | 0,74 s | 1,20 s | 1,05 | 6→10 | colar ou afastar |
| 2 | `avanco_bigorna` | Avanço da Bigorna | retângulo | `investida_linha` | 0,72 s | 1,25 s | 1,20 | 2→3 | **padrão de arena** |
| 3 | `queda_meteoro` | Queda da Fornalha | círculo | `salto_area` | 0,88 s | 1,45 s | 1,30 | 8→12 | o círculo segue o jogador e trava 0,5 s antes da queda; **ponto fraco** |

- **Fase 2** (`limiares_fase` [0,50]): transição de 30 passos; recargas × 0,60; andar × 1,15; `variante_f2` na quantidade de projéteis. Preparo não encurta.
- **Mecânica de arena** (preenche a R13-A): `cinza_parada` (contínua; 4 colunas). Não há evento periódico, então a R13-A.2 não se aplica.
  - **Padrão de arena — 2, Avanço da Bigorna:** o trecho do avanço que atravessa uma coluna corre a × 0,5 da velocidade (o tempo hesita). O telégrafo não muda; quem está atrás da coluna ganha tempo.
  - **Ponto fraco:** a Queda da Fornalha pousa com o centro dentro de uma coluna → o Colosso hesita no ar parado: `exposto` 1,5 s, dano × 1,25, recarga 12 s. Contra-jogada: ficar na coluna durante o rastreio e sair depois que o círculo trava.
- **`ArenaDef fornalha_arena` [PROPOSTA]:** 2600 × 1500, zoom 1,05 (largura ≥ 2580/1,05 + 80 = 2 537; altura ≥ 1 109: ok).

```text
      0         650        1300        1950       2600
   0  +---------------------[PORTAL 1300,80]--------------+
 520  |        (C1 760,520)            (C2 1840,520)       |
 640  |                  # COLOSSO cai em 1300,640 #       |
 760  | [V-O 160,760]                         [V-L 2440,760]|
1000  |        (C3 760,1000)           (C4 1840,1000)      |
1360  |                     P = 1300,1360                  |
1500  +----------------------------------------------------+
  (Cn) coluna de cinza parada, r 110   [V] Válvula de Têmpera (§8 E2)
```
Coluna mais próxima a ≈ 650 px do jogador e ≈ 553 px do chefe (WV13 ok). Densidade de objetos baixa (Art Bible §6.4: a arena cede ao chefe).

- **Desfecho:** Morto. **Pactuável: não** com a opção B da R9-A; sim só se o usuário escolher a opção C (nós obrigatórios).
- **Espólios** (R11-A): `fragmentos` = `frag_chefe` 1; `registro` "Colosso de Cinza".

## 6. Atmosfera e camadas

**Paleta [PROPOSTA, para o art-director]** (a Art Bible §4.4 não tem linha para a Fornalha):

| Elemento | Valor | Nota |
|---|---|---|
| Matiz (névoa/ar) | cinza pálido `#8C8780` | "fotografia exposta demais" (Nº 017 §2.1) |
| Luz-chave | zenital fria e filtrada `#D9D2C5`, sem direção forte | o fogo morreu: nenhuma luz quente no ambiente |
| Sombra | `#16130F` | — |
| Contraste | médio-baixo, valores comprimidos | — |
| Acentos | brasa-magenta só nas Brasas Errantes e na grade do Colosso (L* ≤ 70) | o único calor do lugar é inimigo |

| Camada | Conteúdo |
|---|---|
| Fundo / teto de névoa | 2 faixas de cinza pálida; vigas de forja cortadas pela névoa |
| Névoa distante | chaminés frias, cadinhos suspensos sem fogo |
| Parede e borda | bigornas, foles murchos, ferramentas envelhecidas pela metade (cabo novo, ferro podre) |
| Chão | pedra de forja pálida (L* 26–38); escória vitrificada só na borda |
| Objetos | bigornas e blocos de escória (3 px, bloqueiam) |
| Primeiro plano | correntes paradas no ar em mancha de tinta, ≤ 15% |
| Partículas | cinza **imóvel** nas colunas (partículas que não caem); fora delas, cinza caindo devagar |
| Luz | sem fonte quente; a grade do Colosso é a única brasa |

Implementação com o technical-artist; nenhuma API citada. **Risco técnico:** partículas paradas em 4 colunas + projéteis suspensos; orçamento **NOT ASSESSED** (perfil numa máquina modesta antes de fechar `max_suspensos`).

## 7. Música e ambiência

| Momento | Música / som [PROPOSTA] | Gancho de jogo |
|---|---|---|
| Entrada da zona | silêncio de forja; um martelo distante que bate fora do tempo | `reino_entrou(3)` |
| Combate (int. 2–3) | 80 BPM, metal resfriado, percussão de bigorna que chega meio tempo atrasada ("fora do ritmo") | 1ª onda |
| Projétil suspenso | tom sustentado e abafado enquanto houver projétil parado; corte seco na retomada | R-FM2/R-FM3 |
| Combate (int. 4) | + foles graves como respiração | denso, elite |
| Chefe | queda do Colosso: fuligem caindo, um fole gigante, e o martelo sai do atraso e entra no tempo | `camara_chefe` |
| Ponto fraco | todo o som para por 0,3 s (o tempo hesita) | `exposto` |
| Câmara limpa | a cinza das colunas cai; som de areia fina | `Assentada` |

Todo cue tem par visual.

## 8. Eventos e segredos (≥ 3 tipos)

Pedido ao sistema 45 (sem GDD).

| # | Tipo | Sala | O que acontece | Risco / recompensa | Âncora canônica |
|---|---|---|---|---|---|
| E1 | Escolha com preço | `altar_preco` (variante) ou `atrio` limpo | **Bigorna que Envelhece**: tocar a bigorna troca uma bênção do jogador por outra da mesma Tradição, de nível maior; a paisagem cobra: outra bênção perde 1 nível (ou, sem níveis, some) | escolha de build com custo visível | Preço Equivalente nas Terras Cicatrizadas (Nº 017 §2.1) |
| E2 | Interativo em combate | salas de combate e arena | **Válvula de Têmpera**: contrapeso na borda; golpe pesado dispersa a coluna mais próxima por 10 s | tira cobertura dos atiradores, ou a sua | Bestiário, Válvulas de Têmpera |
| E3 | Variante pacífica | `santuario_cura` | **Forja Fria**: o braseiro do santuário é a única chama viva da zona | identidade | Santuário (Art Bible §2.4) |
| S1 | Segredo de domínio | qualquer sala | uma ferramenta parada no ar dentro de uma coluna; soltar 3 projéteis suspensos juntos nela a derruba | registro "Ferramenta sem Dono" + 1 Fragmento | objetos que envelhecem fora do ritmo (Nº 017 §2.1) |
| S2 | Segredo de exploração | `emboscada` | pegadas de cinza paradas no ar levam a um nicho atrás de escória | urna com Fragmentos | poeira em pontos fixos (Nº 017 §2.1) |

## 9. Layout e pacing

### 9.1 Grafo (Run R3-A, fixo)

`atrio` → (`emboscada` | `santuario_cura`) → (`combate_denso` | `altar_preco`) → `elite_guarda` → `camara_chefe` → portais para 4 e 5.

### 9.2 Leitura espacial por sala

| Modelo | Nome de sala [PROPOSTA] | Vestimenta | Colunas |
|---|---|---|---|
| `atrio` | Pátio da Bigorna | aberto; 1 bigorna central | 2; uma entre a Brasa e a entrada |
| `emboscada` | Corredor dos Foles | estreito, 3 ondas | 2 |
| `santuario_cura` | Forja Fria | arco baixo, braseiro único | 0 |
| `combate_denso` | Salão dos Cadinhos | largo; cadinhos suspensos ao fundo | 3, em triângulo |
| `altar_preco` | Bigorna que Envelhece | variante E1 quando sorteada | 0 |
| `elite_guarda` | Portão de Escória | o Baluarte bloqueia o eixo entre as colunas | 2 |
| `camara_chefe` | Coração da Forja | §5 | 4 |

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
A emboscada de 3 ondas sobe para 3–4; denso e elite ficam mais longos (tier 2). O santuário e o altar seguem 0–1.

## 10. Narrativa ambiental e checagem do Lore Freeze

**Pode:** ferramentas envelhecidas pela metade; bigornas; foles murchos; cinza suspensa; o braseiro da Forja Fria. Ferreiros **sem nome**.
**Verdade oculta [PROPOSTA, para o narrative-director]:** um rasgo cresceu aqui antes do Primeiro Selamento; o fogo envelheceu em um instante e os ferreiros não. Ninguém sabe o que forjavam.
**Fala de entrada [PROPOSTA]:** "Aqui a cinza não cai. Atire através dela e espere."

| Risco | Onde está hoje | Resolução |
|---|---|---|
| "Fosso das Cinzas" | código, Bestiário | **Fornalha Morta** (aprovado) |
| "fundição da Ordem", "erupção de Grau Especial", "mestres ferreiros jurados" | Bestiário | ferreiros sem nome; "Grau" é só dos Portadores; sem evento nomeado |
| "Mestra Oreth", "Mestre Berrin", espiral da Doutrina num cinzel | Bestiário (ganchos de espólio) | sai: Mestre nomeado e Doutrina em ruína (Art Bible §6.5) |
| "Voto de Ferro Calcinado" com inscrição legível, "Cidadela Baixa", "Doutrina do Guardião" | Bestiário | sai: texto legível e lugar nomeado |
| "Martelo Rachado do Mestre Ferreiro" com "selo de contenção inacabado" | Bestiário | sai: Selo resolvendo contenção (Inviolável VII, nomes §4.2) |
| "Núcleo de Cinza Primordial" | Bestiário, código | "Primordial" colide com a Maldição Primordial: vira registro sem esse adjetivo |
| fogo ativo como identidade | Bestiário (grelhas, fole) | forja morta (§3.2) |

**Veredito:** Lore Freeze OK com as trocas acima aplicadas.

## 11. Dados — `RegionDef fornalha_morta` (emenda Alpha, 2026-11-24; era `fosso_das_cinzas`)

```
RegionDef fornalha_morta               # decisão 6; era fosso_das_cinzas (migração na story-015)
  ordem              = 3                 # profundidade = 4
  tier               = 2
  d / a              = 2 / 0
  hp_mult / dmg_mult = 2.00 / 1.38       # Run F4-A (código: 2.00 / 1.35)
  fragmentos_chefe   = 1                 # Economia F3-A (corrigido em 2026-11-29)
  paleta             = &"fornalha"
  camera_zoom_sala   = 1.12
  posicao_arvore     = Vector2(0.50, 0.56)
  conexoes           = [&"margem_alagada", &"escarpas_suspensas"]   # eram costa_abissal, escarpas_copa_quebrada (emenda Alpha, 2026-11-24)
  mecanicas          = [&"cinza_parada"]
  arena_chefe        = &"fornalha_arena"
  chefe              = &"colosso_de_cinza"            # chefe_reino_3
  comuns             = [&"cinzeiro_faminto", &"brasa_errante", &"salamandra_forja"]
  guarda             = &"baluarte_de_cinza"
  camadas            = 5
  arena_escala       = 0.95
  chaves             = REGION_FORNALHA_NAME | REGION_FORNALHA_SUBTITLE | REGION_FORNALHA_HINT
```

**`CinzaParadaTuning`** [PROPOSTA]:

| Campo | Inicial | Faixa segura | O que quebra fora dela |
|---|---|---|---|
| `coluna_raio_px` | 110 | 80–150 | > 150: cobre o miolo; < 80: o projétil passa sem o jogador notar |
| `pausa_proj_s` | 0,80 | 0,50–1,20 | > 1,20: a coluna vira parede; < 0,50: sem efeito tático |
| `aviso_retomada_s` | 0,30 | 0,20–0,40 | < 0,20: retomada surpresa |
| `fator_lento_coluna` | 0,85 | 0,70–1,00 | < 0,70: a coluna vira armadilha |
| `max_suspensos` | 6 | 3–10 | > 10: risco de desempenho e de rajada ilegível |
| `colunas_por_modelo` | 2/2/3/2 | 1–4 | 4 em sala comum: miolo poluído |
| `coluna_recarga_s` (válvula) | 10 | 6–16 | < 6: válvula sem custo |
| `vida_rel` do Colosso | 1,15 | 1,00–1,25 | > 1,25: luta longa demais |

### 11.1 Fórmulas

**F-FM1. Tempo até o alvo.** `t = dist / v + pausa_proj_s × [cruza coluna `Firme` e é a 1ª pausa]`.
**Exemplo:** cuspe da Salamandra (`proj_velocidade_pxs` 365) a 600 px, cruzando uma coluna: `600 / 365 + 0,80 = 1,64 + 0,80 = 2,44 s`. Sem coluna, 1,64 s.
**F-FM2. Rajada empilhada (Ressonância).** `n_juntos = min(max_suspensos, disparos feitos dentro de pausa_proj_s)`. Com 1 disparo a cada 0,25 s: `floor(0,80 / 0,25) + 1 = 4` projéteis saem com até 0,25 s de diferença.
**F-FM3. Avanço da Bigorna na coluna.** `t_avanço = (L − l_col) / v + l_col / (0,5 × v)`. Ex.: L 620 px, trecho na coluna 220 px, v 1 033 px/s: `0,39 + 0,43 = 0,81 s` (sem coluna, 0,60 s).

## 12. Edge Cases

- **Projétil já suspenso quando a coluna é dispersa:** retoma no mesmo passo, sem aviso extra (a dispersão é o aviso).
- **Coluna cheia (`max_suspensos`):** o excedente atravessa; nenhum projétil é apagado.
- **Projétil suspenso com o atirador morto:** retoma normalmente.
- **`camara_limpa` com projéteis suspensos:** somem junto com a cinza (`Assentada`), sem dano.
- **Projétil que nasce dentro da coluna** (atirador dentro dela): não pausa (não "entrou").
- **Queda da Fornalha travada sobre a borda da coluna:** vale o centro do círculo.
- **Ponto fraco durante `TransicaoFase`:** descartado (R13-A.6).
- **Válvula acionada com a coluna já `Dispersa`:** sem efeito; a recarga não reinicia.
- **Hitstop:** pausas e recargas andam só em passos vivos.

## 13. Dependencies

| Sistema | Direção | O que este GDD usa / pede | Precisa citar este GDD? |
|---|---|---|---|
| `run-e-regioes.md` | upstream | `d`, `t`, `a`, filhos, multiplicadores, `frag_chefe` | sim |
| `camaras-e-ondas.md` | upstream | F1-A; **pede:** colunas como objeto de layout (WV13); estado `Assentada` no `camara_limpa` | sim |
| `combate-nucleo.md` | upstream | **pede:** pausa de projétil (sem dano, sem colisão, vida parada) | sim |
| `chefes.md` | upstream | **pede:** linha `chefe_reino_3` da R13-A; `vida_rel` 1,15; nomes exibidos; trecho lento do avanço | sim |
| `ia-de-inimigos-e-elites.md` | upstream | **pede:** padrão secundário; Salamandra para `lunge` | sim |
| `armas-das-doutrinas.md` | upstream | projéteis do jogador sujeitos à pausa (F-FM2) | sim |
| `efeitos-de-status.md` | upstream | Queimadura da poça da Brasa, se existir | sim |
| `bencaos-tradicoes.md` | upstream | níveis de bênção para o E1 | sim |
| `conteudo-orientado-a-dados.md` | upstream | **pede:** id `cinza_parada` e `CinzaParadaTuning` | sim |
| Eventos e segredos (45) | downstream | E1–E3, S1–S2 | sim (quando existir) |
| Art Bible / Pipeline visual | upstream | **pede:** linha da Fornalha na §4.4 | sim (art-director) |
| Bestiário / códex | downstream | limpeza do §10 | sim (narrative-director) |

## 14. Acceptance Criteria

- **AC-FM-01 (R-FM2):** **GIVEN** um projétil inimigo que entra numa coluna `Firme`, **WHEN** cruza a borda, **THEN** para por 48 passos, não causa dano nem colide e sua vida não corre; no passo 49 segue com a mesma velocidade.
- **AC-FM-02 (R-FM4):** **GIVEN** um projétil que já pausou, **WHEN** entra noutra coluna, **THEN** não pausa.
- **AC-FM-03 (R-FM2):** **GIVEN** um projétil do jogador, **WHEN** entra numa coluna, **THEN** pausa como o inimigo.
- **AC-FM-04 (R-FM6):** **GIVEN** 6 projéteis suspensos numa coluna, **WHEN** chega o 7º, **THEN** atravessa sem pausar.
- **AC-FM-05 (R-FM7):** **GIVEN** 2 projéteis suspensos, **WHEN** a válvula dispersa a coluna, **THEN** os 2 retomam no mesmo passo e a coluna volta a `Firme` em 600 passos.
- **AC-FM-06 (§4, WV12):** **GIVEN** o `RegionDef` de fábrica, **WHEN** a validação roda, **THEN** custos 1,0 / 1,5 / 2,0, guarda exclusivo, 2 padrões por espécie e nenhum padrão 1 repetido entre comuns.
- **AC-FM-07 (§5):** **GIVEN** `chefe_reino_3`, **WHEN** completa 8 padrões na Fase 1, **THEN** a ordem é 0,1,2,3,0,1,2,3, todos com preparo ≥ 0,72 s.
- **AC-FM-08 (§5):** **GIVEN** os dados de fábrica, **WHEN** o catálogo imprime, **THEN** Vida 1 610 e golpes 25/23/26/29.
- **AC-FM-09 (ponto fraco):** **GIVEN** a Queda da Fornalha travada com o centro numa coluna, **WHEN** o Colosso pousa, **THEN** `exposto` 90 passos, dano × 1,25, sem novo `exposto` por 720 passos.
- **AC-FM-10 (padrão de arena):** **GIVEN** um Avanço da Bigorna de 620 px com 220 px dentro de uma coluna, **WHEN** executa, **THEN** o trecho na coluna corre a metade da velocidade e o telégrafo não muda.
- **AC-FM-11 (Visual, BLOCKING):** **GIVEN** o jogo rodando na Fornalha, **WHEN** se captura cada camada da §6 no `atrio`, no `combate_denso` e na arena, **THEN** as capturas ficam em `production/qa/evidence/`, a paleta não tem luz quente no ambiente e um projétil suspenso é visível com o aviso de retomada.
- **AC-FM-12 (Playtest):** **GIVEN** 3 jogadores sem tutorial, **WHEN** terminam a Fornalha, **THEN** ≥ 2 usam uma coluna para atrasar um projétil de propósito e ≥ 1 jogador de Ressonância empilha disparos.
- **AC-FM-13 (Lore Freeze):** **GIVEN** os textos da zona, **WHEN** se busca "Fosso das Cinzas", "Oreth", "Berrin", "Cidadela Baixa", "Primordial" (fora das Maldições), "selo de contenção" e "Cratera" (emenda Alpha, 2026-11-24), **THEN** não há ocorrência fora de histórico.

## 15. Open Questions

1. **OQ-FM1 — Desempenho:** partículas imóveis em até 4 colunas + até 6 projéteis suspensos por coluna. Perfil numa máquina modesta antes de fixar `max_suspensos`. **NOT ASSESSED.**
2. **OQ-FM2 — E1 Bigorna que Envelhece:** as bênçãos têm nível? Se não, a troca vira "uma bênção nova da mesma Tradição, outra sai". Dono: `bencaos-tradicoes.md`.
3. **OQ-FM3 — Pactuável:** só com a opção C da R9-A. Recomendo não (opção B).
4. **OQ-FM4 — Vida do chefe:** 1 610 com `vida_rel` 1,15; depende da OQ-LB6. **Fechada (emenda Alpha, 2026-11-24, decisão 1):** 1 610.
5. **OQ-FM5 — Queimadura** existe no `efeitos-de-status.md`? Se não, a poça da Brasa só causa dano.
6. **OQ-FM6 — Troca de id** para `fornalha_morta`: história de código (nomes §7).
