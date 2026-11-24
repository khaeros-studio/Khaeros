# Telemetria local

> **Status**: Approved (emenda Alpha aprovada pelo usuário em 2026-11-22)
> **Author**: usuário + Claude (design-system, modo Lean; emenda Pactos aprovada pelo usuário em 2026-11-16; emenda Alpha: level-designer, 2026-11-22)
> **Last Updated**: 2026-11-24 (emenda Alpha, revisão final: ids dos reinos = slugs nos campos gravados e nas fixtures dos AC-TL-41 a 44 (decisão 6)); 2026-11-22 (emenda Alpha, tarefa 44: linhas `reino` e `ramo`, campos de reino e sala em `camara` e `porta`, resumo de 15 campos, `schema` 3, F3-A do tamanho de uma run na árvore); 2026-11-18 (consolidação de decisões aprovadas em 2026-11-16); 2026-11-15 (emenda Pactos)
> **Last Verified**: 2026-11-11
> **Implements Pillar**: P2 *A Beira cobra* (dado para calibrar o preço); P4

## Summary

A **Telemetria local** grava, **só na máquina do jogador**, um registro enxuto de cada run
(início, câmaras, ofertas e escolhas de bênção, causa de morte, fim) em um arquivo `.jsonl`
por sessão. Serve ao `/balance-check` e ao playtest: mostra se o dano por câmara, a duração
e as escolhas batem com o que os GDDs previram. Nada sai da máquina sozinho.

> **Quick reference** — Layer: `Meta` · Priority: `MVP` · Key deps: `Run e regiões, Bênçãos (Tradições), RNG com seed`

## Overview

> `analytics-engineer` não consultado nesta seção: modo Lean.

A Telemetria local **só escuta**: não influencia o jogo, não calcula nada de design e não
é lida pelo jogo. Cada sistema continua dono do seu dado; a Telemetria escreve o que eles
emitem.

- **O que grava (MVP):** início de run (seed, versão, impressão do catálogo, arma, estado
  inicial: RNG/Run); uma linha por câmara (duração, dano recebido, abates: Câmaras AC-CO-27 e OQ 10, IA OQ 10);
  uma por oferta de bênção e uma por escolha, com raridade e trocas (Bênçãos); a causa da morte
  (Combate); fim de run com o resumo (Run R7) e o caminho (RNG). **Sem granularidade por
  golpe ou esquiva** (decisão do usuário).
- **Onde e como:** um arquivo `.jsonl` por sessão em `user://telemetria/`, uma linha JSON por
  evento, anexando e gravando a cada evento (`FileAccess.store_line` devolve `bool` desde a 4.4:
  a falha é lida e registrada, nunca ignorada).
- **Privacidade:** **ligada por padrão, só local, com opção de desligar** (decisão do
  usuário). Sem rede, sem identificador de pessoa ou de máquina, sem nome nem caminho do
  usuário. O playtester envia o arquivo se quiser; as opções têm "abrir pasta" e "apagar dados".
- **Fora do MVP:** envio automático, painel, eventos por golpe, perfil do jogador.

A **fantasia** não é do jogador: é do designer, que quer saber o que a Beira realmente
cobrou. O jogador só deve sentir que **ela não existe**: nenhum travamento, nenhum aviso,
nenhuma dependência.

As regras seguem o contrato dos GDDs vizinhos (RNG Interactions, Run R7/OQ 7, Bênçãos eventos,
Câmaras AC-CO-27 e OQ 10, IA OQ 10), com as decisões do usuário de 2026-11-11: arquivo `.jsonl` por sessão, ligada
por padrão e só local com opção de desligar, eventos sem granularidade por golpe.

> **→ vira ADR:** não. A Telemetria é um ouvinte de eventos que escreve num arquivo; sem estado
> de jogo.

## Detailed Design

### Core Rules

**R1. Só escuta.** A Telemetria recebe eventos dos outros sistemas por interface e os escreve.
Não calcula regra de design, não altera estado de jogo e **o jogo nunca lê o arquivo**. Qualquer
falha dela (disco, permissão, tamanho) é **absorvida** (R8): o jogo segue como se ela não
existisse.

**R2. Sessão e arquivo.** Uma **sessão** é uma execução do jogo. Ao iniciar (com a Telemetria
ligada), ela cria `user://telemetria/sessao-AAAAMMDD-HHMMSS.jsonl` (data e hora **UTC** da
abertura) e grava a 1ª linha, `sessao_iniciada`. **Uma linha JSON por evento**, em UTF-8,
terminada em quebra de linha, **descarregada ao disco a cada linha** (a API de descarga e a de
anexar são conferidas na implementação, OQ 5; `store_line` devolve `bool`, e a falha é lida,
R8). Ao sair do jogo grava `sessao_encerrada` e fecha.

**R3. Campos comuns** (toda linha): `t` (tipo do evento), `n` (número da linha, de 0, na sessão),
`ms` (milissegundos desde o início da sessão, relógio monotônico), `run` (índice da run na
sessão, de 1; 0 fora de run) e, só na linha 0, `schema` (versão do esquema, 1).

**R4. Eventos do MVP** (nenhum é por golpe ou esquiva; cada linha é pequena, < 2 KB):

| `t` | Quando | Campos (além dos comuns) | Fonte |
|---|---|---|---|
| `sessao_iniciada` | abertura | `schema`, `versao` (do jogo), `impressao` (curta, 4 hex), `os` (família: windows, linux, macos), `data_utc` | RNG, Conteúdo R12 |
| `run_iniciada` | ao criar a seed | `seed` (texto), `impressao` (completa, 64 hex), `regiao`, `estado_inicial` = `arma`, `doutrina` e `oficina` (nível de cada melhoria; vazio no MVP), como o RNG R7 | RNG, Run |
| `camara` | ao **limpar** (o santuário fecha no `camara_limpa`) ou ao encerrar a run dentro dela | `indice`, `p`, `tipo` (`combate`, `santuario`), `ms_inicio` (o `ms` em que a câmara abriu), `duracao_s`, `vida_max`, `dano_recebido`, `abates`, `vida_fim`, `resultado` (`limpa`, `morte`, `abandono`) | Run (câmara entrou), Câmaras, Combate |
| `oferta` | `oferta_aberta` | `indice_camara` (o índice atual, vindo da Run), `cartas` (lista de `id` + `raridade`), `trocas` | Bênçãos, Run |
| `oferta_trocada` | `oferta_trocada` | `cartas`, `trocas` (restantes) | Bênçãos |
| `bencao` | `bencao_tomada` | `id`, `raridade`, `trocas_restantes` (as `trocas` da última `oferta` ou `oferta_trocada`) | Bênçãos |
| `porta` | porta escolhida | `indice_camara`, `tipo` escolhido, `opcoes` (tipos oferecidos) | Portas (evento novo, OQ 7), Run (caminho) |
| `morte` | `jogador_morreu` | `indice`, `causa` (`tipo_inimigo`, `ataque`; **`null` se o Combate não os fornecer**, sem `TL3`), `vida_max` | Combate (campos pedidos, OQ 7) |
| `run_encerrada` | `run_encerrada` | o **resumo da Run R7** (10 campos: motivo, seed, arma, câmaras limpas, bênçãos tomadas, Fragmentos coletados, bônus de vitória, total, abates, duração), `caminho` (porta, bênção e troca em ordem), `fragmentos_por_origem` (soma dos `delta` positivos de `saldo_mudou` por `origem` na run) | Run, RNG, Economia |
| `sessao_encerrada` | saída do jogo pelo menu, telemetria desligada ou limite | `motivo` (`saida`, `desligada`, `limite`) | — |

**R5. Contadores da câmara.** A Run avisa **"câmara entrou"** (a Câmaras só emite `camara_limpa`) e emite o **passo vivo em Jogo** (a Run F3 já o conta: sem pausa, Bênção nem Transição). Ao entrar numa câmara a Telemetria zera `dano_recebido`, `abates` e
a `duracao`. `dano_recebido` soma a **Vida perdida** de cada `jogador_atingido` (sem descontar cura nem recuperação da recusa de morte) (o que o escudo
absorveu **não** conta, Combate R17); `abates` conta `inimigo_morreu` na câmara; a duração são os
**passos vivos em estado Jogo** (como a Run F3: sem pausa, Bênção nem Transição, **incluindo
hitstop**) ÷ 60. O santuário grava `dano_recebido` 0 e `abates` 0.

**R6. Opções.** `telemetria_ligada` (padrão **ligado**) vive na configuração do usuário (não é
Save). Desligada: **nenhum arquivo** é aberto nem escrito. **Desligar** no meio da sessão fecha o
arquivo com `sessao_encerrada` (`desligada`) e vai a Desligada. **Ligar** no meio vai ao estado
**Armada**: o arquivo novo abre na próxima `run_iniciada`, começa com `sessao_iniciada` (`n` volta a
0, `schema` de novo, `run` **continua** a contagem da sessão). **Parada por falha**: religar não
ajuda, só volta na próxima sessão; **Parada por limite**: ligar abre arquivo novo (Armada). As
opções ganham **"Abrir pasta de telemetria"** e **"Apagar dados"** (apaga só `sessao-*.jsonl`
da pasta, depois de uma confirmação; um arquivo que não puder ser apagado, por exemplo aberto por
outra instância, é ignorado com `TL1` e não para a gravação). Na **primeira execução** o jogo
mostra um **aviso único** de que a telemetria é local e pode ser desligada (spec no GDD de
Opções, OQ 5).

**R7. Privacidade.** Só dados de design. **Nunca** gravar: nome do usuário ou da máquina,
caminho absoluto, IP, identificador de pessoa ou de dispositivo, texto livre, hora local com
fuso. A data é UTC. **Sem rede**: nada sai da máquina sozinho; o playtester envia o arquivo se
quiser. A `seed` é o texto do RNG (em debug só hex, RNG R8; não é dado pessoal), `impressao` e `versao` também não identificam pessoa. A `impressao` da `sessao_iniciada` vale só para o **início** da sessão; a da `run_iniciada` é a da run.

**R8. Falhas e avisos.** Se abrir, gravar ou descarregar falhar (disco cheio, sem permissão, caminho
inválido), a Telemetria registra **um** `TL1` no log do motor, **para de gravar na sessão** e
fica no estado Parada por falha; **sem nova tentativa em laço, sem aviso ao jogador no MVP e
sem atrasar o jogo**. Cada gravação é de linha curta e síncrona, e o custo medido é parte da
validação (F4, OQ 3; avisos TL1 a TL3).

**R9. Tamanho e retenção.** A Telemetria só grava uma linha se `tamanho + linha + reserva (512 B)
≤ max_bytes_sessao`; a **reserva** garante espaço para `sessao_encerrada` (`limite`). Ao não caber
mais, escreve esse `sessao_encerrada` e para (Parada por limite): o arquivo **nunca passa do
limite**. Ao iniciar a sessão, mantém só as últimas `max_sessoes` (20) e apaga as mais
antigas (só os `sessao-*.jsonl`, ordenados pelo texto da data no nome; falha ao apagar: `TL1`, ignorada).

**Avisos** (log, nunca erro de jogo): **`TL1`** erro de arquivo (abrir, gravar, descarregar,
apagar); **`TL2`** custo de gravação acima do orçamento (F4); **`TL3`** campo ausente ou
desconhecido num evento, uma vez por tipo.

**R10. Fechamento brusco.** Como cada linha é descarregada ao ser escrita, no máximo a **última
linha** pode ficar truncada; o leitor **ignora linha que não é JSON válido**. Sessão sem
`sessao_encerrada` = encerrada de forma abrupta.

**R11. Uso.** O `/balance-check`, o playtest e as ferramentas em `tools/` leem o `.jsonl`
(sozinhos; o `schema` é versionado). Ex.: dano por câmara ÷ `vida_max` contra o alvo 0,25 da IA
(IA R12, OQ 10); duração por câmara contra Câmaras AC-CO-27 (câmara 0: 10–25 s; câmara 4: 25–60 s, proposta) e o dano contra Câmaras OQ 10; escolhas e raridades contra Bênçãos F;
tempo do clique em "Jogar" à 1ª câmara (Run OQ 9, ≤ 3 s) com o `ms` de `run_iniciada` (o "Jogar" cria a run) e o `ms_inicio` da 1ª `camara`. As ferramentas de análise ficam **fora** deste GDD.

**R12. Nova run e abandono.** Cada run abre com `run_iniciada` e fecha com `run_encerrada`
(vitória, morte ou abandono); a Nova run incrementa `run`. Abandonar encerra a câmara em
curso com `resultado` `abandono`.

**R13. Injeção.** Recebe os eventos por interface (incluindo "câmara entrou" e o passo vivo em Jogo, da Run), o relógio monotônico e o **escritor de
arquivo** (testes usam um escritor em memória e um que falha) e `TelemetriaTuning`. Os testes
montam tudo sem disco.

**R4-P. Eventos e campos de Pactos (emenda Pactos, 2026-11-15).** Pedidos de
`run-e-regioes.md` R7-P e de `vinculo-e-pactos.md` V45. Acrescenta à R4; o resto
não muda. O `schema` passa a **2** (campos novos em linhas existentes e tipos novos).

| `t` | Quando | Campos (além dos comuns) | Fonte |
|---|---|---|---|
| `run_iniciada` (ampliado) | ao criar a seed (com Pactos, em `dupla_confirmada`, RNG R2-P) | `estado_inicial` ganha `dupla` (lista `[campo, reserva]` de ids de `CurseDef`; vazia fora de Pactos, um item ou itens vazios quando a Run assim mandar) e `pactos` (objeto: `especies` = lista de `{id, nivel}` das pactuadas, `encontro_pendente`, `primeiro_encontro_visto`, `runs_pactos_sem_encontro`; `null` fora de Pactos), como o RNG R7-P | RNG, Run, Vínculo |
| `run_encerrada` (ampliado) | `run_encerrada` | o resumo passa a **12 campos** (Run R7-P): os 10 de antes, `desfecho_chefe` (`abatido`, `exorcizado`, `pactuado` ou `nenhum`) e `dupla` (ids de campo inicial e reserva; vazia fora de Pactos ou com 0 pactuadas) | Run |
| `encontro_pacto` | quando o Vínculo resolve o encontro da run | `indice_camara`, `especie`, `resultado` (`pactuada`, `reafirmada`, `deixada`, `voltara`, `fugiu`, `abandonado`), `vida_restante` (Vida da acuada no desfecho, inteiro) | Vínculo (V45) |
| `pacto` | a cada pacto registrado | `especie`, `origem` (`primeiro`, `encontro`, `chefe`) | Vínculo (V45) |
| `vinculo_fim_run` | quando o Vínculo fecha a run (`vinculo_atualizado`, Vínculo V20) | `especies`: lista, uma entrada por espécie da dupla, com `id`, `pontos_run`, `vinculo_pontos`, `nivel`, `subiu_nivel` (bool) | Vínculo (V45) |

Regras de ordem e de `run`:

- **`pacto` de `origem = primeiro`** acontece na Escolha de arma (Vínculo V3), antes
  de `run_iniciada`. A linha sai com `run` = **0** (fora de run, R3), e as
  ferramentas a ligam à `run_iniciada` seguinte. Alternativa
  recusada: segurar a linha até a `run_iniciada`, o que obrigaria a Telemetria a
  guardar estado.
- **`vinculo_fim_run`** sai **depois** de `run_encerrada` e antes de qualquer
  `run_iniciada` seguinte, com o mesmo `run`: o Vínculo consolida ao receber
  `run_encerrada` (V20, V42).
- **`encontro_pacto`** sai uma vez por run, no máximo (Vínculo V6), sempre antes da
  `run_encerrada` da mesma run.
- Runs de Lâmina e Ressonância não geram nenhuma das três linhas novas (Vínculo V21).

O nome dos sinais que o Vínculo emite para cada linha é do Vínculo (V45); a
Telemetria só os escuta (R1).

**R4-A. Escolha de ramo e de reino (emenda Alpha, 2026-11-22).** Pedido de
`run-e-regioes.md` R7-A, R10-A e de `portas-e-recompensas.md` R6-A (tarefa 44).
Acrescenta à R4 e à R4-P. O `schema` passa a **3**.

> **Pilar(es): Rejogabilidade, Profundidade — Evidência de conclusão:** AC-TL-41 a
> AC-TL-45 verdes; o `/balance-check` lê de um arquivo de playtest a taxa de escolha de
> cada ramo, a renda por run (alvo 22–30, Run F2-A) e a duração por tipo de sala
> (Câmaras F5-A).

| `t` | Quando | Campos (além dos comuns) | Fonte |
|---|---|---|---|
| `reino` (novo) | `reino_entrou` (inclusive o reino_0, logo depois de `run_iniciada`) | `reino` (id), `ordem`, `d`, `tier`, `ramo` (`seguro`, `arriscado` ou `unico`), `descoberto_antes` (bool: já estava em `reinos_vistos` do perfil) | Run, Save |
| `ramo` (novo) | `ramo_escolhido` | `de` (id), `para` (id), `opcoes` (ids dos portais, esquerda → direita), `recompensas` (tipo mostrado em cada portal, mesma ordem) | Run, Portas |
| `camara` (ampliado) | como antes | + `reino` (id), `indice_sala` (0–6), `camada` (0–4), `modelo` (id do `RoomModelDef`); `tipo` aceita os 7 tipos (Câmaras R1-A); `indice` passa a ser o nº da sala na run (0–34) | Run, Câmaras |
| `porta` (ampliado) | porta escolhida | + `reino`, `indice_sala` (da sala limpa), `destino_modelo`; `opcoes` vira lista de `{modelo, recompensa}` (recompensa `null` em pacífica e chefe) | Portas |
| `altar` (novo) | resposta ao altar | `reino`, `aceitou` (bool), `custo_vida` (inteiro) | Portas (R14-A) |
| `run_encerrada` (ampliado) | como antes | resumo de **15 campos** (Run R7-A): + `reinos`, `ramos`, `reino_final`; `caminho` inclui ramos e salas (RNG R7-A) | Run |

Ordem: `reino` sai antes da 1ª `camara` do reino; `ramo` sai antes do `reino` que ele
abre. Não há linha por reino concluído: o resumo já traz `salas_limpas` e
`desfecho_chefe` de cada um. Um leitor de `schema` 2 ignora os tipos novos (R10: linha
desconhecida não quebra a leitura).

### States and Transitions

| Estado | Entra quando | Sai para |
|---|---|---|
| Desligada | `telemetria_ligada` falso | Armada (ligar) |
| Armada | ligar no meio da sessão, ou depois de Parada por limite | Aberta (próxima `run_iniciada`), Desligada |
| Aberta | sessão iniciada com a opção ligada, ou a `run_iniciada` seguinte à Armada | Desligada (desligar), Parada por falha (R8), Parada por limite (R9), Encerrada (sair) |
| Parada por falha | erro de arquivo | Encerrada (sair); religar não ajuda, só volta na próxima sessão |
| Parada por limite | o arquivo não comporta mais linhas (R9) | Armada (ligar), Encerrada (sair) |
| Encerrada | saída do jogo | — |

### Interactions with Other Systems

| Sistema | Fornece à Telemetria | Recebe da Telemetria | Dono da interface |
|---|---|---|---|
| Run e regiões | início e fim de run, resumo (R7), caminho, abandono | nada | Run |
| Bênçãos (Tradições) | `oferta_aberta`, `oferta_trocada`, `bencao_tomada` | nada | Bênçãos |
| RNG com seed | seed, versão, impressão, estado inicial | nada | RNG |
| Câmaras e ondas | câmara nova, `camara_limpa`, tipo, `p` | nada | Câmaras |
| Combate núcleo | `jogador_atingido`, `inimigo_morreu`, `jogador_morreu` (causa) | nada | Combate |
| Portas e recompensas | porta escolhida e opções | nada | Portas |
| Economia de Fragmentos | `saldo_mudou` (origem) para `fragmentos_por_origem` | nada | Economia |
| Conteúdo orientado a dados | `TelemetriaTuning`, impressão do catálogo | nada | Conteúdo |
| Vínculo e pactos (emenda Pactos, 2026-11-15) | `encontro_pacto`, `pacto`, `vinculo_fim_run`; perfil para o estado inicial (via RNG R7-P) | nada | Vínculo |
| Run e regiões (emenda Pactos, 2026-11-15) | resumo com `desfecho_chefe` e `dupla` (R7-P) | nada | Run |
| Opções / menus | `telemetria_ligada`, "Abrir pasta", "Apagar dados" | estado atual | Opções (reservado) |
| `/balance-check`, playtest, `tools/` | — | leem o arquivo | fora do jogo |

## Formulas

**F1. Duração da câmara.** `duracao_s = passos_vivos_em_Jogo / 60`, gravada com
`casas_decimais_duracao` (2) casas. Os passos incluem os de hitstop e excluem pausa, Bênção e
Transição (R5). Ex.: 1 044 passos → 17,40 s.

**F2. Dano relativo da câmara** (calculado pelas **ferramentas**, não pelo jogo):
`dano_rel = dano_recebido / vida_max` (ambos gravados na linha `camara`). O alvo da IA é 0,25
por câmara (IA R12). Ex.: 20 de dano com `vida_max` 80 → 0,25; 28 com 80 → 0,35 (acima do alvo).

> **Substituída pela F3-P** (emenda Pactos, 2026-11-15): com o chefe, o Limiar tem 7
> câmaras (Run R3-P) e a conta de tamanho vale na F3-P abaixo. Esta F3 (6 câmaras, 21
> linhas) fica como registro do aprovado e base da F3-P; o AC-TL-28 segue nela até o
> chefe entrar na fixture, e o AC-TL-40 cobre a F3-P.

**F3. Tamanho de uma run no Limiar (caso máximo, sem chefe — substituída pela F3-P).** No Limiar (6 câmaras, índices 0–5, santuário
no 3) há **5 portas** (3 livres, depois dos índices 0, 1 e 3, e 2 forçadas, depois do 2 e do 4) e, no máximo, **4 ofertas** (nos índices 0, 1, 2 e 4: a recompensa
da câmara pode ser bênção, Fragmentos ou cura, Portas R9; o santuário não oferece bênção e o índice 5 não dá recompensa).
Linhas de uma run vencedora no teto: 1 `run_iniciada` + 6 `camara` + 4 `oferta` + 4 `bencao` + 5
`porta` + 1 `run_encerrada` = **21** (+ 1 `oferta_trocada` por troca, base 0; + 1 `morte` numa
derrota; + `sessao_iniciada` e `sessao_encerrada` por sessão). Com ~300 B por linha, 600 B em
`run_iniciada` e ~1 KB em `run_encerrada`: `19 × 300 + 600 + 1 000` = **7 300 B**, ou
`2 097 152 / 7 300` ≈ **287 runs** em `max_bytes_sessao` (2 MiB). Folga grande, por isso o limite só protege.

**F4. Custo de gravação.** Cada linha custa ≤ `orcamento_linha_ms` (1 ms, para linhas ≤ 2 KB) e o
total de um passo ≤ `orcamento_passo_ms` (3 ms). O pior passo real é a **morte**: `camara`
(`morte`) + `morte` + `run_encerrada` (~1 KB) = 3 linhas ≤ 3 ms de 16,7. A `camara` e a `oferta`
(passos seguidos) e a `porta` (escolha do jogador, depois) não caem no mesmo passo. Passar dos
orçamentos não derruba nada: só conta o aviso `TL2` (R8).

**F3-P. Tamanho de uma run de Pactos no Limiar (emenda Pactos, 2026-11-15).** Com o
chefe, o Limiar tem **7** câmaras (Run R3-P). Caso máximo, uma run vencedora de
Pactos que é a primeira (V3 primeiro pacto, G1 força o encontro, pacto com o chefe):

`linhas = 1 run_iniciada + 7 camara + 4 oferta + 4 bencao + n_portas + 1 run_encerrada + 1 encontro_pacto + 3 pacto + 1 vinculo_fim_run`

| Variável | Tipo | Faixa | Descrição |
|---|---|---|---|
| `n_portas` | int | 5–6 | 6 no Limiar com chefe (Portas R6-P abre 1 porta forçada depois do índice 5 para o chefe); 5 sem chefe |
| linhas curtas | int | 24–25 | `camara`, `oferta`, `bencao`, `porta`, `encontro_pacto`, `pacto`, ~300 B cada |
| `run_iniciada` | — | ~900 B | 600 B de antes + ~300 B de `pactos` e `dupla` |
| `run_encerrada` | — | ~1 100 B | ~1 000 B de antes + 2 campos |
| `vinculo_fim_run` | — | ~400 B | até 2 espécies |
| `bytes_run` | int | 9 600–9 900 B | soma |

Com `n_portas = 6`: 28 linhas; `25 × 300 + 900 + 1 100 + 400` = **9 900 B**;
`2 097 152 / 9 900` ≈ **211 runs** por sessão. Saída limitada (as contagens são
tetos das regras de cada dono). Uma run de Lâmina ou Ressonância com o chefe:
`1 + 7 + 4 + 4 + 6 + 1 = 23` linhas, `21 × 300 + 600 + 1 100` = **8 000 B**. O limite
de 2 MiB continua só protegendo.

**F4-P. Pior passo com Pactos (emenda Pactos, 2026-11-15).** Morte com encontro ainda
em aberto: `camara` (`morte`) + `encontro_pacto` (se o Vínculo resolver no mesmo
passo) + `morte` + `run_encerrada` + `vinculo_fim_run` = **5 linhas** no mesmo
passo. No teto de `orcamento_linha_ms` (1 ms) isso daria 5 ms > `orcamento_passo_ms`
(3 ms). Nada muda na regra: passar do orçamento só conta `TL2` (R8). O custo real
por linha deve ficar bem abaixo do teto (OQ 3). **[a confirmar]** Se a medição der
`TL2` nesse passo, a saída é subir `orcamento_passo_ms` para 5,0 (dentro da faixa
1,0–8,0), não cortar linhas.

**F3-A. Tamanho de uma run vencedora na árvore (emenda Alpha, 2026-11-22).**

`linhas = 1 run_iniciada + 7 reino + 6 ramo + 35 camara + n_portas + n_ofertas + n_bencaos + n_altar + 1 run_encerrada` (+ linhas de Pactos da F3-P)

| Variável | Tipo | Faixa | Descrição |
|---|---|---|---|
| `n_portas` | int | 28 | 4 portas por reino (camadas 0–3) × 7; a do chefe é o `ramo` |
| `n_ofertas`, `n_bencaos` | int | 8–22 cada | Portas F3-A (bênçãos por run, com altar) |
| `n_altar` | int | 0–7 | um por reino no caminho do altar |
| `run_encerrada` | — | ~2 500 B | resumo com `reinos` (7 itens) e `caminho` maior |

Caso máximo: `1 + 7 + 6 + 35 + 28 + 22 + 22 + 7 + 1` = **129** linhas;
`127 × 300 + 900 + 2 500` ≈ **41 500 B**; `2 097 152 / 41 500` ≈ **50 runs** por sessão
(uma run leva 20–35 min: 50 runs passam de 16 h de jogo). O limite de 2 MiB continua só
protegendo. **Pior passo** sem mudança (F4, F4-P): a morte num chefe intermediário grava
as mesmas linhas da morte no Limiar.

**F5. Retenção.** Ao iniciar a sessão: `apagar = max(0, existentes − (max_sessoes − 1))`, as mais
antigas primeiro (pelo nome, que ordena por data UTC). Ex.: 20 existentes e `max_sessoes` 20 →
apaga 1; 12 existentes → apaga 0.

## Tuning Knobs

`TelemetriaTuning` (tipo no Conteúdo, dono: Telemetria local):

| Knob | Padrão | Faixa | Categoria | Efeito |
|---|---|---|---|---|
| `max_bytes_sessao` | 2 097 152 | 262 144–16 777 216 | gate | tamanho máximo do arquivo de uma sessão |
| `max_sessoes` | 20 | 5–100 | gate | quantos arquivos a pasta guarda |
| `orcamento_linha_ms` | 1,0 | 0,2–5,0 | feel | custo de gravação por linha acima do qual conta `TL2` |
| `orcamento_passo_ms` | 3,0 | 1,0–8,0 | feel | custo de gravação por passo acima do qual conta `TL2` |
| `casas_decimais_duracao` | 2 | 1–3 | feel | casas de `duracao_s` |

`telemetria_ligada` **não** é knob de design: é preferência do usuário (padrão ligada, R6).

## Edge Cases

- **Sem permissão ou disco cheio ao abrir a pasta:** `TL1` no log, estado Parada por falha, o
  jogo segue sem arquivo (R8).
- **Pasta `user://telemetria/` não existe:** é criada na abertura; se não puder, `TL1`.
- **Falha no meio da sessão:** para de gravar; a linha em curso pode ficar truncada (R10).
- **Dois jogos ao mesmo tempo (duas instâncias):** nomes com a hora UTC até o segundo podem
  colidir; no conflito, o nome ganha o sufixo `-2`, `-3`.
- **Relógio do sistema errado:** o nome do arquivo e `data_utc` ficam errados, mas `ms` é monotônico
  e `n` ordena as linhas; sem outro efeito.
- **Arquivo chega a 2 MB:** escreve `sessao_encerrada` (`limite`) e para; a run em curso fica sem o
  resto do registro (F3: só acontece em ~285 runs).
- **Run abandonada na câmara:** `camara` com `resultado` `abandono` e `run_encerrada` com motivo
  `abandono` (R12).
- **Morte na mesma câmara de uma bênção em curso:** a `oferta` já gravada permanece; a `bencao`
  só existe se `bencao_tomada` ocorreu; a `camara` fecha com `morte`.
- **Recusa de morte (Combate V11):** não é morte; nenhuma linha `morte`; o `dano_recebido` soma o `vida_perdida` do `jogador_atingido` que a causou, **sem descontar** a recuperação.
- **Morte e `camara_limpa` no mesmo passo:** vale a morte (Run R5): uma só `camara` com `resultado` `morte`.
- **Apagar dados ou retenção com arquivo aberto por outra instância:** a falha ao apagar é ignorada com `TL1` e a gravação segue.
- **Santuário:** grava `camara` com `tipo` `santuario`, dano 0, abates 0 e `duracao_s` (da entrada até o `camara_limpa`, que no santuário é imediato, Câmaras).
- **Desligar com a run em curso:** fecha o arquivo (`desligada`); a run termina sem registro; ligar
  de novo só vale na próxima run (R6).
- **Sair do jogo pelo menu no meio da run:** grava `camara` em curso como `abandono` e `sessao_encerrada` (`saida`), **sem** `run_encerrada`. **Matar o processo:** nenhuma das duas; o leitor trata como abrupta (R10).
- **Evento recebido de um sistema depois de a Telemetria parar:** descartado sem erro.
- **Evento com campo desconhecido ou ausente:** a linha sai com o campo `null` e `TL3` conta uma
  vez por tipo; nunca falha.
- **Nova run no mesmo passo do fim da anterior:** `run_encerrada` primeiro, `run_iniciada` depois,
  com `run` incrementado.
- **Apagar dados com a sessão aberta:** o arquivo da sessão em curso **não** é apagado; fecha e
  apaga na próxima sessão.
- **Pasta com arquivos que não são `sessao-*.jsonl`:** nunca apagados (R6, R9).
- **Pausa ou Bênção aberta:** `ms` continua a correr (monotônico), a duração da câmara **não**
  (F1).
- **(emenda Pactos, 2026-11-15) Primeiro pacto com a Telemetria Armada:** a linha
  `pacto` (`primeiro`) chega antes de `run_iniciada`, quando o arquivo ainda não abriu
  (R6: Armada só abre na `run_iniciada`). A linha se perde; nenhum `TL3`. O perfil da
  `run_iniciada` seguinte já mostra a espécie pactuada.
- **(emenda Pactos) Sair do jogo pelo menu no meio de uma run de Pactos:** o Vínculo
  consolida a run como abandono (Vínculo V20b). A Telemetria grava `camara`
  (`abandono`), o `encontro_pacto` com `abandonado` se o encontro estava em aberto e
  o Vínculo o emitir, `vinculo_fim_run` e `sessao_encerrada` (`saida`), **sem**
  `run_encerrada` (como antes).
- **(emenda Pactos) Pacto com o chefe:** `pacto` (`chefe`) sai antes de
  `run_encerrada`, cujo resumo traz `desfecho_chefe = pactuado`.
- **(emenda Pactos) Run de Pactos com 0 ou 1 espécie pactuada:** `dupla` com o que a
  Run mandar (vazia ou um id); `vinculo_fim_run.especies` tem 0 ou 1 entrada.
- **(emenda Pactos) Leitor com arquivo de `schema` 1:** as ferramentas tratam os
  campos novos como ausentes; o jogo nunca lê (R1).

## Dependencies

| Sistema | Direção | Natureza | Interface |
|---|---|---|---|
| Run e regiões | entra | por contrato | início e fim de run, resumo (R7), caminho, abandono |
| Bênçãos (Tradições) | entra | por contrato | `oferta_aberta`, `oferta_trocada`, `bencao_tomada` |
| RNG com seed | entra | por contrato | seed, versão, impressão, estado inicial, caminho |
| Câmaras e ondas | entra | leitura | câmara nova, câmara limpa e tipo (`camara_limpa`), `p` |
| Run e Combate (duração e dano) | entra | leitura | a duração vem dos sinais da Run (passo vivo em Jogo, R5); o dano recebido vem do Combate (`jogador_atingido`) |
| Combate núcleo | entra | leitura | `jogador_atingido`, `inimigo_morreu`, `jogador_morreu` (causa) |
| Portas e recompensas | entra | leitura | porta escolhida e opções |
| Economia de Fragmentos | entra | leitura | `saldo_mudou(saldo, delta, origem)` |
| Conteúdo orientado a dados | entra | rígida | `TelemetriaTuning`, impressão do catálogo |
| Opções / menus (reservado) | entra e sai | por contrato | `telemetria_ligada`, "Abrir pasta", "Apagar dados" |
| `/balance-check`, playtest, `tools/` | sai | leitura do arquivo | `.jsonl`, `schema` versionado |

**Acréscimos (emenda Pactos, 2026-11-15).**

| Sistema | Direção | Natureza | Interface |
|---|---|---|---|
| Vínculo e pactos | entra | por contrato (V45) | `encontro_pacto`, `pacto`, `vinculo_fim_run`; perfil no estado inicial. Vínculo já lista a Telemetria (Dependencies, "Suave") |
| Run e regiões | entra | por contrato (R7-P) | resumo de 12 campos com `desfecho_chefe` e `dupla` |
| RNG com seed | entra | por contrato (R7-P) | estado inicial com `pactos` e `dupla` |

Nenhum sistema depende da Telemetria para **rodar**: sem ela o jogo é idêntico.

## Visual/Audio Requirements

- Sem visual nem áudio no jogo: a Telemetria é invisível ao jogador.
- Só as opções do menu (R6): "Telemetria local" (liga/desliga), "Abrir pasta de telemetria" e
  "Apagar dados" com uma confirmação.

## Game Feel

- **Zero impacto percebido:** gravação síncrona de linha curta (≤ 1 ms por linha, ≤ 3 ms por
  passo, F4); nenhum travamento, aviso nem tela.
- Nenhuma mudança em hitstop, latência de entrada ou ritmo de nenhum sistema.

## UI Requirements

- Três itens no menu de opções (R6), dentro do GDD de Acessibilidade e opções (reservado):
  liga/desliga (padrão ligado, com texto "só neste computador, nada é enviado"), "Abrir pasta"
  e "Apagar dados" (confirmação).
- Nenhuma tela própria. Sem aviso quando a Telemetria para por falha (R8).

## Cross-References

- RNG Interactions (linhas de Telemetria local) e Edge Cases; Run R7, F3, OQ 7 e OQ 9; Bênçãos
  R5 (eventos); IA R12 e OQ 10 (`alvo_dano_camera`); Câmaras OQ 10 e AC-CO-27; Combate R17
  (Vida perdida), `jogador_morreu` (causa); Economia R8.
- Índice: linha 35.

## Acceptance Criteria

Tipos: [L] lógica (unitário, escritor de arquivo e relógio falsos), [I] integração.

- **AC-TL-01 [L] R2 — abertura.** Com a opção ligada, a sessão cria `sessao-AAAAMMDD-HHMMSS.jsonl` (UTC) e a linha 0 é `sessao_iniciada` com `schema` 1, `versao`, `impressao` (4 hex), `os` e `data_utc`.
- **AC-TL-02 [L] R3 — campos comuns.** Toda linha tem `t`, `n` (0, 1, 2… sem buracos), `ms` (não decrescente) e `run`; `schema` só na linha 0.
- **AC-TL-03 [L] R2 — descarga.** O escritor falso recebe uma chamada de descarga depois de cada linha.
- **AC-TL-04 [L] R4 — `run_iniciada`.** Ao criar a seed grava `seed` (texto), `impressao` (64 hex), `regiao` e `estado_inicial` (`arma`, `doutrina`, `oficina` vazia no MVP); `run` = 1 na 1ª run da sessão.
- **AC-TL-05 [L] R4/R5 — câmara.** Uma câmara com `jogador_atingido` (Vida perdida 8 e 12; um golpe de 6 todo absorvido pelo escudo) e 3 `inimigo_morreu`: `dano_recebido` 20, `abates` 3, `resultado` `limpa`.
- **AC-TL-06 [L] F1/R5 — duração.** 1 044 passos vivos em Jogo (incluindo 30 de hitstop) com 600 passos de pausa e 120 de Bênção: `duracao_s` 17,40.
- **AC-TL-07 [L] R5 — santuário.** Câmara do santuário: `tipo` `santuario`, `dano_recebido` 0, `abates` 0.
- **AC-TL-08 [L] R4 — oferta e escolha.** `oferta_aberta` com 3 cartas grava `oferta` (3 `id` + `raridade`, `trocas`); `oferta_trocada` grava `oferta_trocada`; `bencao_tomada` grava `bencao` com `trocas_restantes`.
- **AC-TL-09 [L] R4 — porta.** Uma porta escolhida grava `porta` com o `tipo` escolhido e as `opcoes` oferecidas.
- **AC-TL-10 [L] R4 — morte.** `jogador_morreu` grava `morte` com `causa` (`tipo_inimigo`, `ataque`) quando o Combate os fornece e `causa: null` (sem `TL3`) quando não; uma `recusou_morte` **não** grava `morte` e o `dano_recebido` soma o `vida_perdida` do golpe sem descontar a recuperação.
- **AC-TL-11 [L] R4/R12 — fim de run.** `run_encerrada` grava o resumo de 10 campos da Run R7, o `caminho` em ordem e `fragmentos_por_origem`; vitória, morte e abandono geram uma linha cada.
- **AC-TL-12 [L] R12 — abandono.** Abandonar na câmara 2: `camara` com `resultado` `abandono`, depois `run_encerrada` com motivo `abandono`.
- **AC-TL-13 [L] R12 — nova run.** `run_encerrada` vem antes de `run_iniciada`; `run` passa de 1 para 2.
- **AC-TL-14 [L] R1/R13 — só escuta.** A Telemetria não chama nenhum método de escrita de qualquer sistema; roda com eventos e escritor falsos, sem disco.
- **AC-TL-15 [L] R6 — desligada.** Com `telemetria_ligada` falso, nenhum arquivo é criado nem aberto durante a sessão inteira.
- **AC-TL-16 [L] R6 — desligar e ligar.** Desligar com a run em curso: `sessao_encerrada` (`desligada`) e o arquivo fecha (Desligada); ligar vai a Armada; a próxima `run_iniciada` abre arquivo novo com `sessao_iniciada` (`n` = 0, `schema` 1) e `run` continuando a contagem; após Parada por falha, ligar não abre arquivo.
- **AC-TL-17 [L] R7 — privacidade.** Nenhuma linha de uma sessão de teste contém o nome do usuário, um caminho absoluto, IP, nome da máquina ou hora local com fuso; `data_utc` termina em `Z`; `seed` (só hex em debug) e `impressao` contêm só os caracteres esperados.
- **AC-TL-18 [L] R8 — falha ao abrir.** Escritor que falha ao abrir: um erro (`TL1`), estado Parada por falha, o jogo continua e nenhum evento posterior lança erro.
- **AC-TL-19 [L] R8 — falha no meio.** Escritor que falha na 10ª linha: para de gravar, nenhuma nova tentativa, sem aviso ao jogador, sem exceção.
- **AC-TL-20 [L] R9/F3 — limite.** Com `max_bytes_sessao` pequeno (4 KB): a última linha de dados cabe com a reserva de 512 B, `sessao_encerrada` (`limite`) é a última e o arquivo final é **≤ 4 096 B**; nenhuma linha depois.
- **AC-TL-21 [L] R9/F5 — retenção.** Com 20 arquivos e `max_sessoes` 20 ao iniciar: apaga 1 (o mais antigo); com 12: nenhum; um arquivo `outro.txt` na pasta nunca é apagado.
- **AC-TL-22 [L] R10 — truncamento.** Um arquivo cuja última linha está cortada: o leitor de teste ignora só essa linha e lê as demais; sem `sessao_encerrada` = sessão abrupta.
- **AC-TL-23 [L] R2 — nome repetido.** Duas sessões abertas no mesmo segundo ganham `-2` no nome da segunda.
- **AC-TL-24 [L] Edge — campo ausente.** Evento com campo faltando: a linha sai com `null` e `TL3` conta uma vez por tipo; sem falha.
- **AC-TL-25 [L] F4 — orçamento.** Um escritor que demora 4 ms por linha conta `TL2` e a gravação continua (não derruba nada).
- **AC-TL-26 [L] R6 — Apagar dados.** "Apagar dados" apaga só `sessao-*.jsonl`, depois da confirmação, e não apaga o arquivo da sessão em curso.
- **AC-TL-27 [L] F2/R11 — leitura.** A fixture de uma sessão (3 runs) lida pelo leitor de teste calcula `dano_rel` por câmara (ex.: 20/80 = 0,25) sem o jogo.
- **AC-TL-28 [I] R4 — run completa.** Uma run de 6 câmaras no Limiar com Run, Câmaras, Bênçãos, Portas e Combate reais e a fixture "todas as portas livres dão bênção: ofertas nos índices 0, 1, 2 e 4": 21 linhas de run na ordem esperada (F3) e `run_encerrada` com os 10 campos do resumo da Run por nome.
- **AC-TL-29 [L] R5 — morte e limpeza.** `jogador_morreu` e `camara_limpa` no mesmo passo: uma só `camara` com `resultado` `morte`.
- **AC-TL-30 [L] R1 — o jogo nunca lê.** Nenhum símbolo de leitura do arquivo é chamado fora do leitor de teste (varredura do módulo).
- **AC-TL-31 [L] Edge — pasta inexistente e evento após parada.** Sem a pasta, ela é criada; se não puder, `TL1`; evento depois de Parada por falha é descartado sem erro.
- **AC-TL-32 [L] R6/R9 — apagar com arquivo aberto.** Um arquivo que não pode ser apagado é ignorado com `TL1` e a gravação segue.
- **AC-TL-33 [L] R4 — `ms_inicio`.** A 1ª `camara` traz `ms_inicio`, e `ms_inicio − ms(run_iniciada)` é o tempo do "Jogar" à 1ª câmara (Run OQ 9).

**Emenda Pactos (emenda Pactos, 2026-11-15)**

- **AC-TL-34 [L] R4-P — `run_iniciada` de Pactos.** Run de Pactos com dupla
  (`vulto_mudo`, `espreitador_da_fenda`): `estado_inicial` traz `dupla` nessa ordem e
  `pactos` com `especies` (`id` + `nivel`), `encontro_pendente`,
  `primeiro_encontro_visto` e `runs_pactos_sem_encontro`; numa run de Lâmina, `dupla`
  vazia e `pactos` `null`; a linha 0 da sessão tem `schema` 2.
- **AC-TL-35 [L] R4-P — resumo de 12 campos.** `run_encerrada` de uma vitória com
  `desfecho_chefe = pactuado` traz os 12 campos da Run R7-P por nome; uma morte
  traz `desfecho_chefe = nenhum`.
- **AC-TL-36 [L] R4-P — `encontro_pacto`.** O evento do Vínculo com índice 1,
  `espreitador_da_fenda`, `pactuada` e Vida 37 grava `encontro_pacto` com esses 4
  campos; um `resultado` fora da lista sai como está e conta `TL3` uma vez.
- **AC-TL-37 [L] R4-P — `pacto` e ordem.** Primeira run de Pactos: `pacto`
  (`primeiro`, `run` 0) antes de `run_iniciada`; `pacto` (`encontro`) e `pacto`
  (`chefe`) antes de `run_encerrada`; com a Telemetria Armada, o `pacto`
  (`primeiro`) não é gravado e nada falha.
- **AC-TL-38 [L] R4-P — `vinculo_fim_run`.** Depois de `run_encerrada`, com o mesmo
  `run`: uma entrada por espécie da dupla com `pontos_run`, `vinculo_pontos`, `nivel`
  e `subiu_nivel` (ex.: 19 → 50 pontos, nível 1 → 3, `subiu_nivel` verdadeiro); Nova
  run no mesmo passo: `run_encerrada`, `vinculo_fim_run`, `run_iniciada`.
- **AC-TL-39 [L] R4-P — outras Doutrinas.** Uma run de Ressonância completa não grava
  `encontro_pacto`, `pacto` nem `vinculo_fim_run`.
- **AC-TL-40 [I] F3-P — run de Pactos completa.** Run vencedora de Pactos no Limiar
  (7 câmaras) com Run, Câmaras, Bênçãos, Portas, Combate, Chefes e Vínculo reais, na
  fixture "primeira run de Pactos, todas as portas livres dão bênção, pactuar o
  chefe": o número de linhas da run é o da F3-P com o `n_portas` da emenda de Portas,
  na ordem esperada, e o arquivo fica abaixo de 12 KB para essa run.

**(emenda Alpha, 2026-11-22)**

- **AC-TL-41 [L] R4-A — `reino`.** Uma run que entra nos reinos 0, 2 e 3 grava 3 linhas
  `reino` com `ordem` 0, 2, 3, `ramo` `unico`, `arriscado`, `unico`, cada uma antes da 1ª
  `camara` do reino; com `reinos_vistos` = [~~`limiar`~~ `limiar_da_beira`], `descoberto_antes` é verdadeiro só
  na 1ª.
- **AC-TL-42 [L] R4-A — `ramo`.** Escolher o reino_2 no fim do reino_0 grava `ramo` com
  `de` ~~`limiar`~~ `limiar_da_beira`, `para` `veio_instavel`, `opcoes`
  [~~`reino_1`~~ `floresta_dos_sussurros`, `veio_instavel`] e as 2
  recompensas mostradas, antes da linha `reino` do reino_2.
- **AC-TL-43 [L] R4-A — `camara` e `porta`.** A sala 3 do reino_3 grava `camara` com
  `reino` ~~`reino_3`~~ `fornalha_morta`, `indice_sala` 3, `camada` 2, `modelo` `combate_denso`; a porta
  escolhida depois da sala 1 traz `opcoes` com 2 itens e recompensa `null` no altar.
- **AC-TL-44 [L] R4-A — resumo.** `run_encerrada` de uma vitória traz 15 campos, `reinos`
  com 7 itens e `reino_final` ~~`reino_8`~~ `garganta_da_beira`; o `schema` da `sessao_iniciada` é 3.

**(emenda Alpha, 2026-11-24, revisão final, decisão 6)** O campo `reino` (e `de`, `para`,
`opcoes`, `reinos`, `reino_final`) grava o **slug** da `RegionDef` (Conteúdo R2-A:
`limiar_da_beira`, `floresta_dos_sussurros`, `veio_instavel`, `fornalha_morta`,
`margem_alagada`, `escarpas_suspensas`, `observatorio_despedacado`, `fendas_cinzentas`,
`garganta_da_beira`). `reino_N` neste GDD é apelido de design, nunca valor gravado.
As fixtures de teste (FT-A e as dos AC-TL-41 a 45) usam os slugs; sessões antigas com
ids do código não são migradas (a telemetria é local e descartável), e o leitor de
análise mapeia `id_antigo → id` pela tabela da story-015. O `schema` continua 3 (só
mudam valores). Pilar(es): Qualidade técnica — Evidência de conclusão: AC-TL-41 a 44
verdes com os slugs; nenhum `reino_N` nem id antigo em sessão nova.
- **AC-TL-45 [I] F3-A — run completa.** Uma run vencedora na fixture "todas as portas
  dão bênção, sem altar" grava o número de linhas da F3-A, na ordem, abaixo de 45 KB.

## Open Questions

| # | Pergunta | Dono | Resolver até |
|---|---|---|---|
| 1 | Envio do arquivo pelo playtester (manual hoje); painel e envio automático | analytics-engineer / usuário | fatia vertical |
| 2 | Eventos por golpe e esquiva, com amostragem | analytics-engineer | só se o balance-check pedir |
| 3 | Medir o custo real de gravação de linha na plataforma (F4) e confirmar `flush` e anexar | ADR de implementação / lead-programmer | implementação |
| 4 | Ferramenta de análise em `tools/` (resumo de runs, dano por câmara, escolhas) | tools-programmer | primeiro playtest |
| 5 | Menu de opções (ligar, abrir pasta, apagar), aviso único da 1ª execução e base legal (LGPD/GDPR) para o envio manual do arquivo | UX / localização / usuário | GDD de Acessibilidade e opções |
| 6 | Conteúdo: `TelemetriaTuning` (5 campos) e avisos `TL1`–`TL3` como códigos V* | Conteúdo | próxima edição |
| 8 | **(emenda Pactos)** Portas: a porta depois do índice 5 para o chefe existe? Fixa `n_portas` da F3-P (5 ou 6) | Portas e recompensas | próxima edição de Portas |
| 9 | **(emenda Pactos)** Vínculo: nomes dos sinais que alimentam `encontro_pacto`, `pacto` e `vinculo_fim_run` (a V45 dá os nomes das linhas e os campos); quando o `encontro_pacto` sai numa morte com o encontro em aberto | Vínculo e pactos | antes das epics de Pactos |
| 10 | **(emenda Alpha)** A ferramenta de `tools/` (OQ 4) precisa ler `schema` 3: taxa de escolha por ramo, renda por run contra 22–30, duração por tipo de sala | tools-programmer | primeiro playtest do A1 |
| 7 | **Edições pendentes:** Combate (`atacante_tipo` e `ataque_id` no `jogador_atingido` e a causa no `jogador_morreu`), Portas (evento de porta escolhida com `tipo` e `opcoes`), Run (sinais "câmara entrou" e passo vivo; `run_iniciada`/`run_encerrada` com resumo e caminho; Run OQ 7 resolvida), Bênçãos (eventos), Câmaras (OQ 10), IA (OQ 10), RNG (Interactions) | donos de cada GDD | `/review-all-gdds` |
