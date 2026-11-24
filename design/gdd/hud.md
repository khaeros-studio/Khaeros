# HUD

> **Status**: Approved (emenda Alpha aprovada pelo usuário em 2026-11-22; Laço dos Pactos aprovado em 2026-11-23)
> **Author**: usuário + Claude (design-system, modo Lean; emenda Pactos aprovada pelo usuário em 2026-11-16)
> **Last Updated**: 2026-11-24 (emenda Alpha: Laço dos Pactos no lugar da Besta — R19b, carta e ícones, `chamado_indisponivel` como aviso "Sem Maldição", `pacto_aviso_s`, AC-HD-58 a 60; nomes "Adagas do Véu" e "Escudo-Bastião"); 2026-11-22 (emenda Alpha: Carga do Selo e rótulo do `selo_supremo` (R6b, F9); minimapa sai da lista de excluídos (R11b, F10, escala própria); barra de chefe com nome e Fase 2 (R11 ativada); indicador de região (R11c); HU18–HU21; AC-HD-48 a AC-HD-57); 2026-11-18 (consolidação de decisões aprovadas em 2026-11-16); 2026-11-15 (emenda Pactos: Bloco do Pacto); 2026-11-11
> **Last Verified**: 2026-11-11
> **Implements Pillar**: P3 *Reflexo que se lê*; P4

## Summary

O **HUD** é a camada de interface que mostra ao jogador, durante a câmara, só o que
ele precisa decidir: **Vida, Fluxo, cargas de Esquiva e Fragmentos**, mais o prompt de
interação e o fio de Vida do inimigo. É mínimo de propósito (Art Bible §7.8). Só **lê**
dados e eventos dos outros sistemas; nunca decide nada.

> **Quick reference** — Layer: `Presentation` · Priority: `MVP` · Key deps: `Combate núcleo, Selo e Fluxo, Movimento e esquiva, Economia de Fragmentos, Chefes (reservado)`

> **Atualização (2026-11-12):** `preco_revelado` e `tela_fechada` viraram regra (R3, R12, AC-HD-35 e 36); ancoragem, camada da vinheta, `limiar_vida` e `rotulo_acao` registrados (R2, R3, R4, R10).

> **Nota (2026-11-11, Feedback de combate):** OQ 6 encerrada: o fio de Vida do inimigo e o prompt de interação ficam no HUD; números de dano e "Quebrou!" são do Feedback.

## Overview

> `ux-designer` não consultado nesta seção: modo Lean.

O **HUD** responde a três perguntas sem tirar o olho da arena: *quanto aguento*, *o
que posso fazer agora* (Fluxo, esquiva) e *o que ganhei*. Ele **não** mostra números
de dano nem o "Quebrou!" (Feedback de combate), telégrafos (Telégrafos), bênçãos
(pausa, Art Bible §7.8) nem o progresso da run (decisão do usuário).

- **Grupo do jogador (inferior esquerdo):** Vida (barra de osso segmentada, 25% = Vida
  baixa), Fluxo (gota magenta com entalhe do custo do Selo), Esquiva (chevrons abaixo
  da Vida), numa placa própria de tinta.
- **Fragmentos (superior direito):** ícone e número, escurece em repouso.
- **No mundo:** fio de Vida do inimigo comum (aparece após o primeiro golpe, some em 2
  s) e prompt de interação acima do objeto.
- **Reservado:** barra de chefe (topo, centro) só especificada, para a fatia vertical.
- **Estados:** vinheta e moldura partida de **Vida baixa**; opções de acessibilidade
  (escala de UI, número de Vida, Vida colorida, alto contraste, vinheta).

A **fantasia** é a de olhar a Beira, não o painel: o HUD é pequeno, fica nas bordas,
nunca entra (os elementos de tela, a 100%) no retângulo central de 60% × 70% e cada elemento lê só pela forma e pelo
valor, não pela cor.

As regras seguem a Art Bible §7.8–7.9 e os "UI Requirements" de Combate, Movimento,
Selo e Economia, com as decisões do usuário de 2026-11-11: escopo de §7.8 com chefe
reservado, sem progresso de run, Vida baixa em 25%.

> **→ vira ADR:** não. O HUD é uma cena que só escuta eventos e lê consultas; sem
> estado de jogo próprio.

## Detailed Design

### Core Rules

**R1. Só lê.** O HUD consulta e escuta; não chama nenhuma regra de jogo, não guarda
estado de jogo e não escreve em sistema algum. Cada elemento tem uma **fonte** (tabela
R2) e atualiza no mesmo passo em que o dado muda (≤ 1 passo).

**R2. Elementos e fontes** (posições da Art Bible §7.8, 1920 × 1080, margem segura de
48 px). **Ancoragem (regra provisória, 2026-11-12):** os elementos de tela ancoram nas
**bordas do viewport** (margem de 48 px), e o retângulo central de 60% × 70% refere-se ao
**quadro de 1920 × 1080 centralizado** (Cena R1; ultrawide até 2580 de largura); ver AC-HD-34.
A regra "nada no retângulo central de 60% × 70%" vale **só para os elementos de tela a 100% de escala** (Vida, Fluxo, Esquiva, Fragmentos, chefe); o prompt e o fio de Vida, que ficam **no mundo**, são isentos; a 125% e 150% o grupo inferior pode invadir o retângulo (exceção aceita, R13 e OQ 3):

| Elemento | Posição | Fonte (dono) | MVP |
|---|---|---|---|
| Vida | inferior esquerdo | Vida atual e máxima, escudo, recusas; `jogador_atingido`, `recusou_morte` (Combate) | sim |
| Fluxo | à esquerda da Vida | Fluxo 0–`fluxo_max`, custo, estados, `selo_sem_fluxo` (Selo) | sim |
| Esquiva | abaixo da Vida | cargas, máximo, fração da recarga; `esquiva`, `esquiva_sem_carga` (Movimento) | sim |
| Fragmentos | superior direito | `saldo()`, `saldo_mudou` (Economia) | sim |
| Fio de Vida do inimigo | no mundo, sob os pés | Vida atual e máxima do inimigo, primeiro golpe (Combate) | sim |
| Prompt de interação | no mundo, acima da porta | porta interagível (Câmaras R13), glifo do botão (Input) | sim |
| Barra de chefe | topo, centro, ~960 px | Vida e fases do chefe (Chefes) | ~~reservado~~ **Alpha** (emenda Alpha, 2026-11-22; R11) |
| Bloco do Pacto (emenda Pactos, 2026-11-15) | inferior esquerdo, **acima** do grupo do jogador (R15) | estado da dupla, Vida, Pronta/Exausta, recarga da Troca, `troca_indisponivel` (Maldições); rótulo `rotulo_acao("troca", dispositivo)` (Input) | sim, só com Pactos |
| Carga do Selo (emenda Alpha, 2026-11-22) | no grupo inferior, logo abaixo da gota de Fluxo (R6b) | `carga`, `carga_max`, `carga_por_selo`, estado da Ultimate, restante do Domínio, `carga_cheia` (Selo); rótulo `rotulo_acao("selo_supremo", dispositivo)` (Input) | Alpha |
| Minimapa (emenda Alpha) | superior direito, abaixo de Fragmentos (R11b) | grafo da região atual: salas, conexões, estado de revelação, sala atual, tipo da sala (Portas e recompensas / Run) | Alpha |
| Indicador de região (emenda Alpha) | superior direito, acima do minimapa (R11c) | nome da região atual (chave de tradução) e posição na árvore (Run) | Alpha |

O grupo inferior esquerdo (~420 × 110 px) tem **placa de tinta ≥ 92%** própria. Não há
lista de bênçãos, progresso de câmara, ~~minimapa~~ nem telégrafos no HUD. **(emenda
Alpha, 2026-11-22)** O minimapa sai desta lista: ele entra com regra própria (R11b).
Minimapa e indicador de região entram na regra do retângulo central como elementos de
tela (F10 garante que ficam fora dele).

**R3. Vida.** Barra de osso segmentada: cada segmento vale `vida_por_segmento` (10);
18 px de altura, 3 px de intervalo; segmento parcial = preenchimento parcial. A barra
cresce em comprimento com a `vida_max` até 25% da largura da tela; dali, os segmentos
estreitam. Número "34/80" ao lado (padrão ligado, opção 8). Com a bênção **O Fundo do Poço**, uma marca na posição do `limiar_vida` lido do **dado da bênção** (não 50% fixo; sem dado, 50%). Perdeu Vida: **todo segmento que perde preenchimento** racha (Vida perdida 25 a partir de 34/80: a Vida fica 9; racham o 4º (parcial), o 3º e o 2º inteiros e parte do 1º) e cai
em 0,25 s; **escudo absorveu tudo: não racha** (Combate V10). Cura: preenche da
esquerda para a direita em 0,25 s. **Vida perdida por bênção (preço):** o número e o
preenchimento mudam no quadro de `escolher`; a animação de rachar espera o `preco_revelado`
da Tela de bênção (R9 da Tela); o traço dourado da confirmação voa para o grupo inferior (Vida).

**R4. Vida baixa.** `vida_atual ≤ vida_baixa_pct × vida_max` (25%, arredondando o
limiar para cima em inteiro) liga: moldura **partida** com borda mais grossa e manchas
de tinta nos segmentos; **vinheta** nas bordas (≤ 8% de cada borda, opacidade ≤ 40%,
nunca avança para o centro, ciclo ≥ 2 s) e a deixa sonora (Áudio). Histerese: desliga
só ao passar de `vida_baixa_pct + 5` pontos (30%), para a vinheta não piscar. A opção
6 (0–100%) escala a vinheta; "redução de movimento" (opção 5) a deixa estática.
**Camada:** a vinheta fica na **camada de pós da Cena** (z 50), acima do mundo e abaixo da UI,
sem criar uma 12ª camada. O plano de contingência dos Visual/Audio Requirements ("abaixo de
telégrafos e personagens") exige confirmar com a Cena que essa posição existe (OQ 9).
**Nota:** "Vida baixa" (HUD, `vida_baixa_pct`) é distinta de `limiar_vida` (Modificadores,
lido pela marca de O Fundo do Poço, R3): os dois não compartilham valor nem regra.

**R5. Escudo e recusas.** *Provisório (art-director, OQ 2):* o escudo aparece como uma
**faixa fina de tinta clara** sobre a barra, de largura proporcional (valor ÷ `vida_max`, limitada ao resto da barra), 
que some ao zerar; as **recusas de morte restantes** (Combate) aparecem como pontos de
osso (máx. 3) junto ao número de Vida, só quando ≥ 1. No MVP a base é 0, então nada
aparece sem bênção ou melhoria.

**R6. Fluxo.** Gota magenta de 48 px que enche de baixo para cima conforme
Fluxo ÷ `fluxo_max`; **entalhe** na altura do custo (40 de 100). Estados: **Pronto**
(Fluxo ≥ custo: gota cheia até o entalhe com brilho leve), **Sem Fluxo** (< custo:
sem brilho), **Em recarga** (`recarga_s` do Selo: ícone escurecido; tem precedência sobre os outros dois). `selo_sem_fluxo`: pisca o
entalhe **uma vez** por toque novo (Selo). Ícone do Selo ao lado com o glifo do botão
(`selo`, remapeável, Input). Sem número de Fluxo (a Art Bible §7.9 não tem essa opção; o "número de Fluxo" do Selo vira pedido de adição, OQ 8).

**R6b. Carga do Selo e rótulo da Ultimate (emenda Alpha, 2026-11-22).** Logo abaixo
da gota de Fluxo, dentro da placa do grupo: **ícone da Ultimate** (32 px) com o glifo
de `selo_supremo` (`rotulo_acao("selo_supremo", dispositivo)`: "F" / LB por padrão) e
uma **barra segmentada** de `carga_largura_px` (96) × 8 px com n segmentos, um por Selo
plantado (F9; 8 de fábrica). Estados, cada um por **forma**:

- **Carregando:** segmentos cheios = preenchidos; vazios = só contorno; ícone em
  contorno.
- **Pronta** (carga = `carga_max`): todos cheios, ícone preenchido e um pulso lento da
  moldura (ciclo ≥ 2 s, sem piscar).
- **Domínio:** a barra esvazia de forma contínua pela fração restante do Domínio (F9);
  o ícone fica com moldura dupla.
- **Bloqueado** (esquiva ou investida com a carga cheia): ícone escurecido, como o
  Em recarga do Selo.

`carga_cheia`: a barra acende **uma vez** (1 flash, dentro do limitador de 3/s). Sem
número de carga. A cor segue o grupo (osso e tinta); nada de dourado, que é do acerto
marcado (Feedback R5). A posição exata entra na spec de UX (OQ 13).

Pilar(es): Sensação de jogo, Profundidade — Evidência de conclusão: AC-HD-48 a
AC-HD-50 passando e screenshot do grupo nos estados Carregando, Pronta e Domínio em
`production/qa/evidence/`.

**R7. Esquiva.** Um chevron de 32 px por carga máxima: **cheio** = preenchido, **vazio**
= só contorno; o chevron em recarga preenche pela fração 0–1 do Movimento.
`esquiva_sem_carga`: o conjunto estremece 80 ms (provisório, Movimento V5). A
invulnerabilidade **não** aparece no HUD (Movimento).

**R8. Fragmentos.** Ícone de 32 px e número de 24 px, **escurecidos em repouso**;
`saldo_mudou` com delta > 0 acende o conjunto por 1,5 s e mostra "+N" ao lado (ganhos
dentro de 1,5 s somam num só "+N"). Delta < 0 (Oficina, fatia vertical): "−N" no
mesmo lugar. Número com separador de milhar a partir de 1 000.

**R9. Fio de Vida do inimigo comum.** Fio de osso sob os pés: aparece **após o primeiro
dano** (qualquer origem: lê-se a queda da Vida do inimigo, não o `acerto`, porque o Selo e os status não emitem `acerto`), mostra Vida atual ÷ máxima, some **2 s** depois do último
dano (reinicia a cada dano). Elites: o mesmo fio, 1,5× mais largo. Morreu: some
no mesmo passo. Não aparece em inimigo sem dano. Limite de fios visíveis: 9 (o teto
de inimigos).

**R10. Prompt de interação.** Aparece acima da **porta** quando ela está interagível: o
alcance é o de Câmaras R13 (`interagir_folga_px`; o HUD não tem raio próprio, e duas
portas ao alcance são impossíveis com o espaçamento de 450 px). Glifo de 32 px do botão
de `interagir` (o HUD consulta `rotulo_acao(acao, dispositivo)` do Input, conforme o dispositivo ativo; mesma consulta para o glifo do Selo) e verbo de 20 px ("Interagir", o
aviso de Câmaras R13), moldura chanfrada de tinta. Se um segundo objeto interagível
passar a existir (fatia vertical), o desempate é de Câmaras. A pedra do santuário **não**
é interagível (cura automática, Câmaras R12). Some ao sair do alcance, ao abrir a Bênção
(`oferta_aberta`) ou na Transição.

**R11. Barra de chefe ~~(reservada)~~.** Topo, centro, ~960 px × 14 px, nome em H2, osso
segmentado em fases; moldura cristalina (Anomalia Maior) ou simétrica (Guardião). ~~Só
especificada: entra com o GDD de Chefes.~~

**(emenda Alpha, 2026-11-22)** A barra entra no Alpha, para todos os chefes:

- **Nome:** o nome canônico do chefe, lido da **chave de tradução** do dado do chefe
  (Chefes / Conteúdo). O HUD não guarda nomes. Sem chave: o id cru e um aviso no log.
- **Aparece** quando o chefe fica atingível pela primeira vez (fim da intro, Chefes);
  some no passo da morte do chefe.
- **Fase 2:** uma **marca de limiar** na posição `fase2_pct` lida do dado de cada
  chefe (Chefes R7; nada fixo aqui). Ao receber o evento de troca de fase do Chefes, a
  marca **se parte**, a moldura passa de traço simples a **traço duplo** e o rótulo
  "Fase 2" (chave de tradução) aparece sob o nome. Enquanto o chefe está invulnerável
  na troca, a barra fica com contorno tracejado.
- **Postura e janela de exposição:** fora deste GDD (Chefes / Feedback).
- A barra fica **fora** do retângulo central (topo, y ≤ 162 px a 100%).

Pilar(es): Identidade, Sensação de jogo — Evidência de conclusão: AC-HD-55 e AC-HD-56
passando e screenshot da barra nas duas fases.

**R11b. Minimapa (emenda Alpha, 2026-11-22).** Superior direito, abaixo de Fragmentos.
Regra genérica para **qualquer região com N salas**; não depende de quantas regiões a
run tem nem de seus nomes.

- **Fonte:** uma interface de leitura do **grafo da região atual** (Portas e
  recompensas, regra de revelação; Run, região atual): para cada sala, posição na
  grade (coluna, linha inteiras), tipo, estado de revelação (desconhecida, revelada,
  visitada) e conexões; mais a sala atual. O HUD não decide o que é revelado.
- **Desenho:** salas desconhecidas não aparecem. Revelada = quadrado só com contorno;
  visitada = preenchida; atual = preenchida, contorno grosso e marca do jogador. Tipo da
  sala por **ícone de forma** (chefe, santuário, altar, elite, portal), nunca só por
  cor. Conexões entre salas reveladas = traço de 2 px; para sala desconhecida, só um
  toco de 1/3 do traço.
- **Tamanho e escala:** lado e célula pela F10. Se a grade não cabe com a célula mínima,
  o minimapa vira **janela** centrada na sala atual (as salas fora ficam cortadas na
  borda).
- **Acessibilidade:** opção própria **escala do minimapa** (75 / 100 / 125 / 150%), que
  multiplica a escala de UI, com teto pela F10; opção **minimapa desligado**; com alto
  contraste (opção 10), placa 100% e contornos de 3 px. Essas duas opções são pedido de
  adição à Art Bible §7.9 (OQ 14).
- **Placa** de tinta ≥ `minimapa_opacidade` (0,85). Atualiza no passo da troca de sala.
- **Visibilidade:** Jogo e Pausa (esmaecido a 60%); escondido na Bênção (como fios e
  prompt) e na luta de chefe (a barra de chefe tem a leitura do topo); fade na Transição.

Pilar(es): Rejogabilidade, Profundidade (ler o grafo para escolher o ramo) — Evidência
de conclusão: AC-HD-51 a AC-HD-53 passando e screenshot a 100% e a 150% + escala do
minimapa 150%.

**R11c. Indicador de região (emenda Alpha, 2026-11-22).** Acima do minimapa, alinhado à
direita: o **nome da região atual** (H3, 20 px, chave de tradução lida do dado da
região) e, embaixo, a **posição na árvore** como "camada i de L" (14 px; i e L lidos da
Run). O HUD não conhece os nomes nem a quantidade de regiões. Atualiza ao entrar em
região nova; escondido junto com o minimapa (opção minimapa desligado não o esconde: ele
continua, sem o mapa). Sem chave: o id cru e aviso no log.

Pilar(es): Identidade — Evidência de conclusão: AC-HD-54 passando.

**R12. Visibilidade por estado de jogo** (o conjunto Jogo, Pausa, Bênção, Menu, Morte e Transição é o do **orquestrador** do Combate R1, e a Run acrescenta Escolha de arma e Encerrada; a Bênção entra por `oferta_aberta` e **termina em `tela_fechada`** (da Tela de bênção): esse sinal é o gatilho que **reexibe fios e prompt**). Jogo: tudo visível. Pausa: tudo visível,
esmaecido a 60% sob a pausa. Bênção: grupo inferior e Fragmentos visíveis, fios e
prompt escondidos. Transição: HUD some em 0,25 s e volta em 0,25 s (fade; com redução
de movimento, ≤ 300 ms). Tela de início e tela final: sem HUD de combate; a tela final
usa o resumo da Run (R7 da Run) e o saldo, **no GDD da própria tela**.

**R13. Escala e acessibilidade.** Todas as medidas valem em 1920 × 1080 a 100%; a
**escala de UI** (85/100/125/150%) multiplica os tamanhos, mantendo a margem de 48 px;
a 150% o grupo inferior cabe em 1280 × 720. Opções do HUD (Art Bible §7.9): 1, 5, 6, 8,
9 (Vida colorida: o osso vira vermelho-tinta), 10 (alto contraste: placas 100%,
molduras de 3 px, texto osso puro), 12 (fonte). Cada elemento lê por **forma e valor**,
nunca só por cor (Vida: segmentos; Fluxo: nível e entalhe; Esquiva: preenchido ou
contorno).
**(emenda Alpha, 2026-11-22)** Carga do Selo: segmentos e forma do ícone; minimapa:
contorno × preenchido e ícone de forma; barra de chefe: marca partida e traço duplo na
Fase 2. O minimapa tem escala própria além da escala de UI (R11b, F10).

**R14. Injeção e dados.** Ao ser criado (inclusive recriado na Transição) o HUD lê o estado atual por consultas (`saldo()`, Vida, Fluxo, cargas, `tomadas()` da Bênçãos para a marca do Fundo do Poço; **emenda Alpha, 2026-11-22:** Carga do Selo e estado da Ultimate, grafo revelado da região, região atual), nunca só por eventos. O HUD recebe as **fontes por interface de leitura** (R2) e o
`HudTuning` (Tuning Knobs); os testes montam fontes falsas e verificam a cena sem jogo.

#### Bloco do Pacto (emenda Pactos, 2026-11-15)

Pedido por Maldições (UI Requirements, R9, R10, R11). Mostra a dupla de Maldições:
*quem está lutando comigo, quanto ela aguenta e se posso trocar agora*. Segue R1
(só lê), R13 (escala, forma e valor) e R14 (estado inicial por consulta).

**R15. Visibilidade e posição.**

- **Só aparece com Pactos:** a run com a Doutrina de Pactos e ≥ 1 Maldição na
  dupla (Maldições R2). Sem Pactos, ou Pactos sem Maldição, o bloco **não existe
  na cena** (como a barra de chefe, R11) e nenhuma fonte é exigida.
- **Posição a 1920 × 1080 / 100%:** placa própria de tinta ≥ 92%, **332 × 88
  px**, ancorada na borda esquerda (x = 48, a margem segura) e **12 px acima do
  topo da placa do grupo do jogador**. Com o grupo padrão (~420 × 110, de y 922
  a 1032), o bloco vai de **x 48 a 380** e de **y 822 a 910**.
- **Por que acima e não ao lado (decisão própria):** o retângulo central de
  60% × 70% vai de x 384 a 1536 e de y 162 a 918. A faixa de baixo (y > 918) é
  do grupo, cuja barra de Vida cresce para a direita até 480 px com Vigor (F2).
  A faixa da esquerda (x < 384) tem 336 px livres acima do grupo: o bloco cabe
  nela com 4 px de folga e nunca disputa espaço com a barra que cresce. Fica
  também junto do ícone do Selo e da gota de Fluxo, na mesma coluna de leitura
  (Maldições UI Requirements: "junto à arma e ao Selo").
- **Ancoragem dinâmica:** o bloco segue o **topo da placa do grupo**, não um y
  fixo. Se o grupo crescer para cima (barra em duas linhas a 150%, OQ 3), o
  bloco sobe junto e mantém os 12 px (× escala).
- **Escala:** a R13 multiplica medidas e intervalo. A 125% e 150% o bloco pode
  passar de x 384 (exceção já aceita na R2 para o grupo inferior). A 150% em
  1280 × 720: grupo ~165 px + 18 + bloco 132 px = 315 px de altura a partir da
  margem, cabe.

**R16. Layout interno** (medidas a 100%, origem no canto superior esquerdo da
placa, preenchimento de 8 px):

| Peça | Posição (x, y) | Tamanho | O que mostra |
|---|---|---|---|
| Slot de Campo | (8, 8) | 72 × 72, moldura chanfrada | silhueta da espécie em campo, em osso |
| Vida de Campo | (88, 12) | barra 132 × 12 | Vida inteira da Maldição em campo (F8), segmentos de `vida_por_segmento` |
| Número de Vida de Campo | (88, 30) | texto 20 px | "88/110"; segue a opção 8 (número de Vida), como a R3 |
| Marca de Saltando | (88, 56) | ícone 20 × 20 | arco em osso; aceso só no estado Saltando |
| Slot de Reserva | (236, 12) | 56 × 56, moldura chanfrada | silhueta da 2ª espécie; anel de recuperação por fora (4 px) |
| Vida de Reserva | (236, 72) | barra 56 × 6 | Vida inteira da reserva, subindo na regeneração |
| Selo da Troca | (296, 44) | 28 × 28, encostado ao canto inferior direito do Slot de Reserva | glifo de `rotulo_acao("troca", dispositivo)` e o setor da recarga |

O Slot de Reserva é menor que o de Campo (56 contra 72): o tamanho diz quem
luta agora. As duas silhuetas seguem a Art Bible §3.3 (Tinta e Osso, sem
Magenta, ML-V1).

**R17. Estados das peças** (cada um por **forma**, nunca só por cor, R13):

- **Campo, Ativa:** silhueta cheia. **Saltando:** silhueta cheia e a Marca de
  Saltando acesa.
- **Campo, vazio** (as duas Exaustas, Maldições R9): o Slot de Campo mostra a
  Maldição que volta primeiro (menor `restante_exausta`; empate: a que ficou
  Exausta primeiro, Maldições Edge Cases) só em **contorno**, com o anel de
  recuperação por fora, e a barra de Vida de Campo vazia. A outra fica no Slot
  de Reserva, também em contorno com anel.
- **Reserva, Pronta:** silhueta cheia; a barra de Vida sobe com a regeneração
  (Maldições R10, F2).
- **Reserva, Exausta:** silhueta só em **contorno** (dissolvida), e o **anel de
  recuperação** por fora do slot enche no sentido horário pela fração da F8.
  Ao ficar Pronta: o anel some e a silhueta volta cheia num preenchimento de
  0,25 s (com redução de movimento: troca direta).
- **Recarga da Troca:** um **setor escuro** cobre o Selo da Troca e recua no
  sentido horário até sumir (F8), como o "Em recarga" do Selo (R6). O glifo fica
  legível por cima do setor.
- **Troca disponível** (reserva Pronta, recarga 0, Maldição em campo e fora do
  salto: as condições da Maldições R11): o Selo da Troca fica **cheio** (glifo
  sobre fundo osso). Em qualquer outro caso, só **contorno**. O HUD não decide
  as condições: lê o booleano `troca_disponivel` da fonte.
- **Sem reserva** (dupla de 1): Slot de Reserva, Vida de Reserva e Selo da
  Troca **não aparecem**; a placa encolhe para 228 × 88.

**R18. Eventos.**

- **`troca_indisponivel`** (Maldições R11): o Slot de Reserva e o Selo da Troca
  **sacodem** `pacto_tremor_px` (4 px, horizontal) por `pacto_tremor_s` (0,15
  s), **uma vez por evento** (o evento já sai uma vez por toque novo, como
  `esquiva_sem_carga` e `selo_sem_fluxo`). Um evento novo durante a sacudida a
  reinicia, sem somar amplitude. Com **redução de movimento** (opção 5), a
  sacudida vira um **pulso do contorno** do Selo da Troca (borda de 2 para 3 px
  por 0,15 s), sem deslocamento. O som (~~`maldicao_recusa`~~ `sfx_maldicao_recusa`, emenda Pactos, 2026-11-15) é do Feedback.
- **Troca feita** (manual ou automática): os dois slots trocam de conteúdo no
  passo do evento (≤ 1 passo). Sem animação de cruzar no MVP:
  a resposta de peso é do Feedback (técnica combinada), não do HUD.
- **Dano na Maldição em campo:** a barra de Vida de Campo cai no passo (≤ 1
  passo), sem rachar segmento (o racho é da Vida do jogador, R3, para não
  competir com ela). Sem número flutuante (Feedback R6).

**R19. Fonte e injeção.** O bloco recebe uma **interface de leitura** do GDD de
Maldições (contrato pedido a Maldições): `estado_pacto()` devolve
`{campo, reserva, recarga_troca_passos, recarga_troca_total, troca_disponivel}`,
em que `campo` e `reserva` são vazios ou
`{especie_id, vida, vida_max, estado, restante_exausta, total_exausta}` e
`estado` ∈ {Ativa, Saltando, Pronta, Exausta}; e os eventos `troca_indisponivel`
e `troca_feita(manual|automatica)`. Ao ser criado ou recriado (Transição), o
bloco lê `estado_pacto()` (R14), nunca só eventos. O rótulo vem de
`rotulo_acao("troca", dispositivo)` do Input e troca no passo seguinte à troca
de dispositivo, como o glifo do Selo (R10).

**R19b. Laço dos Pactos no HUD (emenda Alpha, 2026-11-24).** A arma da Pactos
passa a ser o **Laço dos Pactos** (chicote do cânone; Armas R2c, decisão do
usuário de 2026-11-23). ~~Besta do Vínculo~~, ~~Virote~~ e ~~ponto mirado~~ saem
de toda leitura do HUD.

Pilar(es): identidade, sensação de jogo — Evidência de conclusão: AC-HD-58 a
AC-HD-60 passam e a AC-AR-12 mostra a carta do Laço.

1. **Carta da Escolha de arma** (estado Escolha de arma, R12; a tela é do UX
   `design/ux/tela-escolha-de-arma-e-pacto.md`, o HUD só cede a vez): carta da
   Pactos = **"Laço dos Pactos"**, Vida 95, alcance "média" (AC-AR-12), ícone do
   chicote em arco (fio visível, "par ligado por fio", Art Bible §3.3). Ataque
   **Chicote do Vínculo**, Especial **Círculo de Pacto** ("chama a Maldição para o
   seu lado"). As outras cartas usam os nomes do cânone: **"Adagas do Véu"** e
   **"Escudo-Bastião"** (fatia vertical; não entram na carta do MVP).
2. **Ícones do Laço no jogo:** o HUD de combate não mostra ícone de arma nem
   recarga do Especial (R2), então não havia ícone da Besta em campo. O ícone do
   Laço vale onde a arma aparece (carta, resumo da Run): **chicote em arco**; o
   do Círculo de Pacto, se um dia entrar no HUD, é um **anel em osso em volta de
   um ponto**, nunca a seta do virote. Silhuetas finais: art-director (Armas
   Open Questions 15).
3. **`chamado_indisponivel` vira aviso de "sem Maldição"** (Maldições R13 item 4):
   o Círculo **saiu e acertou**, então não é recusa: **sem tremor** e sem o som de
   recusa. O HUD mostra um aviso curto, uma vez por evento (o Combate já emite um
   por toque novo):
   - **Maldição `Saltando`:** a Marca de Saltando (R16) pisca uma vez
     (`pacto_aviso_s`).
   - **Campo vazio** (as duas Exaustas, R17): o contorno do Slot de Campo pisca
     uma vez (borda 2 → 3 px por `pacto_aviso_s`).
   - **Dupla vazia** (Pactos sem Maldição; o bloco não existe, R15): rótulo de
     texto **"Sem Maldição"** (20 px, osso sobre placa de tinta ≥ 92%) 12 px acima
     da placa do grupo, no lugar do bloco, por `pacto_aviso_s`, e some em 0,15 s.
     Não cria o bloco nem exige fonte de Maldições.
   - Evento novo durante o aviso o reinicia. Com redução de movimento: o piscar
     vira contorno aceso fixo pelo mesmo tempo.
4. **Bloco do Pacto conferido:** R15–R19 não mudam. A Troca, a técnica e o
   `estado_pacto()` são os mesmos; o Laço não acrescenta campo à fonte (Armas
   R1). A Pactos sem Maldição continua sem bloco (R15).

### States and Transitions

Sem máquina de estados própria. Cada elemento tem estados locais que seguem a fonte:
Vida **normal ↔ baixa** (R4, com histerese); Fluxo **pronto / sem Fluxo / em recarga**
(R6); fio do inimigo **oculto → visível → oculto** (R9); prompt **oculto ↔ visível**
(R10). O HUD inteiro **segue o estado de jogo** (R12).
**(emenda Alpha, 2026-11-22)** Carga do Selo **carregando → pronta → domínio →
carregando**, com bloqueado sobreposto (R6b); barra de chefe **oculta → fase 1 → troca
(tracejada) → fase 2 → oculta** (R11); minimapa **visível ↔ oculto** (Bênção, chefe,
opção desligado; R11b).

### Interactions with Other Systems

| Sistema | Fornece ao HUD | Recebe do HUD | Dono da interface |
|---|---|---|---|
| Combate núcleo | Vida, escudo, recusas, `jogador_atingido`, `recusou_morte`, Vida do inimigo | — | Combate |
| Selo e Fluxo | Fluxo, custo, estados, `selo_sem_fluxo` | — | Selo |
| Movimento e esquiva | cargas, máximo, fração, `esquiva`, `esquiva_sem_carga` | — | Movimento |
| Economia de Fragmentos | `saldo()`, `saldo_mudou` | — | Economia |
| Câmaras e ondas / Portas | porta interagível e alcance (Câmaras R13) | — | Câmaras |
| Input e controle | glifo do botão por dispositivo via `rotulo_acao(acao, dispositivo)`, contexto de menu | — | Input |
| Run e regiões | estado de jogo (Jogo, Pausa, Transição, Encerrada) | — | Run |
| Bênçãos | `oferta_aberta` (esconde fios e prompt); `limiar_vida` do dado de O Fundo do Poço | — | Bênçãos |
| Tela de bênção e carta | `preco_revelado`, `tela_fechada`; o HUD recebe | — | Tela de bênção |
| Cena 3/4 e câmera | camada de pós (z 50) da vinheta; quadro de 1920 × 1080 e viewport (R2) | — | Cena |
| Pipeline visual | camada de UI, fonte, orçamento de draw calls | — | Pipeline |
| Feedback de combate (VFX) | — | divisão de elementos (R2) | Feedback |
| Chefes (reservado) | Vida e fases do chefe | — | Chefes |
| Maldições (emenda Pactos, 2026-11-15) | `estado_pacto()`, `troca_indisponivel`, `troca_feita` | — | Maldições |
| Selo e Fluxo (emenda Alpha, 2026-11-22) | `carga`, `carga_max`, `carga_por_selo`, estado da Ultimate, restante e total do Domínio, `carga_cheia`, `dominio_fim` | — | Selo |
| Input e controle (emenda Alpha) | `rotulo_acao("selo_supremo", dispositivo)` | — | Input |
| Chefes (emenda Alpha; deixa de ser reservado) | chave do nome, Vida, `fase2_pct`, troca de fase, invulnerável, atingível pela primeira vez | — | Chefes |
| Portas e recompensas / Run e regiões (emenda Alpha) | grafo da região atual (salas, grade, tipo, revelação, conexões), sala atual, chave do nome da região, camada i de L | — | Portas (revelação), Run (região) |

## Formulas

**F1. Segmentos da Vida.** `n_seg = ceil(vida_max / vida_por_segmento)`; a capacidade do
segmento `i` (0 = esquerda) = `min(vida_por_segmento, vida_max − vida_por_segmento × i)`
(o **último** pode ter capacidade menor, e então sua **largura** é proporcional à
capacidade); preenchimento = `clamp((vida − vida_por_segmento × i) / capacidade, 0, 1)`.
Assim, Vida cheia = todos os segmentos cheios. Ex.: Vida 34/80: 8 segmentos, 3 cheios, o
4º em 0,4. `vida_max` 85, Vida 85: 9 segmentos, o 9º com capacidade 5 (metade da
largura) e cheio. `vida_max` 100: 10 segmentos; o piso 20: 2.

**F2. Largura da barra de Vida.** `largura = min(n_seg × segmento_px + 3 × (n_seg − 1), teto)`
com `teto = barra_max_frac × 1920`; o teto vale **antes** da escala: 480 px a
100%, e a escala multiplica o resultado final (a 150%, até 720 px, o que invade o
retângulo central: exceção da R2). Acima do teto, `segmento_px' = (teto − 3 × (n_seg − 1)) / n_seg`.
Ex. (`segmento_px` 32): Vida 100 → 10 × 32 + 27 = **347 px**; Vida 150 (Vigor máximo) →
15 × 32 + 42 = 522 > 480 → `segmento_px'` = (480 − 42) / 15 = 29,2 px. A placa do
grupo (~420 × 110 px, Art Bible §7.8) **cresce** com a barra no caso de Vigor alto.

**F3. Vida baixa com histerese** (em inteiros, `pct_i` = pct × 100 como inteiro: 25 e 30; evita o ponto flutuante de 0,25 + 0,05). Liga se `vida × 100 ≤ pct_i × vida_max` arredondado para cima; desliga se `vida × 100 > (pct_i + histerese_i) × vida_max`, ambos como `ceil` no limiar de Vida. Equivale a: liga se `vida ≤ ceil(vida_baixa_pct × vida_max)`; desliga se `vida > ceil((vida_baixa_pct + vida_baixa_histerese) × vida_max)`. Ex.
`vida_max` 100: liga em ≤ 25, desliga em > 30; `vida_max` 20: liga ≤ 5, desliga > 6.
Vida 0 é morte (Combate): o HUD não calcula.

**F4. Fluxo.** `altura_gota = Fluxo / fluxo_max × 48 px`; entalhe na fração
`custo / fluxo_max` = 40/100 = 0,40 (19,2 px do fundo). Pronto ⇔ `recarga = 0` **e** `Fluxo ≥ custo_fluxo` (Selo); **Em recarga** tem precedência sobre Pronto e Sem Fluxo (ícone escurecido).

**F5. Esquiva.** Chevron `k` (0 = esquerda) cheio se `k < cargas`; o chevron `k = cargas`
(se `cargas < máximo`) preenche pela fração da recarga (0–1); os demais, contorno.

**F6. "+N" de Fragmentos.** `N = soma dos delta > 0` recebidos com menos de
`janela_ganho_s` entre um e outro; o "+N" fica visível `janela_ganho_s` depois do **último**
ganho (a janela reinicia a cada ganho); `N` mostrado limitado a 99 999. Ex.: +2 e, 1 s
depois, +3 → "+5" por mais 1,5 s.

**F7. Fio de Vida do inimigo.** `largura = largura_fio (48 px) × (fio_elite_escala se elite) × Vida / Vida_max`;
visível por `fio_visivel_s` (2 s = 120 passos) após o **último** dano. Ex.: Vida 12/40:
fio a 30%.

**F8. Bloco do Pacto (emenda Pactos, 2026-11-15).**

- **Vida da Maldição:** a barra usa a F1 com a `vida_max` da espécie (Vida
  inteira, Maldições R8) e **largura fixa** (132 px no campo, 56 na reserva):
  `segmento_px'' = (largura − 2 × (n_seg − 1)) / n_seg`, intervalo de 2 px no
  campo; na reserva, barra contínua sem segmentos (56 px não comportam 14).
  Ex.: Baluarte 135 → 14 segmentos de (132 − 26) / 14 = 7,6 px; Vida 68/135 → 6
  cheios e o 7º a 0,8.
- **Anel de recuperação:** `fracao_anel = 1 − restante_exausta / total_exausta`,
  com `total_exausta` lido da fonte (600 passos; 480 no *Soberano do Limiar*,
  Passiva 2 do catálogo de Maldições), nunca 600 fixo. Ex.: 210 restantes de
  600 → 0,65.
- **Setor da Troca:** `fracao_setor = recarga_troca_passos / recarga_troca_total`
  (240 no MVP, `recarga_troca_s` 4,0 s). Ex.: 90 de 240 → 0,375 coberto.
- Todos limitados a [0, 1]; denominador 0 (dado inválido) vale fração 0, sem
  erro, porque a validação é do Conteúdo (Maldições ML2).

**F9. Carga do Selo (emenda Alpha, 2026-11-22).**

`n = ⌈carga_max / carga_por_selo⌉` ;
`cheios = n` se `carga ≥ carga_max`, senão `floor(carga / carga_por_selo + 1e-9)` ;
no Domínio: `largura_barra = (restante_dominio / total_dominio) × carga_largura_px`

| Symbol | Type | Range | Description |
|---|---|---|---|
| carga, carga_max | float | 0–160 (100) | Carga do Selo e teto (Selo R1) |
| carga_por_selo | float | 10–20 (12,5) | ganho por círculo (Selo R2c) |
| n | int | 5–10 (8) | segmentos da barra |
| cheios | int | 0–n | segmentos preenchidos |
| restante_dominio, total_dominio | int | 0–360 passos (270) | Domínio (Selo R2b); total 0 vale fração 0 |
| carga_largura_px | float | 64–128 (96) | largura da barra a 100% |

**Output Range:** `cheios` ∈ [0, n]; fração do Domínio ∈ [0, 1] (limitada). O caso
`carga ≥ carga_max` é separado porque, com c que não divide o teto (c 15 → n 7), a carga
cortada em 100 daria `floor(100 / 15)` = 6. **Ex.:** carga 37,5 → 3 de 8; carga 100 → 8
de 8; c 15, carga 100 → 7 de 7; Domínio com 135 de 270 → barra a 48 px.

**F10. Tamanho e célula do minimapa (emenda Alpha, 2026-11-22).**

`lado_teto = 1920 − margem_segura_px − 0,8 × 1920` (= 336 px: borda esquerda encostada no
retângulo central) ;
`lado = min(minimapa_px × e_ui × e_mm, lado_teto)` ;
`cel_cabe = floor((lado − 2 × 8) / max(colunas, linhas))` ;
`cel = min(celula_max_px × e_ui × e_mm, cel_cabe)` ; se `cel < celula_min_px × e_ui`:
modo janela, `cel = celula_min_px × e_ui` e `k = floor((lado − 16) / cel)` células
visíveis por lado, centradas na sala atual

| Symbol | Type | Range | Description |
|---|---|---|---|
| minimapa_px | float | 160–240 (200) | lado do minimapa a 100% |
| e_ui | float | 0,85–1,5 | escala de UI (R13) |
| e_mm | float | 0,75–1,5 | escala do minimapa (opção, R11b) |
| colunas, linhas | int | ≥ 1 | tamanho da grade da região atual (dado da região; qualquer N) |
| celula_min_px, celula_max_px | float | 6–12 (8); 16–32 (24) | piso e teto da célula a 100% |
| lado | float | 102–336 px | lado final |
| cel | float | ≥ `celula_min_px × e_ui` | lado de uma sala |
| k | int | ≥ 1 | células por lado no modo janela |

**Output Range:** `lado` limitado a [102, 336] px em 1920 × 1080: o minimapa nunca entra
no retângulo central, em qualquer combinação de escalas. A célula nunca fica abaixo do
piso: grades grandes viram janela. `max(colunas, linhas)` ≥ 1 (grade vazia é erro do dado
da região, não do HUD; o HUD não desenha nada). **Ex.:** 100% / 100%, grade 5 × 7 →
lado 200, cel = min(24, floor(184 / 7) = 26) = **24**; grade 12 × 12 → cel 15; grade
30 × 30 → floor(184 / 30) = 6 < 8 → janela, cel 8, k 23. Escala de UI 150% e do
minimapa 150% → 450 → **336** (teto).

## Tuning Knobs

`HudTuning` (tipo no Conteúdo desde a R1 de lá, dono: HUD; edição aplicada). `margem_segura_px` (48) e `barra_max_frac` (0,25) seguem a Art Bible §7.8: mexer neles exige emenda dela. Constantes fixas (não são knobs): 0,25 s de racha e cura, 60% da pausa, 3 pontos de recusa, 99 999 do "+N".

| Knob | Padrão | Faixa | Categoria | Efeito |
|---|---|---|---|---|
| `vida_por_segmento` | 10 | 5–20 | curva | quanto vale um segmento da barra |
| `segmento_px` | 32 | 24–40 | feel | largura de um segmento a 100% de UI |
| `barra_max_frac` | 0,25 | 0,20–0,30 | gate | teto da barra (fração da largura da tela) |
| `vida_baixa_pct` | 0,25 | 0,15–0,35 | curva | limiar de Vida baixa |
| `vida_baixa_histerese` | 0,05 | 0,02–0,10 | feel | folga para desligar a Vida baixa |
| `vinheta_max_borda` | 0,08 | 0–0,08 | gate | espessura máxima da vinheta (Art Bible: ≤ 8%) |
| `vinheta_opacidade_max` | 0,40 | 0–0,40 | gate | opacidade máxima (Art Bible: ≤ 40%) |
| `janela_ganho_s` | 1,5 | 0,5–3 | feel | tempo e janela do "+N" |
| `fio_visivel_s` | 2 | 1–4 | feel | quanto o fio fica após o último dano |
| `largura_fio` | 48 px | 32–72 | feel | largura do fio do inimigo comum |
| `fio_elite_escala` | 1,5 | 1–2 | feel | largura do fio de elite |
| `esquiva_tremor_ms` | 80 | 0–200 | feel | tremor em `esquiva_sem_carga` |
| `fade_estado_s` | 0,25 | 0,1–0,3 | feel | fade do HUD em Transição |
| `margem_segura_px` | 48 | 32–64 | gate | margem segura |
| `pacto_tremor_px` (emenda Pactos, 2026-11-15) | 4 | 0–8 | feel | amplitude da sacudida em `troca_indisponivel` (Maldições UI Requirements) |
| `pacto_tremor_s` (emenda Pactos, 2026-11-15) | 0,15 | 0,05–0,30 | feel | duração da sacudida (Maldições UI Requirements) |
| `pacto_intervalo_px` (emenda Pactos, 2026-11-15) | 12 | 8–24 | gate | distância entre o topo do grupo e o Bloco do Pacto (R15) |
| `pacto_aviso_s` (emenda Alpha, 2026-11-24) | 0,6 | 0,3–1,2 | feel | duração do aviso "Sem Maldição" de `chamado_indisponivel` (R19b); mais curto some no meio da luta, mais longo cobre o próximo Círculo (2,0 s) |
| `carga_largura_px` (emenda Alpha, 2026-11-22) | 96 | 64–128 | feel | largura da barra da Carga do Selo (R6b, F9) |
| `minimapa_px` (emenda Alpha) | 200 | 160–240 | feel | lado do minimapa a 100% (F10) |
| `minimapa_opacidade` (emenda Alpha) | 0,85 | 0,60–1,00 | gate | opacidade da placa do minimapa |
| `celula_min_px` (emenda Alpha) | 8 | 6–12 | gate | piso da célula; abaixo, modo janela (F10) |
| `celula_max_px` (emenda Alpha) | 24 | 16–32 | feel | teto da célula em grade pequena (F10) |

**Emenda Alpha (2026-11-22):** o `HudTuning` passa a 22 campos; contrato pedido ao
Conteúdo para HU18 `carga_largura_px`, HU19 `minimapa_px`, HU20 `minimapa_opacidade`,
HU21 `celula_min_px` e HU22 `celula_max_px`, no mesmo texto dos demais. Erro extra HU23:
`celula_min_px` > `celula_max_px`.

**Emenda Pactos (2026-11-15):** o `HudTuning` passa a 17 campos; contrato pedido
ao Conteúdo para os códigos HU15 `pacto_tremor_px`, HU16 `pacto_tremor_s` e HU17
`pacto_intervalo_px`, no mesmo texto dos demais. Os tamanhos das peças (R16) são
constantes de layout da spec de UX, não knobs.

**Códigos de validação (decisão 2026-11-13; prefixo HU, hospedado na R9 do Conteúdo).** Um erro por campo de `HudTuning` fora da faixa da tabela acima, na ordem da tabela: HU1 `vida_por_segmento`, HU2 `segmento_px`, HU3 `barra_max_frac`, HU4 `vida_baixa_pct`, HU5 `vida_baixa_histerese`, HU6 `vinheta_max_borda`, HU7 `vinheta_opacidade_max`, HU8 `janela_ganho_s`, HU9 `fio_visivel_s`, HU10 `largura_fio`, HU11 `fio_elite_escala`, HU12 `esquiva_tremor_ms`, HU13 `fade_estado_s`, HU14 `margem_segura_px`. Texto: `HudTuning: <campo> <valor> fora da faixa <min>–<max>`.

## Edge Cases

- **Vida cheia ou 0 segmentos de diferença:** cura com Vida cheia não anima.
- **`vida_max` muda no meio da câmara (Vigor, bênção):** a barra reajusta no mesmo
  passo (F1/F2); a Vida atual segue a F4 do Modificadores; a Vida baixa é reavaliada
  com a F3.
- **Vida cruza o limiar e volta (cura e dano em seguida):** a histerese impede o
  pisca; a vinheta só desliga acima do limiar de desligar.
- **Escudo absorve tudo:** nenhum segmento racha (R3), mas a faixa do escudo diminui.
- **`recusou_morte`:** a barra salta à **Vida nova** que o evento traz (Combate) de uma vez, sem preenchimento animado; a Vida baixa (moldura e vinheta) liga se ≤ limiar.
- **Vida 1 com `vida_max` 20:** moldura partida e vinheta ligadas, sem passar de 8% e
  40%.
- **Fluxo exatamente no custo:** Pronto (≥).
- **Fluxo cheio e cortado por novo máximo:** a gota reescala (F4) no mesmo passo.
- **Esquiva com máximo 1 ou 2 cargas:** 1 ou 2 chevrons; bênção que aumenta o máximo
  adiciona chevron sem animação de recarga.
- **Dois ganhos de Fragmentos no mesmo passo (porta e vitória):** somam num "+N".
- **Saldo no teto (999 999):** o número não muda; sem "+N" (Economia: sem `saldo_mudou`).
- **Saldo ≥ 1 000 000:** impossível (teto); se importado maior, a Economia corta.
- **Dois inimigos mortos no mesmo passo com fio visível:** os fios somem no mesmo passo.
- **Mais de 9 fios:** impossível (teto de 9 inimigos); se acontecer, os 9 mais próximos
  do jogador.
- **Elite com Vida baixa:** o fio segue F7; nada de mudança de forma.
- **Prompt com a Bênção aberta ou na Transição:** escondido (R12).
- **Troca de dispositivo (teclado ↔ gamepad):** o glifo do prompt e do Selo troca no
  passo seguinte (Input).
- **Escala de UI 150% a 1280 × 720:** o grupo inferior cabe (R13); se `vida_max` alto
  estreitar demais, os segmentos têm piso de 12 px e a barra quebra em duas linhas
  (provisório, OQ 3).
- **Alto contraste e Vida colorida juntos:** valem os dois (placas 100% e osso
  vermelho-tinta).
- **Pausa no meio do "+N":** o relógio do HUD também pausa (não consome a janela).
- **Run encerrada (morte):** o HUD some na tela final; a vinheta fecha só com a morte
  (Art Bible §2.8), não antes.

**Carga, chefe, minimapa e região (emenda Alpha, 2026-11-22)**

- **`carga_cheia` e Ultimate no mesmo passo:** impossível (o Selo R2b roda antes do
  círculo); se os dois eventos chegarem, vale o estado lido (Domínio) e o flash não sai.
- **Troca de dispositivo:** o glifo do `selo_supremo` troca no passo seguinte, como o do
  Selo.
- **HUD recriado na Transição com carga 62,5:** 5 de 8 segmentos sem animação; Domínio
  nunca aparece na câmara nova (o Selo o encerra no wipe).
- **Chefe sem `fase2_pct` no dado:** sem marca de limiar e aviso no log; a troca de
  fase, se vier, ainda muda a moldura e mostra "Fase 2".
- **Dois chefes ao mesmo tempo:** fora do Alpha; se acontecer, a barra mostra o primeiro
  que ficou atingível e aviso no log.
- **Região com 1 sala:** minimapa com uma célula (cel = celula_max); grade enorme: modo
  janela (F10).
- **Sala atual desconhecida no grafo (dado incoerente):** a marca do jogador vai para a
  última sala visitada e aviso no log; o HUD não corrige o grafo.
- **Opção minimapa desligado:** o minimapa não existe na cena; o indicador de região
  continua.
- **Escala de UI 150% + minimapa 150% a 1280 × 720:** o lado fica no teto da F10
  convertido para a resolução (336 × 720 / 1080 = 224 px); fora do retângulo central.
- **Nome de região ou de chefe longo:** reduz a fonte até 14 px; se ainda não couber,
  quebra em duas linhas, sem reticências.

**Bloco do Pacto (emenda Pactos, 2026-11-15)**

- **Troca automática por Exaustão no mesmo passo de um `troca_indisponivel`:** os
  slots trocam (R18) e a sacudida corre sobre o novo conteúdo; nada se perde.
- **Toque de Troca bufferizado que sai depois da recarga:** nenhuma sacudida extra;
  só o evento da Maldições conta (um por toque novo).
- **Maldição em campo Exausta com a reserva já Exausta:** o Slot de Campo mostra a
  que volta primeiro em contorno (R17); quando ela volta, entra em campo e a silhueta
  fica cheia no mesmo passo.
- **Vida 0 no passo:** a barra de Campo vai a 0 e, no mesmo passo, a troca automática
  troca os slots; nunca aparece uma barra vazia em silhueta cheia.
- **Bênção aberta:** o bloco fica visível com o grupo (R12); Pausa: esmaecido a 60%;
  Transição: fade com o resto, e o estado é relido ao recriar (R19).
- **Troca de câmara:** Vida, estados e recargas continuam (Maldições R14); o bloco
  recriado mostra os mesmos valores, sem animação.
- **Troca de dispositivo:** o glifo do Selo da Troca troca no passo seguinte.
- **Rótulo longo (bind "Tab", glifo de LT):** o glifo cabe em 28 × 28 com fonte de
  14 px; rótulo com mais de 3 caracteres vira o glifo genérico de tecla com as 3
  primeiras letras.
- **Alto contraste (opção 10):** placa 100%, molduras dos slots de 3 px, anel e
  setor em osso puro sobre tinta.
- **Vida colorida (opção 9):** vale só para a Vida do jogador; as barras das
  Maldições continuam em osso, para nunca serem confundidas com a do jogador.
- **Espécie sem silhueta de HUD (dado faltando):** moldura com o contorno genérico de
  Maldição e aviso no log; o bloco segue.

## Dependencies

| Sistema | Direção | Natureza | Interface |
|---|---|---|---|
| Combate núcleo | entra | leitura | Vida, escudo, recusas, `jogador_atingido`, `recusou_morte`, Vida do inimigo (Combate UI) |
| Selo e Fluxo | entra | leitura | Fluxo, custo, estados, `selo_sem_fluxo` |
| Movimento e esquiva | entra | leitura | cargas, máximo, fração da recarga, `esquiva`, `esquiva_sem_carga` |
| Economia de Fragmentos | entra | leitura | `saldo()`, `saldo_mudou(saldo, delta, origem)` |
| Câmaras e ondas / Portas e recompensas | entra | leitura | porta interagível e alcance (Câmaras R13); nota de edição pendente: remover "número da câmara" dos UI Requirements de Câmaras |
| Input e controle | entra | leitura | `rotulo_acao(acao, dispositivo)` (glifo por dispositivo); remapeamento |
| Run e regiões | entra | leitura | estado de jogo (Jogo, Pausa, Transição, Encerrada) |
| Bênçãos (Tradições) | entra | leitura | `oferta_aberta`, `bencao_tomada` (O Fundo do Poço: marca no `limiar_vida` do dado; 50% sem dado) |
| Cena 3/4 e câmera | entra | leitura | camada de pós (z 50) da vinheta (OQ 9); viewport e quadro de 1920 × 1080 (R2) |
| Modificadores e atributos | entra | leitura | `vida_max`, máximo de cargas |
| Pipeline visual | entra | rígida | camada de UI, fontes, paleta, orçamento de draw calls |
| Conteúdo orientado a dados | entra | rígida | `HudTuning` (14 campos; já registrado no Conteúdo R1) |
| Chefes (reservado) | entra | reservada | Vida e fases do chefe (R11) |
| Feedback de combate (VFX) | sai | divisão | o HUD não mostra números de dano nem "Quebrou!" |
| Tela de bênção e carta | entra | leitura | `preco_revelado`, `tela_fechada`; o HUD recebe (não compartilham elementos; o HUD esconde fios e prompt na oferta e os reexibe em `tela_fechada`) |
| Maldições (emenda Pactos, 2026-11-15) | entra | leitura (por contrato) | `estado_pacto()`, `troca_indisponivel`, `troca_feita` (R19). Maldições lista o HUD em "Depended On By" (HUD e Feedback, Suave, por contrato) |
| Combate núcleo e Armas (emenda Alpha, 2026-11-24) | entra | leitura | `chamado_indisponivel` (emissor Combate R3.1; Maldições R13 item 4) vira aviso "Sem Maldição" (R19b); carta e ícone do Laço dos Pactos (Armas R2c). Contrato a registrar na lista de Dependências de Armas |
| Input e controle (emenda Pactos, 2026-11-15) | entra | leitura | `rotulo_acao("troca", dispositivo)` |
| Selo e Fluxo (emenda Alpha, 2026-11-22) | entra | leitura | Carga do Selo, estado da Ultimate, Domínio, `carga_cheia` (R6b) |
| Input e controle (emenda Alpha) | entra | leitura | `rotulo_acao("selo_supremo", dispositivo)` |
| Chefes (emenda Alpha) | entra | leitura | ~~reservada~~ chave do nome, Vida, `fase2_pct`, troca de fase (R11) |
| Portas e recompensas / Run e regiões (emenda Alpha) | entra | leitura (por contrato) | grafo revelado da região atual, sala atual, nome e camada da região (R11b, R11c) |

Nenhum sistema depende do HUD para **rodar**; sem ele o jogo funciona, só sem
interface.

## Visual/Audio Requirements

- **Osso e tinta** (Art Bible §7.8): Vida em osso segmentado com contorno de tinta; Fluxo
  em magenta (a única cor do grupo); Fragmentos em osso com brilho frio.
- **Segmento perdido:** racha e cai (0,25 s); cura preenche da esquerda para a direita.
- **Vida baixa:** moldura partida, manchas de tinta, vinheta ≤ 8% / ≤ 40%, deixa sonora
  própria (audio-director); teste de legibilidade: com a vinheta máxima, um telégrafo e um
  inimigo na borda mantêm ≥ 40 pontos de L* do chão; se falhar, a vinheta vai para baixo
  da camada de telégrafos e personagens. Posição padrão: camada de pós da Cena (z 50), acima do
  mundo e abaixo da UI; o plano de contingência exige confirmar com a Cena (OQ 9), sem criar 12ª camada.
- **Fluxo Pronto:** brilho leve na gota; **`selo_sem_fluxo`:** pisca o entalhe uma vez.
- **Fragmentos:** acende por 1,5 s ao ganhar, com som de moeda leve.
- **Sons:** `jogador_atingido` e `recusou_morte` são do Áudio/Feedback; o HUD só dispara
  a animação.
- **Bloco do Pacto (emenda Pactos, 2026-11-15):** silhuetas em osso sobre tinta, sem
  magenta (Maldições ML-V1; a gota de Fluxo segue a única cor do grupo); anel de
  recuperação e setor da Troca em osso; nenhum som próprio (`maldicao_recusa`,
  `maldicao_pronta` são ganchos do Feedback). Silhueta de HUD por espécie: asset novo,
  pedido ao art-director (OQ 11).

## Game Feel

- **Latência:** todo elemento atualiza em ≤ 1 passo (16,7 ms) do evento da fonte.
- **Legibilidade periférica:** Vida, Fluxo e Esquiva legíveis a 100% e a 85% de escala
  sem olhar direto (forma e valor, nunca só cor).
- **Sem ruído:** nada pisca mais de 3 vezes por segundo (limitador da Art Bible §7.9 nº 4);
  a Vida baixa respira com ciclo ≥ 2 s; "Redução de movimento" (opção 5) deixa a vinheta estática; "Reduzir flashes" (opção 4) só alimenta o limitador.
- **Peso do dano:** o **número** e o preenchimento da Vida mudam no passo do evento (≤ 1 passo); só a **animação** de rachar começa após o hitstop do Combate. O relógio do HUD roda em tempo real (não em passos vivos) e **pausa** com a pausa.

## UI Requirements

- **Grupo inferior esquerdo** (Vida, Fluxo, Esquiva) com placa de tinta ≥ 92%.
- **Bloco do Pacto** (emenda Pactos, 2026-11-15): placa própria ≥ 92%, acima do grupo
  (R15–R19); entra na spec de UX do HUD (`design/ux/hud.md`).
- **Opções do HUD** (menu de opções, outro GDD de UX): escala de UI, número de Vida,
  Vida colorida, alto contraste, vinheta, fonte.
- Todas as medidas a 1920 × 1080 / 100%; a 150% o grupo cabe em 1280 × 720 (R13).
- A spec de UX (`design/ux/hud.md`) é feita com `/ux-design` antes das epics (UX Flag
  dos GDDs de Movimento e Selo): este GDD é a base de regras.

> **📌 UX Flag — HUD:** na Pré-Produção, rodar `/ux-design` para o HUD antes das epics.

## Cross-References

- Art Bible §7.1, §7.4, §7.8, §7.9; Combate "UI Requirements" e V10/V11; Movimento "UI
  Requirements" e V5; Selo "UI Requirements"; Economia R8, F1; Câmaras R12 e R13; Run R7/R12.
- Índice: linha 28.
- Emenda Pactos (2026-11-15): `design/gdd/maldicoes.md` (R8–R11, R14, UI Requirements,
  ML-V1, catálogo: Passiva 2 do *Soberano do Limiar*); `design/gdd/input-e-controle.md`
  (R1a, `rotulo_acao("troca")`).

## Acceptance Criteria

Tipos: [L] lógica (unitário, fontes falsas), [I] integração, [V] visual (screenshot em
`production/qa/evidence/`).

- **AC-HD-01 [L] F1 — segmentos.** Vida 34/80 com 10 por segmento: 8 segmentos, 3 cheios, o 4º a 0,4; `vida_max` 100: 10; `vida_max` 20: 2; `vida_max` 85 com Vida 85: 9 segmentos, o 9º com capacidade 5 (metade da largura) e cheio.
- **AC-HD-02 [L] F2 — largura.** Vida 100 → 347 px; Vida 150 → 480 px com `segmento_px'` 29,2; nunca passa de `barra_max_frac × 1920` antes da escala; a 150% de escala, Vida 100 → 520,5 px.
- **AC-HD-03 [L] R3 — rachar.** `jogador_atingido` com Vida perdida 10 racha o segmento correspondente; com escudo absorvendo tudo (Vida perdida 0) nenhum racha; Vida perdida 25 a partir de 34/80 (Vida fica 9): racham o 4º (parcial), o 3º e o 2º inteiros e parte do 1º; a latência do número de Vida é ≤ 1 passo.
- **AC-HD-04 [L] R3 — Fundo do Poço.** Com a bênção, uma marca na posição do `limiar_vida` do dado dela (com `limiar_vida` 0,40: a 40% da barra; sem dado: 50%); sem a bênção, nenhuma.
- **AC-HD-05 [L] F3 — liga.** `vida_max` 100: Vida 25 liga a Vida baixa; Vida 26 não.
- **AC-HD-06 [L] F3 — histerese.** Subindo de 25 para 30 continua ligada; em 31 desliga; descendo de 31 para 26 continua desligada.
- **AC-HD-07 [L] F3 — Vida pequena.** `vida_max` 20: liga ≤ 5, desliga > 6.
- **AC-HD-08 [L] R4 — vinheta.** A vinheta nunca passa de `vinheta_max_borda` (8%) por borda nem de `vinheta_opacidade_max` (40%), mesmo com a opção 6 em 100%.
- **AC-HD-09 [L] R5 — escudo e recusas.** Sem escudo e sem recusas nada é desenhado; com recusas 2, dois pontos; com 5, no máximo 3; escudo 20 sobre Vida 90/100: faixa de 10 (limitada ao resto), some ao zerar.
- **AC-HD-10 [L] F4/R6 — Fluxo.** Fluxo 39: Sem Fluxo; 40: Pronto; entalhe a 0,40 de `fluxo_max`; gota a 24 px com Fluxo 50; Fluxo 100 com recarga > 0: Em recarga (ícone escurecido), não Pronto.
- **AC-HD-11 [L] R6 — `selo_sem_fluxo`.** Um evento por toque novo (Selo AC-SF-08): o pisca acontece uma vez por evento; segurar o botão não gera evento novo, então um pisca só.
- **AC-HD-12 [L] F5/R7 — Esquiva.** 2 cargas de 3, recarga a 0,5: chevrons 1 e 2 cheios, o 3º a 50%; `esquiva_sem_carga` estremece 80 ms.
- **AC-HD-13 [L] F6/R8 — "+N".** +2 e, 1 s depois, +3: mostra "+5" por 1,5 s após o último; um ganho depois de 1,5 s abre "+N" novo.
- **AC-HD-14 [L] R8 — Fragmentos.** Saldo 1 234 mostra "1 234"; delta < 0 mostra "−N"; saldo sem `saldo_mudou` não pisca.
- **AC-HD-15 [L] F7/R9 — fio.** Vida 12/40: fio a 30%; invisível antes do primeiro dano; some 120 passos após o último; reinicia a cada dano; elite 1,5× mais largo.
- **AC-HD-16 [L] R9 — morte.** Inimigo morto: fio some no mesmo passo.
- **AC-HD-17 [L] R10 — prompt.** O limiar de 111 px é a **distância entre centros** = `porta_raio_px` 69 + raio do jogador 27 + `interagir_folga_px` 15 (Câmaras R13): a 111 px do centro da porta o prompt "Interagir" aparece; a 112 px não; some ao abrir a Bênção e na Transição; sem prompt na pedra do santuário.
- **AC-HD-18 [L] R10 — glifo.** Trocar de teclado para gamepad troca o glifo do prompt e do Selo no passo seguinte.
- **AC-HD-19 [L] R12 — estados.** Em Bênção: grupo inferior e Fragmentos visíveis, fios e prompt ocultos; em Pausa: esmaecido a 60%; em Transição: fade de 0,25 s (≤ 300 ms com redução de movimento).
- **AC-HD-20 [L] R11 — chefe reservado.** Sem Chefes, a barra de chefe não existe na cena; nenhum erro por fonte ausente.
- **AC-HD-21 [L] R1 — só lê.** A interface de leitura passada ao HUD não expõe nenhum método de escrita; o HUD roda com fontes falsas, sem cena de jogo (R14).
- **AC-HD-22 [L] F3 — `vida_max` muda.** `vida_max` 100, Vida 25 (Vida baixa ligada) → 150: Vida 75 (Modificadores F4), 15 segmentos, e a Vida baixa desliga (75 > ceil(0,30 × 150) = 45).
- **AC-HD-23 [L] Edge — `recusou_morte`.** A barra salta à Vida nova sem preencher em animação; a moldura partida liga se ≤ limiar.
- **AC-HD-24 [L] Edge — pausa.** "+5" com 1,0 s restante: pausar 10 s e retomar mantém 1,0 s restante.
- **AC-HD-25 [L] R13 — opções.** Opção 9 troca o osso por vermelho-tinta; opção 10 liga placas a 100%; opção 8 desliga o número de Vida; opção 5 deixa a vinheta estática; opção 6 a 50% reduz a opacidade da vinheta pela metade; opções 9 e 10 juntas valem as duas.
- **AC-HD-26 [V] R2 — layout.** Screenshot a 1920 × 1080 a 100%: nenhum elemento **de tela** dentro do retângulo central de 60% × 70% (prompt e fio de mundo isentos); margem de 48 px; placa do grupo ≥ 92%.
- **AC-HD-27 [V] R13 — 150%.** Screenshot a 1280 × 720 com escala 150%: o grupo inferior cabe na tela (invadir o retângulo central é a exceção aceita, R2).
- **AC-HD-28 [V] R4 — Vida baixa.** Screenshot com Vida baixa, um telégrafo e um inimigo na borda: L* ≥ 40 do chão e vinheta ≤ 8%; repetido com a opção 9 (Vida colorida): a mancha de tinta mantém o contraste.

- **AC-HD-29 [L] R9 — limite e elite.** 9 inimigos com fio: 9 fios; um 10º (fora do teto) mostra só os 9 mais próximos; elite com Vida 5/100 mostra o fio a 5%, 1,5× mais largo, sem mudar de forma.
- **AC-HD-30 [L] R9 — dano sem `acerto`.** Dano do Selo e de status (sem `acerto`) faz o fio aparecer.
- **AC-HD-31 [L] R14 — estado inicial.** Recriar o HUD na Transição com a bênção O Fundo do Poço, saldo 26, Vida 40/100 e Fluxo 40: a marca de 50%, o saldo, a Vida e o Fluxo aparecem sem receber evento.
- **AC-HD-32 [L] R7 — máximo de cargas muda.** Máximo 2 → 3 por bênção: aparece o 3º chevron, vazio, sem animação de recarga.
- **AC-HD-33 [L] R12 — início, final e Encerrada.** Nas telas de início e final e no estado Encerrada, nenhum elemento de combate é desenhado.
- **AC-HD-34 [V] R2 — ancoragem em ultrawide (provisório).** Screenshot a 2560 × 1080 a 100%: Vida, Fluxo, Esquiva e Fragmentos ancorados nas bordas do viewport (margem de 48 px), e nenhum elemento de tela dentro do retângulo central de 60% × 70% do quadro de 1920 × 1080 centralizado.
- **AC-HD-35 [L] R3 — `preco_revelado`.** Bênção com preço em Vida: o número e o preenchimento da Vida mudam no quadro de `escolher`; nenhum segmento racha antes de `preco_revelado`; ao receber `preco_revelado` a animação de rachar começa (0,25 s); o traço dourado da confirmação voa para o grupo inferior (Vida).
- **AC-HD-36 [L] R12 — `tela_fechada`.** Com a Bênção aberta, fios e prompt ficam ocultos; em `tela_fechada` fios (com a janela de `fio_visivel_s` ainda válida) e o prompt (se a porta continua interagível) voltam a aparecer no mesmo passo; sem `tela_fechada`, não voltam.
**Bloco do Pacto (emenda Pactos, 2026-11-15)**

- **AC-HD-38 [L] R15 — existência.** Run sem Pactos, ou Pactos com dupla vazia: o bloco não existe na cena e nenhum erro por fonte ausente; Pactos com 1 Maldição: Slot de Campo e Vida, sem Slot de Reserva nem Selo da Troca, placa de 228 × 88.
- **AC-HD-39 [L] R15 — posição.** Grupo padrão de y 922 a 1032: o bloco ocupa x 48–380 e y 822–910 a 100%; com o topo do grupo movido para y 880, o bloco vai a y 780–868 (intervalo de 12 px mantido).
- **AC-HD-40 [L] F8 — Vida.** Baluarte em campo com 68/135: 14 segmentos, 6 cheios, o 7º a 0,8, número "68/135"; com a opção 8 desligada, sem número.
- **AC-HD-41 [L] F8/R17 — Exausta.** Reserva Exausta com `restante_exausta` 210 de 600: silhueta em contorno, anel a 0,65; *Soberano do Limiar* com 240 de 480: anel a 0,50; ao ficar Pronta, o anel some e a silhueta volta cheia.
- **AC-HD-42 [L] F8/R17 — recarga da Troca.** `recarga_troca_passos` 90 de 240: setor a 0,375 e Selo da Troca em contorno; recarga 0, reserva Pronta e campo Ativa (`troca_disponivel` verdadeiro): Selo cheio, sem setor; campo Saltando (`troca_disponivel` falso): Selo em contorno.
- **AC-HD-43 [L] R18 — recusa.** Um `troca_indisponivel`: uma sacudida de 4 px por 0,15 s do Slot de Reserva e do Selo; segurar o botão (sem evento novo) não sacode de novo; dois eventos em 0,1 s: a sacudida reinicia sem passar de 4 px; com redução de movimento: pulso do contorno, deslocamento 0.
- **AC-HD-44 [L] R18 — troca.** `troca_feita(automatica)` com Vida 0 em campo: no mesmo passo o Slot de Campo mostra a antiga reserva e o Slot de Reserva a Exausta em contorno com anel 0.
- **AC-HD-45 [L] R17 — duas Exaustas.** Campo vazio, Exaustas com 300 e 120 restantes de 600: o Slot de Campo mostra a de 120 em contorno (anel 0,80) e o de Reserva a de 300 (anel 0,50).
- **AC-HD-46 [L] R19 — rótulo e estado inicial.** Recriar o HUD na Transição com a dupla em (Ativa 60/95; Exausta 210/600) e recarga 90: os valores aparecem sem evento; binds padrão: o Selo mostra "R" no teclado e o glifo de LT no gamepad; trocar de dispositivo troca o glifo no passo seguinte.
- **AC-HD-47 [V] R15 — layout com Pactos.** Screenshot a 1920 × 1080 / 100% com o bloco, Vida 100, Fluxo e 3 chevrons: nenhum elemento de tela no retângulo central de 60% × 70%, margem de 48 px, as duas placas ≥ 92% e sem sobreposição entre bloco e grupo; repetido com Vida 150 (barra de 480 px): o bloco não se move nem sobrepõe; repetido a 1280 × 720 / 150%: os dois cabem na tela.

**Carga do Selo, chefe, minimapa e região (emenda Alpha, 2026-11-22)**

- **AC-HD-48 [L] F9/R6b — segmentos.** Carga 37,5 com c 12,5: 3 de 8 cheios; carga 100: 8 de 8, estado Pronta; c 15 e carga 100: 7 de 7; Domínio com 135 de 270: barra a 48 px; `total_dominio` 0: fração 0, sem erro.
- **AC-HD-49 [L] R6b — estados e evento.** `carga_cheia`: um flash da barra; Pronta com esquiva ativa: ícone escurecido (Bloqueado); `selo_supremo`: estado Domínio no mesmo passo; `dominio_fim`: Carregando com 0 de 8.
- **AC-HD-50 [L] R6b — rótulo.** Binds padrão: o ícone da Ultimate mostra "F" no teclado e o glifo de LB no gamepad; remapeada para G, mostra "G"; trocar de dispositivo troca o glifo no passo seguinte.
- **AC-HD-51 [L] F10 — tamanho.** 100%/100%: lado 200; grade 5 × 7: célula 24; 12 × 12: 15; 30 × 30: modo janela, célula 8, k 23; UI 150% e minimapa 150%: lado 336.
- **AC-HD-52 [L] R11b — desenho.** Grafo falso com 6 salas (1 atual, 2 visitadas, 2 reveladas, 1 desconhecida): 5 quadrados desenhados, a desconhecida não; a atual com contorno grosso; a ligação para a desconhecida é só um toco; o ícone de chefe aparece na sala de tipo chefe. Troca de sala: atualiza no mesmo passo.
- **AC-HD-53 [V] R11b/R2 — layout.** Screenshot a 1920 × 1080 com minimapa a 100% e a 150% × 150%: o minimapa e o indicador ficam fora do retângulo central de 60% × 70%, margem de 48 px; repetido com alto contraste (placa 100%, contornos 3 px).
- **AC-HD-54 [L] R11c — região.** Região com chave de nome e camada 3 de 9 (dado falso): o indicador mostra o texto da chave e "camada 3 de 9"; ao entrar em região nova, atualiza no passo; sem chave: id cru e aviso; com o minimapa desligado, o indicador continua.
- **AC-HD-55 [L] R11 — barra de chefe.** Chefe falso com chave de nome e `fase2_pct` 0,5: a barra aparece quando ele fica atingível, com o nome da chave e a marca a 50%; na troca de fase, a marca se parte, a moldura fica dupla e "Fase 2" aparece; na invulnerabilidade, contorno tracejado; na morte, some no passo.
- **AC-HD-56 [V] R11 — chefe nas duas fases.** Screenshot da barra na fase 1 e na fase 2: a diferença lê por forma (marca partida, traço duplo) com a opção de alto contraste ligada e desligada.
- **AC-HD-57 [L] R11b/R12 — visibilidade.** Bênção aberta: minimapa oculto; luta de chefe: oculto; Pausa: esmaecido a 60%; opção desligado: não existe na cena e nenhum erro.

**Laço dos Pactos (emenda Alpha, 2026-11-24)**

- **AC-HD-58 [L] R19b — `chamado_indisponivel`, três casos.** Fonte falsa: (a) Maldição `Saltando` + evento: a Marca de Saltando pisca 1 vez por 0,6 s; (b) as duas Exaustas + evento: o contorno do Slot de Campo pisca 1 vez; (c) dupla vazia + evento: o rótulo "Sem Maldição" aparece 12 px acima do grupo por 0,6 s, o Bloco do Pacto não é criado e nenhum erro por fonte ausente. Em nenhum caso há tremor nem pedido do som de recusa. Evento novo no meio do aviso: reinicia, sem duplicar o rótulo.
- **AC-HD-59 [V] R19b — aviso na tela.** Screenshot a 1920 × 1080 / 100% do caso (c) e do caso (b): rótulo e contorno legíveis com alto contraste ligado e desligado; o rótulo fica fora do retângulo central de 60% × 70%.
- **AC-HD-60 [UI] R19b — carta.** Screenshot da Escolha de arma com o catálogo de fábrica: a carta da Pactos diz "Laço dos Pactos", Vida 95, ícone de chicote; nenhum texto ou ícone de "Besta", "Virote" ou "Chamado (Especial)" em toda a tela.

- **AC-HD-37 [L] Validação — faixa do `HudTuning`.** Um `HudTuning` com `margem_segura_px` 70 gera o erro HU14; com `vinheta_opacidade_max` 0,50, HU7; com `vida_por_segmento` 4, HU1; o dado de fábrica não gera nenhum HU; cada um dos 14 campos fora da faixa gera só o código do seu campo (HU1 a HU14).

## Open Questions

| # | Pergunta | Dono | Resolver até |
|---|---|---|---|
| 1 | Barra de chefe: layout final, fases e nome. **(emenda Alpha, 2026-11-22)** Regra escrita na R11 (nome por chave, `fase2_pct` do dado, traço duplo); falta o desenho final das molduras por chefe | Chefes / art-director | `/ux-design` do HUD |
| 13 | **(emenda Alpha)** Posição exata do ícone e da barra da Carga do Selo dentro da placa do grupo (~420 × 110 px pode crescer) e cor (osso proposto; magenta é do Fluxo, dourado do acerto marcado) | art-director + ux-designer | `/ux-design` do HUD |
| 14 | **(emenda Alpha)** Opções novas "escala do minimapa" e "minimapa desligado": pedido de adição à Art Bible §7.9 | art-director / accessibility-specialist | `/ux-design` do HUD |
| 15 | **(emenda Alpha)** Contratos: Portas expõe o grafo revelado (posição na grade, tipo, revelação, conexões; tarefa 32); Run expõe região atual, chave do nome e camada i de L; Chefes expõe chave do nome, `fase2_pct` e troca de fase; Selo expõe a Carga; Conteúdo registra HU18–HU23 | Portas, Run, Chefes, Selo, Conteúdo | `/review-all-gdds` |
| 2 | Visual do escudo e das recusas de morte (propostos aqui) | art-director | `/ux-design` do HUD |
| 3 | Grupo inferior de ~420 px × barra de até 480 px: placa que cresce e quebra em duas linhas a 150% / Vigor alto | art-director + UX | `/ux-design` do HUD |
| 4 | Deixa sonora da Vida baixa e som do ganho de Fragmentos | audio-director | Áudio |
| 5 | ~~Conteúdo: `HudTuning` (14 campos) e validação~~ **Resolvida:** `HudTuning` já está no Conteúdo (R1) | Conteúdo | — |
| 6 | Fio de Vida do inimigo e prompt: ficam no HUD ou no Feedback de combate? (propostos aqui) | Feedback de combate | GDD de Feedback |
| 7 | Tela final e tela de início (resumo da Run) | UX / Run OQ 4 | `/ux-design` |
| 9 | A vinheta de Vida baixa fica na camada de pós da Cena (z 50); o plano de contingência "abaixo de telégrafos e personagens" é possível sem criar 12ª camada? | Cena 3/4 | `/review-all-gdds` |
| 10 | Ancoragem em ultrawide (R2, regra provisória): confirmar bordas do viewport e quadro central de 1920 × 1080 (AC-HD-34) | Cena / art-director | `/ux-design` do HUD |
| 11 | **(emenda Pactos, 2026-11-15)** Silhuetas de HUD das 4 espécies (72 e 56 px), desenho do anel e do setor, e se a troca de slots ganha animação de cruzar (R18) | art-director + ux-designer | `/ux-design` do HUD |
| 12 | **(emenda Pactos, 2026-11-15)** Contratos: Maldições expõe `estado_pacto()`, `troca_disponivel` e `troca_feita(manual\|automatica)` (R19); Conteúdo registra HU15–HU17 | Maldições, Conteúdo | aprovação da emenda |
| 8 | Contratos: Câmaras (tirar "número da câmara"), Selo (tirar "número de Fluxo" ou pedir opção à Art Bible), Combate (fio e prompt são do HUD), Art Bible §7.8 (exceção do retângulo central a 125%/150%) | Câmaras, Selo, Combate, art-director | `/review-all-gdds` |
