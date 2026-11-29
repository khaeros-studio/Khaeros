# Reino 1 — Floresta dos Sussurros

> **Status**: Designed
> **Author**: level-designer (subagente) — 2026-11-22
> **Last Updated**: 2026-11-23 (criação; marco A2; segue o modelo de `reino-limiar-da-beira.md`) · 2026-11-24 (emenda Alpha: id `floresta_dos_sussurros`; Dados com `rastejador_espinho`; Vida do chefe fechada pela decisão 1)
> **Tipo**: GDD de reino (`design/levels/reino-<id>.md`, proposta Alpha §9.3)
> **Id de dado**: ~~`colina_raizes_profundas` (id novo proposto `floresta_sussurros`)~~ `floresta_dos_sussurros` (emenda Alpha, 2026-11-24; o id do código vira migração na story-015) · **Ordem**: 1 · **Profundidade**: 2 · `d` 1 · `t` 1 · `a` −1 (ramo seguro) · **Filhos**: 3
> **Canon level das invenções**: Under Review. Toda invenção deste documento é **[PROPOSTA]**. "Reino" só na interface; no texto do mundo, **zona**. Quem registra no repo Khaeros é o usuário.
> **Fontes**: `proposta-alpha.md` §9.3; `design/narrative/proposta-nomes-9-reinos.md` §1–§4, §7; `design/levels/novos-bosses-e-mapas.md` Mapa 1; `chefes.md` R4-A, R5-A, R7-A, R9-A, R11-A, R13-A, F7-A, F8-A; `camaras-e-ondas.md` F1-A, F2-A, F5-A, F7-A; `run-e-regioes.md` R3-A, R10-A, R12-A, F2-A, F4-A; `art-bible.md` §4.4, §4.5, §6.3–§6.5; `reino-limiar-da-beira.md` (modelo); cânone COMPILADO Nº 017 §2.4 e Combat Bible §5.8–§5.9.
> **Código lido (só leitura)**: `bioma_fauna.gd:5-151`, `catalogo_mapas_bosses.gd:138-466`, `arvore_dos_reinos.gd:66-83`, `padroes_de_chefe.gd:177-198`.

**Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada das 7 salas e da arena em `production/qa/evidence/`; playtest com veredito (≥ 3 jogadores; ≥ 2 de 3 dizem a regra da zona sem tutorial); revisão do CD; Lore Freeze OK (§10); testes gdUnit de AC-FS-01 a AC-FS-09 verdes; AC-FS-10 a AC-FS-12 aprovados.

---

## 1. Summary

A **Floresta dos Sussurros** é a primeira zona do ramo seguro. É uma floresta silenciosa onde fragmentos das Seis Vozes se sobrepõem sem nunca formar palavra. O perigo é a **desorientação**, não a podridão. A regra própria é o **Pólen que Repete** [PROPOSTA]: golpe inimigo que nasce dentro de uma nuvem de pólen volta uma vez como eco, mais fraco e telegrafado. A fauna junta o cânone (Espreitador da Névoa, Golem de Raízes) e duas espécies [PROPOSTA]. O chefe é o **Devorador de Sussurros**, uma Anomalia estática enraizada numa clareira.

> **Quick reference** — Camadas: 5 · Salas visitadas: 5 de 7 · Tempo: 2,5–5 min · Intensidade: 2 → 5 · Regra: `polen_que_repete` · Chefe: `chefe_reino_1` (não pactuável)

## 2. Overview

O jogador chega aqui depois do Limiar, escolhendo este portal em vez do Veio. A Floresta é mais branda nos números (`hp_mult` 1,35, `dmg_mult` 1,14) e mais exigente na leitura do espaço: ela ensina a escolher **onde lutar**. Cada sala de combate tem 2–3 nuvens de pólen. Dá para lutar dentro delas, mas cada golpe inimigo ali se repete. A sala de elite apresenta o Golem de Raízes. A câmara do chefe junta as lições: lajes antigas (onde o chão não escuta) e bolsões que o jogador precisa dissipar. Paga `frag_chefe` = 1 (Run F2-A).

**Confirmado pela inspeção do código:** índice 1 em `arvore_dos_reinos.gd` (nome "Colina das Raízes Profundas", rank "C+", conexão `[3]`); 3 comuns + 1 guarda em `bioma_fauna.gd` (`rastejador_espinho`, `esporo_errante`, `louva_raizes`, guarda `tronco_espinhoso`); arena completa em `catalogo_mapas_bosses.gd` (5 lajes, 4 bolsões, 3 "runas de vento", sensor de raízes, pulso de esporos a cada 360 passos). O Rastejador e o Louva-Raízes usam o mesmo `lunge`. Não há regra de zona fora da arena.

**Proposta deste GDD:** regra para as salas (§3), troca de nomes e 2º padrão da fauna (§4), nomes exibidos e Vida do chefe (§5), paleta (§6), eventos (§8) e o `RegionDef` (§11).

## 3. Identidade e regra mecânica própria

### 3.1 Identidade

- **Emoção-alvo:** quietude tensa; a dúvida "ouvi isso mesmo?".
- **Uma frase:** *o silêncio aqui nunca é total, e o que acontece, acontece duas vezes.*
- **Âncora canônica:** o que se ouve na Floresta são fragmentos das Seis Vozes, sobrepostos e nunca completos (Nº 017 §2.4). A floresta é território de aquecimento antes do Rito.
- **O que só existe aqui:** o espaço repete. A ameaça não se esconde; ela volta.

### 3.2 Por que esta regra, e não a do código

O sensor de raízes e o pulso de esporos são ótimos **na arena**, com um chefe parado no centro. Espalhados por 5 salas, o sensor puniria todo movimento e cansaria. A regra das salas precisa ser leve e legível. A do código fica no chefe (§5).
**Diferença para o Limiar:** a Fenda Calma conta **mortes** (o jogador escolhe onde matar). O Pólen repete **golpes inimigos** (o jogador escolhe onde lutar). A OQ-LB2 do Limiar cita um "Eco Inacabado" como alternativa rejeitada lá; se ela for adotada no Limiar, esta regra precisa mudar (OQ-FS1).

### 3.3 Regra: **Pólen que Repete** [PROPOSTA] (id de mecânica `polen_que_repete`)

**R-FS1. Nuvem.** Uma nuvem de pólen é uma área de borda orgânica (raio `nuvem_raio_px`). Não bloqueia movimento nem projéteis, não é atingível. Nasce nas âncoras do layout de cada sala de combate (`nuvens_por_modelo`), a `≥ margem_seguranca_px` (180) da entrada e das portas e a `≥ r_pilar + 92` dos pilares. Sem âncora válida, não nasce (aviso `FS-NUVEM-OMITIDA`). Não consome RNG.

**R-FS2. Eco.** Quando um inimigo **executa** um golpe cuja origem de telégrafo está dentro de uma nuvem `Ativa` (centro, para círculo e anel; base, para setor e retângulo), o golpe se repete **uma vez**, mesmo lugar e mesma direção, `eco_atraso_s` depois, com `eco_dano_frac` do dano.

**R-FS3. Telégrafo do eco.** Forma do original, crescendo durante todo o `eco_atraso_s` (≥ 0,6 s), no canal de telégrafo. Proposta: preenchimento a 60% e contorno a 100% (pedido ao `telegrafos.md`).

**R-FS4. Limites.** Eco não ecoa. Golpe do jogador e da Maldição aliada não ecoa. Teto de `max_ecos_vivos` (3); o 4º é descartado.

**R-FS5. Dissipar.** Um círculo do Selo plantado com o centro dentro da nuvem a apaga por `nuvem_recarga_s` e cancela os ecos pendentes dela. O Esporo Errante, ao morrer fora de uma nuvem, cria uma nuvem pequena (`nuvem_morte_raio_px`, `nuvem_morte_s`).

**R-FS6. Câmara do chefe.** O eco **não vale** lá (legibilidade; Chefes R13-A.2). Valem o sensor e o pulso de pólen (§5).

**R-FS7. Estados da nuvem.**

| Estado | Entra quando | Sai para |
|---|---|---|
| `Ativa` | montagem da sala; fim de `Apagada` | `Apagada` (círculo do Selo); `Extinta` (`camara_limpa`) |
| `Apagada` | círculo do Selo com centro dentro | `Ativa` após `nuvem_recarga_s` |
| `Passageira` | nuvem pequena do Esporo | `Extinta` após `nuvem_morte_s` |
| `Extinta` | `camara_limpa` da sala | — (fim; ecos pendentes cancelados) |

**Por que esta regra** (pilares):
- **Profundidade:** três respostas válidas: lutar fora das nuvens, gastar um círculo para limpar, ou puxar o inimigo para fora. A Lâmina sente mais (luta colada); a Ressonância pode atirar de fora.
- **Identidade:** o sussurro que repete, do cânone, vira regra sem tocar na cosmologia.
- **Ensino:** no `atrio` (1 onda, 3 inimigos), 2 nuvens longe da entrada: o primeiro eco acontece com pouca pressão.

## 4. Fauna e encontros

### 4.1 Espécies

| Espécie (id proposto · id atual) | Tipo | Patamar | Custo | Papel |
|---|---|---|---|---|
| ~~**Espreitador da Névoa** (`espreitador_da_nevoa` · `rastejador_espinho`)~~ | ~~cânone~~ | ~~1~~ | ~~1,0~~ | ~~emboscador da família Espreitador~~ — sai: repetia o Espreitador da Fenda do Veio (emenda fauna exclusiva, 2026-11-24) |
| **Rastejador de Espinho** (`rastejador_espinho`) (emenda fauna exclusiva, 2026-11-24) | [PROPOSTA] | 1 | 1,0 | emboscador rasteiro: corpo baixo de raiz trançada e espinho, parado sob o musgo; só o sussurro o denuncia. Ataca em linha e eriça os espinhos quando o jogador cola |
| **Esporo Errante** (`esporo_errante`) | [PROPOSTA] | 1 | 1,5 | atirador; ao morrer, alimenta a regra |
| **Louva-Raízes** (`louva_raizes`) | [PROPOSTA] | 2 | 2,0 | bruto de média distância |
| ★ **Golem de Raízes** (`golem_de_raizes` · `tronco_espinhoso`) | cânone | 3 | guarda | lento (cânone: velocidade 4); pode reaproveitar a arte do Tronco Espinhoso |

### 4.2 Padrões (≥ 2 por espécie)

Padrão 1 = código (`bioma_fauna.gd`). Padrão 2 = [PROPOSTA] (campo de padrão secundário pedido ao `ia-de-inimigos-e-elites.md`).

| Espécie | Padrão 1 | Padrão 2 [PROPOSTA] |
|---|---|---|
| ~~Espreitador da Névoa~~ | ~~`lunge` — Investida Furtiva, preparo 0,48 s~~ | ~~**Sumir no Pólen** (`shadow_blink`, variante lateral), preparo 0,50 s~~ |
| Rastejador de Espinho (emenda fauna exclusiva, 2026-11-24) | `lunge` — **Investida Rasteira**: retângulo 70 × 240 px, preparo 0,48 s; telégrafo: os espinhos do dorso deitam para trás e o sussurro corta | **Espinhos Eriçados**: círculo r 110 px, `perto` (≤ 120 px), preparo 0,60 s; telégrafo: o corpo incha e os espinhos abrem em leque. Sem teleporte: sumir e reaparecer é só do Espreitador da Fenda (Veio) |
| Esporo Errante | `acelerado`, preparo 0,66 s | **Nuvem Passageira** ao morrer (R-FS5) |
| Louva-Raízes | `strike` — golpe de braços dobrados, preparo 0,60 s **(troca o `lunge` do código, que repetia o Espreitador)** | `lunge` curto de 140 px depois de 2 golpes que erram |
| Golem de Raízes ★ | `quake` — Punho de Pedra, preparo 0,82 s | **Raízes que Seguram**: anel de 120–260 px que prende 0,6 s, preparo 0,75 s |

Todo preparo ≥ 0,48 s (mínimo 0,4 s).

### 4.3 Matriz de ondas por orçamento (Câmaras F1-A, `d` 1, `t` 1)

| Sala | `p` | Orçamento/onda | Ondas | Exemplo (custo) | Nuvens |
|---|---|---|---|---|---|
| `atrio` | 0 | 3,50 | 1 | 2 Rastejadores + 1 Esporo (3,5) | 2 |
| `emboscada` | 1 | 3,30 | 2 | onda 1: 3 Rastejadores nascendo perto (3,0); onda 2: 1 Louva + 1 Rastejador (3,0) | 3 |
| `combate_denso` | 2 | 6,89 | 2 | 1 Esporo + 2 Rastejadores + 1 Louva (5,5) | 3 |
| `elite_guarda` | 3 | 4,96 / guarda + 3,10 | 2 | onda 1: 2 Rastejadores + 1 Louva (4,0); última: Golem + 1 Esporo + 1 Rastejador (2,5) | 2 |

(emenda fauna exclusiva, 2026-11-24) Na matriz, "Espreitador" passou a "Rastejador" (mesmo custo 1,0). Onde §9.2 (`emboscada`: "o Espreitador some no pólen") e §11 (`&"espreitador_da_nevoa"`) citam a espécie, leia **Rastejador de Espinho** / `rastejador_espinho`; na `emboscada`, ele se esconde no musgo em vez de sumir. Arte: reaproveita o atlas `mal_rastejador_espinho`, já exclusivo da Floresta. O Espreitador da Névoa continua no cânone, fora do Alpha.
Pilar(es): Identidade — Evidência de conclusão: nenhum padrão de teleporte na fauna da Floresta; grep sem "Espreitador da Névoa" fora de texto riscado.

Vida = `vida_base × 1,35 × (1 + 0,05 p)` (Run F4-A). Exemplo: Louva-Raízes (48) no `combate_denso`: `round(48 × 1,35 × 1,10) = 71`.

## 5. Chefe — **Devorador de Sussurros** (`chefe_reino_1`)

- **O que é [PROPOSTA]:** Anomalia que criou raízes na clareira e se alimenta do eco das vozes. Patamar 4 — Chefe de Zona. O id do código `devorador_coroa_espinhos` continua até a história de troca de ids.
- **Estático:** `EnemyDef.estatico = true` (Chefes R4-A).
- **Vida:** `round(700 × vida_rel × hp_mult)` = `round(700 × 0,85 × 1,35) = 803` (Chefes F8-A; `vida_rel` 0,85 [PROPOSTA]: estático, frágil fora da casca). O código tem 1 250, o doc de mapas 1 850. ~~Depende da OQ-LB6 (o chefe multiplica pela `hp_mult`?).~~ Fechado (emenda Alpha, 2026-11-24, decisão 1): o chefe multiplica pela `hp_mult` da Run F4-A; vale **803**.
- **Dano** (Chefes F7-A, `dmg_mult` 1,14): 17 / 20 / 21 / 24; projétil 14.
- **Ciclo fixo 0 → 1 → 2 → 3** (R4-A). Ids do código; nomes exibidos novos por chave:

| # | id | Nome exibido [PROPOSTA] | Forma | `exec` | Preparo | Recarga | `dano_mult` | proj F1→F2 | Leitura e punição |
|---|---|---|---|---|---|---|---|---|---|
| 0 | `miragem_esporos` | Miragem de Pólen | círculo | `onda_terreno` | 0,78 s | 1,25 s | 0,95 | 4→6 | marca as lajes perto do jogador; força a troca |
| 1 | `chicote_agulhas` | Chicote de Agulhas | retângulo | `leque_proj` | 0,60 s | 1,10 s | 1,10 | 3→5 | sair do eixo; punir na recarga |
| 2 | `aperto_devorador` | Aperto de Raízes | anel | `pulso_sismico` | 0,75 s | 1,30 s | 1,15 | 6→10 | **padrão de arena** |
| 3 | `fissura_coroa` | Fissura do Sussurro | setor | `rajada_espiral` | 0,90 s | 1,60 s | 1,30 | 8→12 | núcleo à mostra depois do golpe |

- **Fase 2** (`limiares_fase` [0,50], R7-A): transição de 30 passos; recargas × 0,60; `variante_f2` só na quantidade de projéteis; preparo não encurta; pulso de pólen × 0,75.
- **Mecânica de arena** (tabela da R13-A, já aprovada): sensor de raízes (contínuo) e pulso de pólen (6,0 s; telégrafo 1,0 s).
  - **Padrão de arena — 2:** fora das lajes, a mira trava na posição marcada pelo sensor; numa laje, na última posição vista.
  - **Ponto fraco:** dissipar um bolsão com um **Respiradouro de Pedra** [PROPOSTA; no código, "runa de vento"] com o chefe em `Recuperacao` → `exposto` 1,5 s, dano × 1,25, recarga 12 s.
- **`ArenaDef floresta_arena`** (código como partida): clareira 2800 × 1760, zoom 1,08, 5 lajes, 4 bolsões, 4 obstáculos de borda, 3 respiradouros, portal norte.

```text
      0          700        1400        2100       2800
   0  +---------------------[PORTAL]---------------------+
 280  |  ~ raízes ~       (respiradouro N 1400,280)        |
 520  |      [L4 1020,520]                [L5 1780,520]    |
 720  |   (B-NO 960,720)                  (B-NE 1840,720)  |
 880  | (resp. O 690,880)  * DEVORADOR 1400,880 * (resp. L 2110,880)
 980  |   [L2 860,980]                    [L3 1940,980]    |
1220  |   (B-SO 1040,1220)                (B-SE 1760,1220) |
1420  |                    [L1 1400,1420]                   |
1500  |                    P = 1400,1500                    |
1760  +----------------------------------------------------+
  [Ln] laje antiga   (B-xx) bolsão de pólen   * estático *
```

- **Desfecho:** Morto (sempre). **Pactuável: não** (Chefes R9-A, opção B recomendada; a confirmar).
- **Espólios** (R11-A): `fragmentos` = `frag_chefe` 1; `registro` "Devorador de Sussurros". Núcleo de Espinho e Casca Espinhosa do código não têm consumidor: viram registro.

## 6. Atmosfera e camadas

**Paleta [PROPOSTA, para o art-director]** (a Art Bible §4.4 não tem linha para a Floresta):

| Elemento | Valor | Nota |
|---|---|---|
| Matiz (névoa/ar) | verde-musgo dessaturado `#3B4943` | do doc de mapas |
| Luz-chave | feixes de **Luz Estável** `#C9D1B0`, diagonais, ≤ 20% de opacidade, fora do chão | frestas onde o Fluxo fica estável (nomes §4.3) |
| Sombra | `#0B120E` | — |
| Contraste | baixo-médio | — |
| Acentos | magenta raro (corpos e núcleo do chefe, L* ≤ 70); pólen amarelo-musgo `#8F9A6A`, L* ≤ 45 | nunca osso (é das Maldições e do jogador); nunca dourado no ambiente |

| Camada (Art Bible §6.3) | Conteúdo |
|---|---|
| Fundo / teto de névoa | 2 faixas verde-musgo; copas em mancha chapada |
| Névoa distante | troncos retos cortados pela névoa |
| Parede e borda | muralha de raízes entrelaçadas; troncos ocos; feixes de Luz Estável |
| Chão | turfa fria `#1A241E` (L* 22–34); lajes L* ~36; textura só na borda |
| Objetos | casca petrificada (3 px, bloqueia), tocos, marcos de pedra lascada |
| Primeiro plano | folhas e raízes em mancha de tinta, ≤ 15% da tela |
| Partículas | pólen lento em deriva lateral; nuvens de borda orgânica, nunca círculo fechado |
| Luz | feixes aditivos ≤ 20%, só fora do chão de combate |

Implementação com o technical-artist. Nenhuma API citada aqui. Orçamento de partículas: **NOT ASSESSED** (igual à OQ-LB8).

## 7. Música e ambiência

| Momento | Música / som [PROPOSTA] | Gancho de jogo |
|---|---|---|
| Entrada da zona | vento baixo; sussurro sobreposto a −24 LUFS; nenhuma melodia por 4 s | `reino_entrou(1)` |
| Combate (int. 2–3) | 92 BPM, madeira seca, cordas graves abafadas | 1ª onda |
| Combate (int. 4) | + coro sem palavras, em camadas defasadas | `combate_denso`, elite |
| Jogador entra numa nuvem | sussurro +3 dB com um 2º canal defasado | posição × nuvem |
| Eco dispara | o som do golpe original repete com passa-baixa | R-FS2 |
| Chefe | + sopros graves dissonantes; zumbido térreo proporcional ao sensor | `camara_chefe` |
| Fase 2 | o coro para por 1 s e volta um tom acima | `TransicaoFase` |
| Câmara limpa | música recua para ambiência em 2 s; o sussurro fica | `camara_limpa` |

Barramento `bus_amb_floresta` (troca do `bus_amb_colina` do doc de mapas). Todo cue tem par visual.

## 8. Eventos e segredos (≥ 3 tipos)

Pedido ao sistema 45 (Eventos e segredos, sem GDD). Todos [PROPOSTA].

| # | Tipo | Sala | O que acontece | Risco / recompensa | Âncora canônica |
|---|---|---|---|---|---|
| E1 | Variante pacífica | `santuario_cura` | **Santuário do Sussurro**: o sussurro para na soleira; uma fonte de luz | identidade; regra da sala sem mudança | Santuário do Sussurro (Combat Bible §5.9) |
| E2 | Escolha | `atrio` (quando limpo) | **A Voz que Responde**: uma voz repete um argumento e o contrário. Escutar até o fim exige 8 s parado | +1 Fragmento; custo: a próxima sala de combate tem +1 nuvem | Seis Vozes (Nº 017 §2.4) |
| S1 | Segredo de posição | `atrio` | laje deslocada na borda; ficar 3 s parado nela, sala limpa, abre uma passagem baixa | urna com Fragmentos + registro | lajes com sulcos (doc de mapas) |
| S2 | Segredo de domínio | `elite_guarda` | vencer o Golem sem nenhum eco acertar o jogador | registro do Golem com nota extra | Golem de Raízes (cânone) |
| S3 | Segredo de som | qualquer sala | sussurro posicional vindo de um ponto fixo da parede; golpe pesado ali revela um nicho vazio | registro "Nicho Vazio"; nada pessoal | ausências (Art Bible §6.5) |

## 9. Layout e pacing

### 9.1 Grafo (Run R3-A, fixo)

`atrio` → (`emboscada` | `santuario_cura`) → (`combate_denso` | `altar_preco`) → `elite_guarda` → `camara_chefe`.

### 9.2 Leitura espacial por sala

| Modelo | Nome de sala [PROPOSTA] | Vestimenta | Nuvens |
|---|---|---|---|
| `atrio` | Clareira da Entrada | aberta; 2 troncos de borda | 2, longe da entrada |
| `emboscada` | Trilha Estreita | corredor entre raízes; ~~o Espreitador some no pólen~~ o Rastejador de Espinho se esconde no musgo (emenda Alpha, 2026-11-24) | 3 |
| `santuario_cura` | Santuário do Sussurro | arco baixo, uma fonte de luz | 0 |
| `combate_denso` | Baixada das Vozes | larga; nuvens em triângulo: escolher onde lutar | 3 |
| `altar_preco` | Laje das Raízes | anel de troncos | 0 |
| `elite_guarda` | Círculo de Troncos | o Golem prende no anel perto das nuvens | 2 |
| `camara_chefe` | Clareira do Devorador | §5 | bolsões da arena |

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

## 10. Narrativa ambiental e checagem do Lore Freeze

**Pode (Art Bible §6.5):** lajes com sulcos gastos, sem texto; marcos de pedra lascada; troncos ocos; nicho vazio; folhas varridas no Santuário.
**Verdade oculta [PROPOSTA, para o narrative-director]:** alguém tentou calçar a clareira antes que as raízes a tomassem. Ninguém sabe quem.
**Fala de entrada [PROPOSTA]:** "Pise nas lajes antigas. Aqui o chão escuta, e o que ele ouve, repete."

| Risco | Onde está hoje | Resolução |
|---|---|---|
| "Coroa" (realeza) | nome do chefe, golpe "Fissura da Coroa", subtítulo do código | Devorador de Sussurros; Fissura do Sussurro |
| "Colina das Raízes Profundas", "floresta apodrecida" | código e doc de mapas | nome canônico; tom de silêncio |
| "runa" (sugere escrita) | interativos do código | Respiradouro de Pedra |
| Seis Vozes com conteúdo | — | só som, sem palavras; nenhuma "sexta voz perdida" (Inviolável V) |
| Cratera, Mestres, Doutrina em ruína | — | nenhuma ocorrência |

**Veredito:** Lore Freeze OK com as trocas acima aplicadas nos textos e chaves.

## 11. Dados — `RegionDef floresta_dos_sussurros` (emenda Alpha, 2026-11-24; era `colina_raizes_profundas`)

```
RegionDef floresta_dos_sussurros       # decisão 6; era colina_raizes_profundas (migração na story-015)
  ordem              = 1                 # profundidade = 2
  tier               = 1
  d / a              = 1 / -1
  hp_mult / dmg_mult = 1.35 / 1.14       # Run F4-A (código: 1.35 / 1.15)
  fragmentos_chefe   = 1                 # Economia F3-A (corrigido em 2026-11-29)
  paleta             = &"floresta"
  camera_zoom_sala   = 1.12
  posicao_arvore     = Vector2(0.24, 0.72)
  conexoes           = [&"fornalha_morta"]                # era fosso_das_cinzas (emenda Alpha, 2026-11-24)
  mecanicas          = [&"polen_que_repete"]          # sala; arena usa rastreamento_por_vibracao, pulso_esporos_periodico
  arena_chefe        = &"floresta_arena"
  chefe              = &"devorador_coroa_espinhos"    # chefe_reino_1
  comuns             = [&"rastejador_espinho", &"esporo_errante", &"louva_raizes"]   # era espreitador_da_nevoa (emenda Alpha, 2026-11-24)
  guarda             = &"golem_de_raizes"
  camadas            = 5
  arena_escala       = 0.95
  chaves             = REGION_FLORESTA_NAME | REGION_FLORESTA_SUBTITLE | REGION_FLORESTA_HINT
```

**`PolenTuning`** [PROPOSTA]:

| Campo | Inicial | Faixa segura | O que quebra fora dela |
|---|---|---|---|
| `eco_atraso_s` | 0,90 | 0,60–1,20 | < 0,60: abaixo do mínimo de mecânica; > 1,20: perde o vínculo com a origem |
| `eco_dano_frac` | 0,50 | 0,30–0,60 | > 0,60: a nuvem vira "proibida", sem escolha |
| `nuvens_por_modelo` | 2/3/3/2 | 0–4 | 4: o miolo some |
| `nuvem_raio_px` | 135 | 100–160 | > 160: fecha corredores |
| `nuvem_recarga_s` | 12 | 8–20 | < 8: limpar não vale o círculo |
| `nuvem_morte_raio_px` / `_s` | 80 / 6 | 60–110 / 4–10 | > 110: o Esporo cobre a sala |
| `max_ecos_vivos` | 3 | 2–5 | > 5: tela poluída |

### 11.1 Fórmulas

**F-FS1. Dano do eco.** `dano_eco = round(dano_golpe × eco_dano_frac)`, com `dano_golpe` já com `dmg_mult` e Modificadores. Faixa no reino: 3–12.
**Exemplo:** Louva-Raízes, dano base 10 (`9 + índice 1`, `bioma_fauna.gd:118`) × 1,14 = 11,4 → 11; eco `round(5,5) = 6`.
**F-FS2. Ecos esperados por sala (playtest).** `ecos ≈ golpes_inimigos_em_nuvem`, teto `max_ecos_vivos` simultâneos. Alvo: 2–6 ecos no `combate_denso`.

## 12. Edge Cases

- **Telégrafo que cruza a borda da nuvem:** vale a origem (R-FS2). Origem dentro = ecoa.
- **Inimigo morre antes do eco:** o eco dispara mesmo assim (é da nuvem).
- **Nuvem apagada durante o atraso:** o eco é cancelado e o telégrafo some no mesmo passo.
- **4º eco simultâneo:** descartado.
- **`camara_limpa` com eco pendente:** todas as nuvens vão a `Extinta`; ecos cancelados sem dano.
- **Esporo morre dentro de uma nuvem:** não cria nuvem nova.
- **Jogador em esquiva quando o eco dispara:** invulnerável, como qualquer telégrafo.
- **Segredo S1 com inimigo vivo:** o contador só corre com a sala limpa.
- **Hitstop:** atraso do eco e recargas andam só em passos vivos.

## 13. Dependencies

| Sistema | Direção | O que este GDD usa / pede | Precisa citar este GDD? |
|---|---|---|---|
| `run-e-regioes.md` | upstream | `d`, `t`, `a`, filhos, multiplicadores, `frag_chefe` | sim |
| `camaras-e-ondas.md` | upstream | F1-A; **pede:** nuvens como objeto de layout (WV13), estado `Extinta` no `camara_limpa` | sim |
| `chefes.md` | upstream | R4-A, R5-A, R13-A; **pede:** `vida_rel` 0,85, nomes exibidos, pactuável = não | sim |
| `ia-de-inimigos-e-elites.md` | upstream | **pede:** padrão secundário; Louva para `strike` | sim |
| `telegrafos.md` | upstream | **pede:** visual do eco | sim |
| `selo-e-fluxo.md` | upstream | **pede:** evento de plantio do círculo com posição | sim |
| `conteudo-orientado-a-dados.md` | upstream | **pede:** id `polen_que_repete` e `PolenTuning` | sim |
| Eventos e segredos (sistema 45) | downstream | E1–E2, S1–S3 | sim (quando existir) |
| Art Bible / Pipeline visual | upstream | **pede:** linha da Floresta na §4.4 | sim (art-director) |
| Bestiário / códex | downstream | nomes e textos do §10 | sim (narrative-director) |
| `reino-limiar-da-beira.md` | upstream | modelo; OQ-LB2 e OQ-LB6 | não |

## 14. Acceptance Criteria

- **AC-FS-01 (R-FS2):** **GIVEN** um ~~Espreitador~~ Rastejador de Espinho (emenda fauna exclusiva, 2026-11-24) com origem de telégrafo dentro de uma nuvem `Ativa`, **WHEN** o golpe executa, **THEN** um eco com a mesma forma dispara 54 passos depois com `round(dano × 0,5)` e não gera outro eco.
- **AC-FS-02 (R-FS2):** **GIVEN** um golpe com origem fora de toda nuvem, **WHEN** executa, **THEN** nenhum eco é criado.
- **AC-FS-03 (R-FS5):** **GIVEN** um eco pendente, **WHEN** o jogador planta um círculo com centro na nuvem, **THEN** o eco é cancelado no mesmo passo e a nuvem fica `Apagada` por 720 passos.
- **AC-FS-04 (R-FS4):** **GIVEN** 3 ecos pendentes, **WHEN** um 4º seria criado, **THEN** é descartado.
- **AC-FS-05 (R-FS6):** **GIVEN** a câmara do chefe, **WHEN** um golpe executa dentro de um bolsão, **THEN** nenhum eco é criado.
- **AC-FS-06 (§4, WV12):** **GIVEN** o `RegionDef` de fábrica, **WHEN** a validação roda, **THEN** custos 1,0 / 1,5 / 2,0, guarda exclusivo, 2 padrões por espécie e nenhum padrão 1 repetido entre comuns.
- **AC-FS-07 (§5):** **GIVEN** `chefe_reino_1`, **WHEN** completa 8 padrões na Fase 1, **THEN** a ordem é 0,1,2,3,0,1,2,3 e todos têm preparo ≥ 0,60 s.
- **AC-FS-08 (§5, F7-A/F8-A):** **GIVEN** `dano_ref_chefe` 16 e os dados de fábrica, **WHEN** o catálogo imprime, **THEN** golpes 17/20/21/24 e Vida 803.
- **AC-FS-09 (§5, ponto fraco):** **GIVEN** o chefe em `Recuperacao`, **WHEN** um respiradouro dissipa um bolsão ativo, **THEN** `exposto` por 90 passos, dano × 1,25, sem novo `exposto` por 720 passos.
- **AC-FS-10 (Visual, BLOCKING):** **GIVEN** o jogo rodando na Floresta, **WHEN** se captura cada camada da §6 no `atrio`, no `combate_denso` e na arena, **THEN** as capturas ficam em `production/qa/evidence/`, nenhuma nuvem forma círculo fechado e nenhum telégrafo fica coberto.
- **AC-FS-11 (Playtest):** **GIVEN** 3 jogadores sem tutorial, **WHEN** terminam a Floresta, **THEN** ≥ 2 descrevem a regra ("o golpe repete no pólen") e ≥ 1 limpa ou evita uma nuvem de propósito; duração mediana 2,5–5 min.
- **AC-FS-12 (Lore Freeze):** **GIVEN** os textos da zona, **WHEN** se busca "Coroa", "Colina das Raízes", "runa" e "apodrecida", **THEN** não há ocorrência fora de histórico.

## 15. Open Questions

1. **OQ-FS1 — Sobreposição com o Limiar:** se a OQ-LB2 adotar o "Eco Inacabado" no Limiar, esta regra repete a ideia. Alternativa aqui: **Raiz que Escuta** leve nas salas (o sensor só na elite). Recomendo manter o Pólen e a Fenda no Limiar.
2. **OQ-FS2 — Ordem do Rito:** o cânone põe a Floresta antes do Guardião do Rito; aqui Floresta e Veio são irmãos. Aceitar no Alpha? (CD)
3. **OQ-FS3 — Visual do eco:** 60% de preenchimento basta? (Telégrafos, art-director)
4. **OQ-FS4 — Vida do chefe:** 803 (F8-A) × 1 250 (código) × 1 850 (doc de mapas); depende da OQ-LB6. **Fechada (emenda Alpha, 2026-11-24, decisão 1):** 803.
5. **OQ-FS5 — E2 "A Voz que Responde"** toca as Seis Vozes: o narrative-director aprova uma cena sem palavras?
6. **OQ-FS6 — Troca de id** para `floresta_sussurros`: história de código à parte (nomes §7).
