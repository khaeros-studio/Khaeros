# Oficina de Reforja

> **Status**: Approved (emenda Alpha aprovada pelo usuário em 2026-11-22)
> **Author**: game-designer (Vertical Slice); economy-designer (emenda Alpha)
> **Created**: 2026-11-18
> **Last Updated**: 2026-11-22 (emenda Alpha: catálogo trocado pelas 6 melhorias canônicas — Vigor, Ímpeto, Fluxo Profundo, Fôlego, Juramento, Recusa; custos do cânone, total 350; F1 por lista de custos; F4 runs até completar; save `versao 2` com migração por reembolso; ACs revistos e AC-OR-16 a AC-OR-20; Open Questions); 2026-11-18 (criação)
> **Sistema**: #22 · Category: `Progression` · Priority: `Vertical Slice` → alvo Alpha
> **Implements Pillar**: P2 *A Beira cobra*; P4 *Ritual, não pressão*

## Summary

~~A **Oficina de Reforja** é o sistema de metaprogresso permanente entre runs onde o jogador gasta **Fragmentos de Eco da Beira** acumulados na `Economia de Fragmentos` para comprar melhorias permanentes no perfil (`Save`). Na Vertical Slice, oferece 5 melhorias iniciais (**Têmpera Vital**, **Passada Firme**, **Fio Afiado**, **Reserva de Esquiva** e **Canalização do Selo**) que injetam modificadores com fonte `meta:reforja_*` no sistema de `Modificadores e atributos` no início de cada run, com suporte a **reembolso/reset gratuito** integral a qualquer momento no Campus.~~

**(emenda Alpha, 2026-11-22)** A **Oficina de Reforja** é o metaprogresso permanente entre runs. O jogador gasta **Fragmentos de Eco da Beira** (`Economia de Fragmentos`) em melhorias salvas no perfil (`Save`). Oferece as **6 melhorias canônicas** (`Khaeros/packages/combat-rules/src/arenaContent.ts:203-210`): **Vigor do Juramento**, **Ímpeto da Doutrina**, **Fluxo Profundo**, **Fôlego da Beira**, **Juramento Renovado** e **Recusa dos Que Ficam**. Cada uma vira um modificador com fonte `meta:reforja_<id>` no começo da run. O reset é gratuito e devolve tudo, a qualquer momento no Campus.

> **Quick reference** — Layer: `Progression` · Priority: `Vertical Slice` (alvo Alpha) · Key deps: `Economia de Fragmentos, Modificadores e atributos, Save e perfil, Conteúdo orientado a dados, Campus (hub), Bênçãos (Tradições), Combate núcleo, Selo`

## Overview

No MVP, os Fragmentos de Eco da Beira apenas acumulavam em memória (`economia-de-fragmentos.md`). Na Vertical Slice, a **Oficina de Reforja** fecha o ciclo econômico (faucet → sink) e dá sentido ao retorno ao Campus: cada descida — mesmo uma derrota após limpar algumas câmaras — aproxima o Iniciado de uma melhoria tangível.

- ~~**5 melhorias permanentes iniciais:** cobrem sobrevivência, mobilidade, dano geral, esquiva e dano de Selo, sem criar escolhas falsas (todas têm impacto direto e legível no loop de combate).~~
- ~~**Custo progressivo em Fragmentos:** cada nível comprado aumenta o custo do próximo nível de forma previsível, totalizando **380 Fragmentos** para maximizar todas as 5 melhorias (~16 a 24 runs no Limiar, alinhado à projeção de `economia-de-fragmentos.md` F3).~~
- **(emenda Alpha, 2026-11-22) 6 melhorias permanentes canônicas:** Vida, dano geral, dano do Selo (círculo), esquiva, troca de ofertas de bênção e recusa da morte. Duas delas (Juramento e Recusa) não dão número de dano: dão **escolha** e **margem de erro**. Sai a Passada Firme (o cânone não tem melhoria de velocidade).
- **(emenda Alpha, 2026-11-22) Custo progressivo do cânone:** cada nível custa mais que o anterior. Total para maximizar tudo: **350 Fragmentos**, 17 níveis. É o mesmo total que a `economia-de-fragmentos.md` F3/F3-P já usa ("350 no total, baseline §57.2"). Leva ≈ 13 vitórias com renda esperada, 12 a 24 nos extremos (F4).
- **Reset gratuito (reembolso integral):** seguindo **P4 (*Ritual, não pressão*)**, o jogador pode zerar todas as melhorias da Oficina no Campus e receber **100% dos Fragmentos gastos** de volta, permitindo experimentar builds diferentes sem punição nem grind extra.
- **Integração limpa:**
  - **Economia de Fragmentos:** debita via `gastar(custo, motivo)` e devolve no reset.
  - **Modificadores e atributos:** no início de cada run, aplica cada melhoria com nível > 0 usando fonte `meta:reforja_<id>`.
  - **Save e perfil:** implementa `PortaDeSecao` (`ler(dados)` / `escrever()`) persistindo na seção `[oficina]` de `user://perfil.cfg`.

**Fantasia do jogador (MDA — Progression, Autonomy, Competence):** Sentir que o tempo na Beira forja o próprio Iniciado: cada retorno à Oficina traz uma escolha real de investimento ("mais fôlego para errar menos, ou mais dano para quebrar o chefe mais rápido?"), com liberdade total para reforjar a estratégia a custo zero. **(emenda Alpha)** A escolha ganha um terceiro eixo: "mais dano, mais chance de sobreviver (Recusa) ou mais controle sobre a build (Juramento)?".

**Pilar(es): Profundidade, Rejogabilidade, Identidade — Evidência de conclusão:** AC-OR-01 a AC-OR-20 passam no gdUnit; soma do catálogo = 350 e valores iguais ao cânone (AC-OR-15, AC-OR-20 e AC-32 do Modificadores); ida e volta do save com migração (AC-OR-18); playtest: 1ª compra até a run 2 e Oficina completa entre 12 e 24 vitórias (F4). *(emenda Alpha, 2026-11-22)*

## Detailed Design

### Core Rules

**R1. ~~Catálogo das 5 melhorias iniciais.~~ Catálogo das 6 melhorias canônicas (emenda Alpha, 2026-11-22).**
Cada melhoria é um recurso orientado a dados (`ReforgeUpgradeDef`, `Conteúdo orientado a dados`) com `id`, `chave_nome`, `chave_descricao`, `nivel_max`, ~~`custo_base`, `custo_passo`~~ **`custos: Array[int]` (um custo por nível, tamanho = `nivel_max`) (emenda Alpha)**, `tipo_efeito` e `valor_por_nivel`:

~~Tabela da Vertical Slice (substituída pela R1-A abaixo):~~

| ~~ID (`id`)~~ | ~~Nome em UI~~ | ~~Atributo / Tipo (`Modificadores`)~~ | ~~Ganho por nível~~ | ~~Nível Máx.~~ | ~~Máx. Total~~ |
|---|---|---|---|---|---|
| ~~`tempera_vital`~~ | ~~Têmpera Vital~~ | ~~`vida_max_plano` (`vida_max`, plano)~~ | ~~`+10` Vida Máx~~ | ~~`5`~~ | ~~`+50` Vida Máx~~ |
| ~~`passada_firme`~~ | ~~Passada Firme~~ | ~~`velocidade_pct` (`velocidade`, percentual)~~ | ~~`+0.05` (`+5%`)~~ | ~~`4`~~ | ~~`+20%` Velocidade~~ |
| ~~`fio_afiado`~~ | ~~Fio Afiado~~ | ~~`dano_todo_pct` (`dano_todo`, percentual)~~ | ~~`+0.06` (`+6%`)~~ | ~~`5`~~ | ~~`+30%` Dano Geral~~ |
| ~~`reserva_esquiva`~~ | ~~Reserva de Esquiva~~ | ~~`cargas_esquiva` (`cargas_esquiva`, plano)~~ | ~~`+1` Carga de Esquiva~~ | ~~`1`~~ | ~~`+1` Carga Máx.~~ |
| ~~`canalizacao_selo`~~ | ~~Canalização do Selo~~ | ~~`dano_selo_pct` (`dano_selo`, percentual)~~ | ~~`+0.10` (`+10%`)~~ | ~~`4`~~ | ~~`+40%` Dano de Selo~~ |

**R1-A. Catálogo Alpha (emenda Alpha, 2026-11-22).** Valores e custos do cânone. O `id` do cânone vai para a coluna "Cânone" (usada pelo script de paridade, AC-32 do Modificadores).

| ID (`id`) | Cânone | Nome em UI | Tipo de efeito (Modificadores R5) → atributo | Ganho por nível | Nv. máx. | Máx. total | Custos por nível | Total |
|---|---|---|---|---|---|---|---|---|
| `vigor` | `vigor` | Vigor do Juramento | `vida_max_plano` → `vida_max`, plano | +10 Vida máx. | 5 | +50 | 5, 8, 12, 17, 24 | **66** |
| `impeto` | `impeto` | Ímpeto da Doutrina | `dano_todo_pct` → `dano_todo`, percentual | +0,05 (+5%) | 4 | +20% | 8, 14, 22, 32 | **76** |
| `fluxo_profundo` | `fluxo` | Fluxo Profundo | `dano_selo_pct` → `dano_selo`, percentual | +0,20 (+20%) | 3 | +60% | 6, 12, 20 | **38** |
| `folego` | `folego` | Fôlego da Beira | `cargas_esquiva` → `cargas_esquiva`, plano | +1 carga | 1 | +1 | 30 | **30** |
| `juramento` | `juramento` | Juramento Renovado | `trocas_oferta` → `trocas_oferta`, plano | +1 troca por run | 2 | +2 | 15, 30 | **45** |
| `recusa` | `recusa` | Recusa dos Que Ficam | `recusas_morte` → `recusas_morte`, plano + gatilho (params `vida_ao_voltar` 0,4, `invuln_s` 2,0) | +1 recusa por run | 2 | +2 | 35, 60 | **95** |
| **Total** | | | | | **17 níveis** | | | **350** |

- **Fluxo Profundo vale só para o círculo do Selo** (botão `selo`). A Ultimate `selo_supremo` escala pelo M da arma e **não** lê `dano_selo` (`proposta-alpha.md` §9.1 e §9.2). O id é `fluxo_profundo`, e não `fluxo`, para não confundir com o recurso Fluxo do Selo.
- **Juramento só soma** às trocas da run. A base de trocas é de `Bênçãos` (`trocas_iniciais`, dono único; Bênçãos R6 e OQ 11). A troca é gasta pela Bênçãos R6.
- **Recusa** é executada pelo Combate núcleo (Modificadores R13). Soma com a recusa de Os Que Ficam; os params têm de ser iguais (Modificadores Edge Cases, V11 do Conteúdo).
- **Escala de custos (decisão):** usa os custos do cânone porque a Economia de Fragmentos já calibrou a renda contra 350 (F3 e F3-P); a escala de 380 da VS e a de 355 da `proposta-alpha.md` §9.2 (Fluxo 10/15/20) ficam substituídas.
- **Pilar(es): Profundidade, Rejogabilidade — Evidência de conclusão:** AC-OR-01, AC-OR-15, AC-OR-16, AC-OR-17, AC-OR-19 e AC-OR-20 passam; playtest mostra ao menos 3 ordens de compra diferentes entre os testadores.

**R2. Compra de nível.**
- A compra só é permitida **fora de run ativa** (no Campus / estado de Menus).
- Pré-condições para `comprar(id_melhoria)`:
  1. `id_melhoria` existe no catálogo.
  2. `nivel_atual < nivel_max`.
  3. `economia.saldo() >= custo_proximo_nivel(id_melhoria)`.
- Se alguma pré-condição falhar, a compra é recusada sem alterar níveis nem saldo, retornando motivo explícito (`id_invalido`, `nivel_maximo`, `saldo_insuficiente` ou `em_run`).
- Em sucesso:
  1. Chama `economia.gastar(custo, "reforja:" + id_melhoria)`.
  2. Incrementa `niveis[id_melhoria] += 1` e soma `custo` em `total_gasto`.
  3. Emite `melhoria_comprada(id_melhoria, novo_nivel, custo)`.
  4. Marca o `Save` como pendente (gravação no ponto seguro, `save-e-perfil.md` R5.1).

**R3. Reembolso / Reset gratuito.**
- O jogador pode acionar `resetar()` na Oficina (fora de run) sem qualquer taxa ou perda de Fragmentos.
- Se `total_gasto == 0` (nenhuma melhoria comprada), `resetar()` é no-op (não emite erro nem altera saldo).
- Se `total_gasto > 0`:
  1. Calcula `reembolso = total_gasto` (soma exata dos custos pagos ou reconstruída pela fórmula F2 caso venha de migração).
  2. Devolve o valor integral à `Economia de Fragmentos` (contrato: `creditar("reembolso_oficina", reembolso)` ou método dedicado `estornar_oficina(reembolso)` respeitando `saldo_max`).
  3. Zera `niveis` (todos `0`) e `total_gasto = 0`.
  4. Emite `oficina_resetada(reembolso)`.
  5. Marca o `Save` como pendente.

**R4. Integração com `Modificadores e atributos` (`meta:reforja_*`).**
- A Oficina não altera atributos diretamente fora da run; ao iniciar uma run (`aplicar_em_portador(portador)`), para cada melhoria com `nivel > 0`:
  - Cria/aplica um modificador no portador do jogador com:
    - `fonte`: `"meta:reforja_" + id_melhoria` (ex.: ~~`meta:reforja_tempera_vital`, `meta:reforja_fio_afiado`~~ `meta:reforja_vigor`, `meta:reforja_impeto` (emenda Alpha)).
    - `atributo` e `operacao`: conforme tabela da ~~R1~~ R1-A.
    - `valor`: `nivel * valor_por_nivel`.
    - `duracao`: permanente na run (sobrevive entre câmaras; limpo ao fim da run pelo Modificadores R6 e reaplicado na próxima run).
- ~~**Propagação para Maldições (Pactos):** Como `fio_afiado` (`dano_todo_pct`) e `passada_firme` (`velocidade_pct`) são modificadores no portador do jogador, eles seguem automaticamente a regra de propagação `tipos_propagados_maldicao` de `modificadores-e-atributos.md` R14.~~
- **Propagação para Maldições (Pactos) (emenda Alpha, 2026-11-22):** `impeto` (`dano_todo_pct`) e `vigor` (`vida_max_plano`) estão no portador do jogador e seguem a regra `tipos_propagados_maldicao` do Modificadores R14 do mesmo jeito que as bênçãos. A Oficina não decide a propagação.
- **Teto de `cargas_esquiva` e `vida_max`:** Respeitam os pisos e tetos definidos em `ModifiersTuning` / `MovementTuning`.
- **(emenda Alpha, 2026-11-22) Mapa fonte → atributo:**

| Fonte | Atributo | Quem lê |
|---|---|---|
| `meta:reforja_vigor` | `vida_max` | Combate núcleo |
| `meta:reforja_impeto` | `dano_todo` | Combate núcleo (M de todos os slots) |
| `meta:reforja_fluxo_profundo` | `dano_selo` | Selo (só o círculo) |
| `meta:reforja_folego` | `cargas_esquiva` | Movimento |
| `meta:reforja_juramento` | `trocas_oferta` | Bênçãos R6 |
| `meta:reforja_recusa` | `recusas_morte` | Combate núcleo (gatilho) |

**R5. Persistência via `Save e perfil` (`PortaDeSecao`).**
- A Oficina implementa a interface `PortaDeSecao` (`save-e-perfil.md` R2, R3 e R15) para a seção `[oficina]`:
  - `escrever() -> Dictionary`: retorna exclusivamente tipos permitidos (`int`, `String`, `Dictionary` de `int`, sem `float`):
    ~~Formato `versao: 1` (substituído):~~
    ```
    ~~{ "versao": 1, "niveis": { "tempera_vital": 0..5, "passada_firme": 0..4,
        "fio_afiado": 0..5, "reserva_esquiva": 0..1, "canalizacao_selo": 0..4 } }~~
    ```
    **Formato `versao: 2` (emenda Alpha, 2026-11-22):**
    ```
    {
      "versao": 2,
      "niveis": {
        "vigor": 0..5,
        "impeto": 0..4,
        "fluxo_profundo": 0..3,
        "folego": 0..1,
        "juramento": 0..2,
        "recusa": 0..2
      }
    }
    ```
  - `ler(dados: Dictionary) -> void`: lê `niveis`, valida faixas (`clamp(nivel, 0, nivel_max)`), ignora/preserva ids desconhecidos conforme política de órfãos do `Save`, e recalcula `total_gasto` deterministicamente pela Fórmula F2.
  - `campos_de_ids() -> Array`: retorna `[]` (ids ficam nas chaves de `niveis`).

**R5-M. Migração `versao 1` → `versao 2` (emenda Alpha, 2026-11-22).**
- Gatilho: `ler(dados)` recebe `versao` 1 ou sem `versao`, **ou** qualquer chave legada em `niveis`: `tempera_vital`, `passada_firme`, `fio_afiado`, `reserva_esquiva`, `canalizacao_selo`, `selo_amplificado`.
- Regra: **reembolso integral, sem transferir níveis.** Para cada chave legada, `reembolso_legado += gasto_legado(chave, nivel)` (F2-M). Todos os níveis novos começam em 0.
- O reembolso não é creditado dentro de `ler()` (a ordem de carga das seções não é garantida). Fica em `reembolso_pendente` e é creditado ao entrar em **Em Repouso (Campus)** pela mesma via da R3 (`reembolso_oficina`, sem contar em `coletados_run`). Depois: emite `oficina_migrada(reembolso_legado)`, mostra o aviso único no Campus e marca o Save como pendente; a próxima gravação sai em `versao 2` sem as chaves legadas.
- Por que reembolso e não "mesmo nível na chave nova": os custos mudaram (ex.: Têmpera Vital 3 custou 45; Vigor 3 vale 25). Transferir o nível faria o reset seguinte devolver um valor diferente do que foi pago (P4) e não há destino para Passada Firme nem nível 5 de Fio Afiado em Ímpeto (máx. 4).
- Risco real baixo: o jogo usa `PerfilNulo` hoje (`proposta-alpha.md` §2.4), então nenhum jogador tem save `[oficina]`. A migração é defensiva e testada (AC-OR-18).
- **Pilar(es): Qualidade técnica — Evidência de conclusão:** AC-OR-18 passa; teste de ida e volta da seção `[oficina]` no Save.

### States and Transitions

| Estado | Entra quando | Comportamento | Sai para |
|---|---|---|---|
| **Em Repouso (Campus)** | Fora de run | Permite `comprar(id)` e `resetar()`; atualiza `Save` pendente; **credita `reembolso_pendente` da migração, se houver (emenda Alpha)** | **Aplicada em Run** (ao iniciar run) |
| **Aplicada em Run** | Início da run (`Zona Portal`) | Modificadores `meta:reforja_*` ativos no portador; compras e reset bloqueados | **Em Repouso (Campus)** (`run_encerrada`) |

### Interactions with Other Systems

| Sistema | Recebe da Oficina | Fornece à Oficina | Dono da interface |
|---|---|---|---|
| **Economia de Fragmentos (#21)** | `gastar(custo, "reforja:" + id)`, pedido de estorno no reset **e na migração (emenda Alpha)** | `saldo()`, `saldo_mudou` | Economia de Fragmentos |
| **Modificadores e atributos (#2)** | Modificadores `meta:reforja_*` no início da run | Aplicação e recálculo de atributos | Modificadores e atributos |
| **Save e perfil (#27)** | `escrever()`, `ler(dados)`, `campos_de_ids()` (`PortaDeSecao` `[oficina]`) | Carga na inicialização e gravação em ponto seguro | Save e perfil |
| **Campus (hub) (#25)** | Dados de exibição (níveis, custos, bônus atual/próximo); **aviso único de migração (emenda Alpha)** | Abertura do painel, comandos de compra e reset | Campus / UI |
| **Conteúdo orientado a dados (#1)** | — | `ReforgeUpgradeDef` e `OficinaTuning` (**com `custos_legados`, emenda Alpha**) | Conteúdo |
| **Bênçãos (Tradições) (emenda Alpha)** | `trocas_oferta` somado via `meta:reforja_juramento` | consome a troca (R6) | Bênçãos |
| **Combate núcleo (emenda Alpha)** | `vida_max`, `dano_todo`, `recusas_morte` | executa a recusa da morte | Combate / Modificadores R13 |
| **Selo (emenda Alpha)** | `dano_selo` via `meta:reforja_fluxo_profundo` | aplica só ao círculo, não à Ultimate | Selo |

## Formulas

**F1. Custo do próximo nível (`nivel_atual` de `0` até `nivel_max - 1`).**
~~$$\text{custo}(\text{id}, n) = \text{custo\_base}(\text{id}) + \text{custo\_passo}(\text{id}) \times n$$~~

**(emenda Alpha, 2026-11-22)** Os custos do cânone não são lineares, então o custo vem de uma lista no dado:
$$\text{custo}(\text{id}, n) = \text{custos}(\text{id})[n]$$

Onde $n = \text{nivel\_atual} \in [0, \text{nivel\_max} - 1]$ e `custos` tem tamanho `nivel_max` (validação do Conteúdo: tamanho igual, todos inteiros ≥ 1, não decrescentes). Faixa: 5 (Vigor nv. 1) a 60 (Recusa nv. 2). Exemplo: Ímpeto no nível 2 → `custos[2]` = 22.

~~Tabela da Vertical Slice (substituída):~~

| ~~Melhoria~~ | ~~`custo_base`~~ | ~~`custo_passo`~~ | ~~Custos por nível (Nv 1 → Máx)~~ | ~~Total da melhoria~~ |
|---|---|---|---|---|
| ~~**Têmpera Vital** (5)~~ | ~~`10`~~ | ~~`5`~~ | ~~`10, 15, 20, 25, 30`~~ | ~~**100**~~ |
| ~~**Passada Firme** (4)~~ | ~~`10`~~ | ~~`5`~~ | ~~`10, 15, 20, 25`~~ | ~~**70**~~ |
| ~~**Fio Afiado** (5)~~ | ~~`10`~~ | ~~`5`~~ | ~~`10, 15, 20, 25, 30`~~ | ~~**100**~~ |
| ~~**Reserva de Esquiva** (1)~~ | ~~`40`~~ | ~~`0`~~ | ~~`40`~~ | ~~**40**~~ |
| ~~**Canalização do Selo** (4)~~ | ~~`10`~~ | ~~`5`~~ | ~~`10, 15, 20, 25`~~ | ~~**70**~~ |
| ~~**Total Geral**~~ | — | — | ~~19 níveis totais~~ | ~~**380 Fragmentos**~~ |

**Tabela Alpha (emenda Alpha, 2026-11-22):**

| Melhoria (nv. máx.) | `custos` | Total |
|---|---|---|
| Vigor do Juramento (5) | 5, 8, 12, 17, 24 | **66** |
| Ímpeto da Doutrina (4) | 8, 14, 22, 32 | **76** |
| Fluxo Profundo (3) | 6, 12, 20 | **38** |
| Fôlego da Beira (1) | 30 | **30** |
| Juramento Renovado (2) | 15, 30 | **45** |
| Recusa dos Que Ficam (2) | 35, 60 | **95** |
| **Total** (17 níveis) | | **350** |

**F2. Total gasto e valor de reembolso integral.**
Para uma melhoria no nível $L \in [0, \text{nivel\_max}]$:
~~$$\text{gasto}(\text{id}, L) = \sum_{n=0}^{L-1} (\text{custo\_base} + \text{custo\_passo} \times n) = L \cdot \text{custo\_base} + \text{custo\_passo} \cdot \frac{L(L - 1)}{2}$$~~

~~Exemplo: Têmpera Vital no nível 3 → $3 \times 10 + 5 \times \frac{3 \times 2}{2} = 30 + 15 = 45$ Fragmentos reembolsados.~~

**(emenda Alpha, 2026-11-22)**
$$\text{gasto}(\text{id}, L) = \sum_{n=0}^{L-1} \text{custos}(\text{id})[n]$$
Exemplo: Vigor no nível 3 → 5 + 8 + 12 = **25** Fragmentos reembolsados. Faixa: 0 a 95 por melhoria.
$$\text{reembolso\_total} = \sum_{\text{id}} \text{gasto}(\text{id}, L_{\text{id}})$$
Faixa: 0 a 350.

**F2-M. Reembolso da migração (emenda Alpha, 2026-11-22).** `gasto_legado(chave, L) = Σ_{n=0}^{L−1} custos_legados(chave)[n]`, com `L` já limitado a `[0, nivel_max_legado]`. Tabela `OficinaTuning.custos_legados` (só leitura, sem knob):

| Chave legada | Nv. máx. | Custos | Total máx. | Origem |
|---|---|---|---|---|
| `tempera_vital` | 5 | 10, 15, 20, 25, 30 | 100 | F1 da VS |
| `passada_firme` | 4 | 10, 15, 20, 25 | 70 | F1 da VS |
| `fio_afiado` | 5 | 10, 15, 20, 25, 30 | 100 | F1 da VS |
| `reserva_esquiva` | 1 | 40 | 40 | F1 da VS |
| `canalizacao_selo` | 4 | 10, 15, 20, 25 | 70 | F1 da VS |
| `selo_amplificado` | 3 | 15, 25, 35 | 75 | só no código (`oficina_de_reforja.gd:50-56`) |

Faixa: 0 a 455. Exemplo: `tempera_vital` 3 e `canalizacao_selo` 2 → 45 + 25 = **70**.

**F3. Efeito acumulado aplicado em run.**
$$\text{efeito}(\text{id}, L) = L \times \text{valor\_por\_nivel}(\text{id})$$
~~Exemplo: `fio_afiado` nível 5 → $5 \times 0,06 = +0,30$ (`+30%` em `dano_todo`).~~
**(emenda Alpha)** Exemplos: `impeto` nível 4 → 4 × 0,05 = **+0,20** em `dano_todo`; `fluxo_profundo` nível 3 → 3 × 0,20 = **+0,60** em `dano_selo` (só no círculo); `recusa` nível 2 → **+2** `recusas_morte`.

**F4. Runs até a Oficina completa (emenda Alpha, 2026-11-22).**
$$\text{runs} = \left\lceil \frac{\text{total\_oficina}}{\text{renda\_media\_por\_run}} \right\rceil$$
`total_oficina` = 350. `renda_media_por_run` vem da `economia-de-fragmentos.md` F3-P (Limiar com chefe, índice 5 recompensado):

| Perfil de renda (F3-P) | Renda por run | Runs para 350 |
|---|---|---|
| Máximo, vence por abate | 31 | ⌈11,3⌉ = **12** |
| Esperada, sempre pega Fragmentos e vence por abate | ≈ 29 | ⌈12,1⌉ = **13** |
| Esperada, vence pactuando | ≈ 23 | ⌈15,2⌉ = **16** |
| Mínimo de vitória (pactua, sem porta de Fragmentos) | 15 | ⌈23,3⌉ = **24** |
| Metade vitórias esperadas (29) e metade mortes com ≈ 5 | ≈ 17 | ⌈20,6⌉ = **21** |

Leitura: **12 a 24 vitórias** (≈ 13 na renda esperada; antes, 380 pedia ≈ 14). É razoável para um roguelite de runs de 15–25 min: a Oficina fecha junto com o domínio do Limiar, sem virar grind. A 1ª compra (Vigor nv. 1, custo 5) cabe já na 1ª run com qualquer porta de Fragmentos ou uma vitória. Bate com a nota do cânone ("~8 runs boas, ~23 runs fracas no combat-lab").

**Ressalva de 9 reinos (tarefa 39, fora deste GDD):** a F4 vale para a renda aprovada (F3-P, ≤ 31 por run). Se a renda de 9 reinos do código entrar sem recalibrar (Fragmentos de chefe de 28 a 75 por reino), uma run de 7 reinos paga centenas e a Oficina fecharia em 1 a 2 runs. Para manter a meta de 12–24 runs com total 350, a renda média por run completa deve ficar em **≈ 15–30** (dono: Economia de Fragmentos, tarefa 39). Ver OQ 2.

## Tuning Knobs

| Knob | Padrão | Faixa | Categoria | Efeito e racional |
|---|---|---|---|---|
| ~~`custo_base` (melhorias graduais)~~ | ~~`10`~~ | ~~`5–25`~~ | ~~Curve~~ | ~~Permite comprar o 1º nível já após 1–2 runs iniciais (0–31 Fragmentos por run).~~ |
| ~~`custo_passo` (melhorias graduais)~~ | ~~`5`~~ | ~~`2–15`~~ | ~~Curve~~ | ~~Cria progressão suave sem parede abrupta; total de 380 fecha ~16–24 runs no Limiar.~~ |
| ~~`custo_reserva_esquiva`~~ | ~~`40`~~ | ~~`25–80`~~ | ~~Gate~~ | ~~Melhoria de nível único de alto impacto tático; exige 2–3 runs bem-sucedidas para desbloquear.~~ |
| `custos` por melhoria (emenda Alpha) | lista do cânone (R1-A) | cada custo entre 50% e 150% do cânone; total da Oficina **280–450** | Curve | 280 fecha em ≈ 10 vitórias esperadas; 450 em ≈ 16. Fora disso a Oficina vira trivial ou grind (F4). |
| `valor_por_nivel` de `vigor` (emenda Alpha) | `10` | `5–15` | Feel | Vida máx. extra; acima de 15 (+75) apaga o perigo do Limiar (P2). |
| `valor_por_nivel` de `impeto` (emenda Alpha) | `0,05` | `0,03–0,06` | Feel | 0,06 era o Fio Afiado da VS; acima disso o meta domina as bênçãos de dano. |
| `valor_por_nivel` de `fluxo_profundo` (emenda Alpha) | `0,20` | `0,10–0,25` | Feel | Só o círculo; a meta de 5–20% do dano vindo do Selo (Selo F5) deve continuar valendo no nível 3. |
| `valor_por_nivel` de `folego`, `juramento`, `recusa` (emenda Alpha) | `1` | `1` (fixo) | Gate | Unidades inteiras; ajustar pelo `nivel_max` e pelo custo, não pelo valor. Params da recusa são do Modificadores/Conteúdo (V11). |
| `permitir_reset_gratuito` | `true` | `true/false` | Gate | Mantém o reset 100% gratuito na Vertical Slice (P4); `false` reservado caso modo desafio futuro exija trava. |

## Edge Cases

- **Compra durante uma run ativa:** Bloqueada (`em_run`); a Oficina só opera no Campus/Menus.
- **Saldo exatamente igual ao custo:** Permitido; saldo final fica `0`.
- **Nível no arquivo de Save acima de `nivel_max` (edição manual ou nerf de catálogo):** `ler(dados)` faz `clamp` para `nivel_max` e recalcula `total_gasto` pela F2 para o nível válido.
- **Nível negativo ou tipo inválido no Save:** `ler(dados)` corrige entrada inválida para `0`.
- **Reset com `saldo + reembolso > saldo_max` (999 999):** Segue o teto de `Economia de Fragmentos` F1; em fluxo normal de jogo o teto nunca é atingido pela Oficina.
- **Reset quando `total_gasto == 0`:** Botão de reset fica desabilitado na UI e chamada em lógica é no-op.
- **Melhoria `cargas_esquiva` combinada com bênção de esquiva na run:** Os modificadores somam normalmente em `Modificadores e atributos`; a Oficina não impõe teto próprio além do sistema de destino.
- **(emenda Alpha) Save com chaves legadas e chaves novas ao mesmo tempo** (ex.: edição manual): as chaves legadas viram reembolso (R5-M) e as novas são lidas normalmente; nada é transferido entre elas.
- **(emenda Alpha) Save legado com nível acima do máximo legado** (ex.: `tempera_vital: 99`): limita a 5 antes da F2-M (reembolso 100), nunca reembolsa além do total legado.
- **(emenda Alpha) Migração e jogador fecha o jogo antes de chegar ao Campus:** o save ainda está em `versao 1`; a migração roda de novo na próxima carga, e o crédito só acontece uma vez (o save é regravado em `versao 2` logo após o crédito).
- **(emenda Alpha) Juramento sem base de trocas:** `trocas_iniciais` 0 (cânone) + Juramento 2 = 2 trocas na run. A Bênçãos R6 lê o total; a Oficina não conta a base.
- **(emenda Alpha) Recusa da Oficina + Os Que Ficam na mesma run:** `recusas_morte` soma (ex.: 2 + 1 = 3); params iguais pela V11; params divergentes são erro de dado, não de runtime.
- **(emenda Alpha) Fluxo Profundo e Ultimate:** a Ultimate (`selo_supremo`) não recebe o +60%. Um teste garante que o dano da Ultimate é igual com Fluxo Profundo 0 e 3 (AC-OR-19).
- **(emenda Alpha) Recusa usada:** gasta só na run; a próxima run reaplica o total da Oficina (R4).

## Dependencies

### Depends On (Upstream)
- **Economia de Fragmentos (#21)** — saldo, `gastar(custo, motivo)` e contrato de estorno/crédito de reembolso (`reembolso_oficina`). *(Nota de contrato: adicionar `reembolso_oficina` na tabela R2 de `economia-de-fragmentos.md` ou método `estornar` sem contar em `coletados_run`.)* **(emenda Alpha)** A mesma via credita o reembolso da migração (R5-M). A F4 depende da renda por run da F3-P e da tarefa 39.
- **Modificadores e atributos (#2)** — aplicação das fontes `meta:reforja_*` no portador do jogador. **(emenda Alpha)** Tipos `trocas_oferta` e `recusas_morte` da R5; paridade no AC-32.
- **Save e perfil (#27)** — persistência da seção `[oficina]` via `PortaDeSecao` e persistência do saldo em `[economia]`.
- **Conteúdo orientado a dados (#1)** — definição de `ReforgeUpgradeDef`. **(emenda Alpha)** Campo `custos: Array[int]` no lugar de `custo_base`/`custo_passo`, e `OficinaTuning.custos_legados`.

### Depended On By (Downstream)
- **Campus (hub) (#25)** — zona `zona_oficina` que abre o painel da Oficina.
- **Run e regiões (#18)** — garante aplicação de `aplicar_em_portador` ao iniciar a run.
- **Telemetria local (#35)** — pode escutar `melhoria_comprada` e `oficina_resetada` para análise de progressão. **(emenda Alpha)** E `oficina_migrada`.
- **(emenda Alpha) Bênçãos (Tradições)** — R6 lê `trocas_oferta` com a soma do Juramento (já previsto em `trocas_iniciais`: "a Oficina soma").
- **(emenda Alpha) Combate núcleo** — executa `recusas_morte` (Modificadores R13).
- **(emenda Alpha) Selo** — lê `dano_selo` só no círculo; precisa citar a Oficina como fonte de `dano_selo`.

## UI Requirements

- **Cartões/linhas das ~~5~~ 6 melhorias (emenda Alpha):** Exibir nome, ícone, nível atual (`nv. X / Y`), barra ou marcadores de nível, efeito atual → próximo efeito (ex.: `+20 → +30 Vida Máx`), e custo do próximo nível em Fragmentos (ou `"MÁX"` quando completo). **(emenda Alpha)** Recusa mostra "volta com 40% da Vida"; Fluxo Profundo diz "dano do círculo do Selo"; Juramento diz "trocas de oferta por run".
- **Destaque de acessibilidade de compra:** Botão de compra claramente habilitado quando `saldo >= custo` e desabilitado com contraste legível quando `saldo < custo`.
- **Botão de Reset / Reembolso:** Exibe o total de Fragmentos que será devolvido (`"Reembolsar tudo (+X Fragmentos)"`), pede confirmação simples se `total_gasto > 0`, e fica desabilitado se `total_gasto == 0`.
- **Navegação unificada:** Foco por mouse, teclado e gamepad seguindo o padrão de `Tela de bênção e componente de carta`.
- **(emenda Alpha) Aviso de migração:** uma vez, no Campus: "A Oficina foi reforjada. +X Fragmentos devolvidos." Some ao confirmar.

## Acceptance Criteria

- ~~**AC-OR-01 [L] R1 — Catálogo inicial:** GIVEN o catálogo padrão da Vertical Slice, WHEN a Oficina é inicializada sem save, THEN existem exatamente as 5 melhorias (`tempera_vital`, `passada_firme`, `fio_afiado`, `reserva_esquiva`, `canalizacao_selo`), todas no nível `0`.~~
- **AC-OR-01 [L] R1-A — Catálogo (emenda Alpha):** GIVEN o catálogo padrão, WHEN a Oficina é inicializada sem save, THEN existem exatamente as 6 melhorias (`vigor`, `impeto`, `fluxo_profundo`, `folego`, `juramento`, `recusa`), todas no nível `0`, com `nivel_max` 5, 4, 3, 1, 2, 2.
- ~~**AC-OR-02 [L] F1 — Cálculo de custo progressivo:** GIVEN `tempera_vital` no nível `0, 1, 2, 3, 4`, WHEN consultado `custo_proximo_nivel`, THEN retorna `10, 15, 20, 25, 30` respectivamente (e `40` para `reserva_esquiva` nível `0`).~~
- **AC-OR-02 [L] F1 — Custo por lista (emenda Alpha):** GIVEN `vigor` no nível `0, 1, 2, 3, 4`, WHEN consultado `custo_proximo_nivel`, THEN retorna `5, 8, 12, 17, 24`; `folego` nível 0 → `30`; `recusa` nível 1 → `60`.
- ~~**AC-OR-03 [I] R2 — Compra válida:** GIVEN saldo `20` e `tempera_vital` nível `0`, WHEN `comprar("tempera_vital")` é chamado, THEN o nível passa a `1`, o saldo passa a `10`, e `melhoria_comprada("tempera_vital", 1, 10)` é emitido.~~
- **AC-OR-03 [I] R2 — Compra válida (emenda Alpha):** GIVEN saldo `20` e `vigor` nível `0`, WHEN `comprar("vigor")`, THEN o nível passa a `1`, o saldo a `15`, e `melhoria_comprada("vigor", 1, 5)` é emitido.
- ~~**AC-OR-04 [I] R2 — Compra com saldo insuficiente:** GIVEN saldo `9` e `tempera_vital` nível `0` (custo `10`), WHEN `comprar("tempera_vital")` é chamado, THEN a compra é recusada com `saldo_insuficiente`, o nível permanece `0` e o saldo permanece `9`.~~
- **AC-OR-04 [I] R2 — Saldo insuficiente (emenda Alpha):** GIVEN saldo `4` e `vigor` nível `0` (custo `5`), WHEN `comprar("vigor")`, THEN recusa com `saldo_insuficiente`; nível `0` e saldo `4`.
- ~~**AC-OR-05 [L] R2 — Compra no nível máximo:** GIVEN `reserva_esquiva` no nível `1` (`nivel_max = 1`) e saldo `100`, WHEN `comprar("reserva_esquiva")` é chamado, THEN a compra é recusada com `nivel_maximo` e o saldo permanece `100`.~~
- **AC-OR-05 [L] R2 — Nível máximo (emenda Alpha):** GIVEN `folego` nível `1` (`nivel_max = 1`) e saldo `100`, WHEN `comprar("folego")`, THEN recusa com `nivel_maximo`; saldo `100`.
- ~~**AC-OR-06 [L] R2 — Compra bloqueada em run:** GIVEN estado `Aplicada em Run`, WHEN `comprar("fio_afiado")` é chamado, THEN a compra é recusada com `em_run`.~~
- **AC-OR-06 [L] R2 — Bloqueada em run (emenda Alpha):** GIVEN estado `Aplicada em Run`, WHEN `comprar("impeto")`, THEN recusa com `em_run`.
- ~~**AC-OR-07 [I] R3/F2 — Reset gratuito e reembolso integral:** GIVEN `tempera_vital` nível `3` (45 gastos) e `reserva_esquiva` nível `1` (40 gastos) com saldo `15`, WHEN `resetar()` é chamado no Campus, THEN todas as melhorias voltam a `0`, o saldo passa a `100` (`15 + 85`), e `oficina_resetada(85)` é emitido.~~
- **AC-OR-07 [I] R3/F2 — Reset integral (emenda Alpha):** GIVEN `vigor` nível `3` (25 gastos) e `folego` nível `1` (30 gastos) com saldo `15`, WHEN `resetar()` no Campus, THEN tudo volta a `0`, saldo `70` (`15 + 55`) e `oficina_resetada(55)` é emitido.
- **AC-OR-08 [L] R3 — Reset com nada comprado:** GIVEN todas as melhorias no nível `0`, WHEN `resetar()` é chamado, THEN o saldo não muda e nenhum evento de reset é emitido.
- ~~**AC-OR-09 [I] R4 — Aplicação de Têmpera Vital e Fio Afiado:** GIVEN `tempera_vital` nível `5` (`+50`) e `fio_afiado` nível `2` (`+12%`), WHEN `aplicar_em_portador(jogador)` roda no início da run com Lâmina (`vida_max` 100), THEN o portador recebe fontes `meta:reforja_tempera_vital` e `meta:reforja_fio_afiado`, resultando em `vida_max == 150` e `+12%` em `dano_todo`.~~
- **AC-OR-09 [I] R4 — Vigor e Ímpeto (emenda Alpha):** GIVEN `vigor` nível `5` (+50) e `impeto` nível `2` (+10%), WHEN `aplicar_em_portador(jogador)` com Lâmina (`vida_max` 100), THEN fontes `meta:reforja_vigor` e `meta:reforja_impeto`, `vida_max == 150` e `+0,10` em `dano_todo`.
- ~~**AC-OR-10 [I] R4 — Aplicação de Passada Firme e Canalização do Selo:** GIVEN `passada_firme` nível `4` (`+20%`) e `canalizacao_selo` nível `4` (`+40%`), WHEN `aplicar_em_portador(jogador)` roda, THEN `velocidade` recebe `+20%` via `meta:reforja_passada_firme` e `dano_selo` recebe `+40%` via `meta:reforja_canalizacao_selo`.~~
- **AC-OR-10 [I] R4 — Fluxo Profundo (emenda Alpha):** GIVEN `fluxo_profundo` nível `3`, WHEN `aplicar_em_portador(jogador)`, THEN `dano_selo` recebe `+0,60` via `meta:reforja_fluxo_profundo`, e `velocidade` não recebe fonte `meta:reforja_*`.
- ~~**AC-OR-11 [I] R4 — Aplicação de Reserva de Esquiva:** GIVEN `reserva_esquiva` nível `1`, WHEN `aplicar_em_portador(jogador)` roda, THEN `cargas_esquiva` do jogador aumenta em `+1` via `meta:reforja_reserva_esquiva`.~~
- **AC-OR-11 [I] R4 — Fôlego (emenda Alpha):** GIVEN `folego` nível `1`, WHEN `aplicar_em_portador(jogador)`, THEN `cargas_esquiva` +1 via `meta:reforja_folego`.
- **AC-OR-12 [I] R4 — Persistência entre câmaras e reset pós-run:** GIVEN melhorias aplicadas no início da run, WHEN o jogador avança de câmara, THEN os modificadores `meta:reforja_*` permanecem ativos; WHEN a run termina e o Modificadores limpa a run, a próxima run reaplica os níveis atuais da Oficina.
- ~~**AC-OR-13 [L] R5 — Serialização `PortaDeSecao`:** GIVEN `tempera_vital` nível `2` e `fio_afiado` nível `1`, WHEN `escrever()` é chamado, THEN retorna um `Dictionary` contendo apenas `int`, `String` e `Dictionary` de `int` (sem `float`), e `ler(dados)` restaura exatamente os mesmos níveis e `total_gasto == 35` (`10 + 15` de Têmpera Vital + `10` de Fio Afiado).~~
- **AC-OR-13 [L] R5 — Serialização `versao 2` (emenda Alpha):** GIVEN `vigor` nível `2` e `impeto` nível `1`, WHEN `escrever()`, THEN `versao == 2`, só `int`, `String` e `Dictionary` de `int`, as 6 chaves novas e nenhuma legada; `ler(dados)` restaura os níveis e `total_gasto == 21` (`5 + 8` + `8`).
- ~~**AC-OR-14 [L] R5 — Sanitização de save corrompido/acima do máximo:** GIVEN um dicionário de `ler(dados)` com `tempera_vital: 99` e `passada_firme: -3`, WHEN `ler(dados)` é executado, THEN `tempera_vital` é limitado a `5` e `passada_firme` é corrigido para `0`.~~
- **AC-OR-14 [L] R5 — Sanitização (emenda Alpha):** GIVEN `ler(dados)` em `versao 2` com `vigor: 99` e `impeto: -3`, WHEN executado, THEN `vigor` = `5` e `impeto` = `0`.
- ~~**AC-OR-15 [L] F1 — Soma total de maximização:** GIVEN o catálogo completo da Vertical Slice, WHEN somados os custos de todos os 19 níveis das 5 melhorias, THEN o custo total para maximizar a Oficina é exatamente `380` Fragmentos.~~
- **AC-OR-15 [L] F1 — Soma total (emenda Alpha):** GIVEN o catálogo padrão, WHEN somados os custos dos 17 níveis das 6 melhorias, THEN o total é exatamente `350`.
- **AC-OR-16 [I] R4 — Juramento (emenda Alpha):** GIVEN `juramento` nível `2` e `trocas_iniciais` 0, WHEN a run começa, THEN `trocas_oferta == 2` via `meta:reforja_juramento`, e a Bênçãos R6 permite 2 trocas e recusa a 3ª.
- **AC-OR-17 [I] R4 — Recusa (emenda Alpha):** GIVEN `recusa` nível `1` e `vida_max` 150, WHEN a Vida chegaria a ≤ 0, THEN o jogador volta com 60 de Vida (40%), fica invulnerável 2,0 s e `recusas_morte` cai de 1 para 0; o próximo golpe letal mata.
- **AC-OR-18 [L] R5-M — Migração (emenda Alpha):** GIVEN `ler({"versao": 1, "niveis": {"tempera_vital": 3, "canalizacao_selo": 2}})` e saldo `10`, WHEN a Oficina entra em Em Repouso, THEN o saldo passa a `80` (`10 + 45 + 25`), as 6 melhorias estão no nível 0, `oficina_migrada(70)` é emitido uma vez, e o próximo `escrever()` sai em `versao 2` sem chaves legadas. Uma 2ª entrada no Campus não credita de novo.
- **AC-OR-19 [I] R1-A — Fluxo Profundo só no círculo (emenda Alpha):** GIVEN o mesmo alvo e a mesma arma, WHEN o círculo do Selo acerta com `fluxo_profundo` 0 e depois 3, THEN o dano do círculo cresce pelo fator do Modificadores (`dano_selo` +0,60); WHEN a Ultimate `selo_supremo` acerta nos dois casos, THEN o dano é igual.
- **AC-OR-20 [L] R1-A — Paridade com o cânone (emenda Alpha):** GIVEN o oráculo `tests/fixtures/modifiers/paridade_canon.gd` (AC-32 do Modificadores), WHEN comparado ao catálogo, THEN `nivel_max`, `custos` e valor por nível das 6 melhorias batem com `ARENA_UPGRADES` (mapa `fluxo_profundo` ↔ `fluxo`).

## Open Questions

*(seção nova, emenda Alpha, 2026-11-22)*

| # | Pergunta | Dono | Estado |
|---|---|---|---|
| 1 | Divergência das 6 melhorias canônicas (faltavam Juramento e Recusa; sobrava Passada Firme) — tarefa 17 | usuário | **Fechada (2026-11-22):** as 6 canônicas, custos do cânone, total 350 |
| 2 | Renda de 9 reinos (tarefa 39): manter renda média por run completa em ≈ 15–30 para a F4 (12–24 runs) ou mudar a escala da Oficina | Economia de Fragmentos | aberta; bloqueia o balance-check da F4 em 9 reinos |
| 3 | Código diverge: tem `selo_amplificado` (alcance da arma, não Selo), `passada_firme`, custos próprios (Fio 12/6, Reserva 25) e não tem Juramento nem Recusa | história de código (fora do GDD) | aberta |
| 4 | `proposta-alpha.md` §9.2 e tarefa 15 citam Fluxo 10/15/20 (45) e total 355; esta emenda usa 6/12/20 (38) e total 350 por decisão do usuário | Produção (atualizar a proposta) | aberta |
| 5 | Ranking das Expedições mostra o nível de Reforja (comentário do cânone, `arenaContent.ts:197-198`) | Produção / UI | fora do escopo Alpha até decisão |
