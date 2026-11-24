# Khaeros — Conceito do Jogo e Pilares

> **Status**: Approved (v1.1 — v1.0 aprovado pelo Creative Director em 2026-11-05; emenda Pactos v1.1 aprovada pelo usuário em 2026-11-16). Pendências 3–7 da §13 seguem abertas para a Fatia Vertical.
> **Nota de versão v1.1 (emenda Pactos, 2026-11-15, aprovada pelo usuário em 2026-11-16):** Pactos entra no MVP como 3ª Doutrina, com a Besta do Vínculo e as **Maldições** (`maldicoes.md`); o chefe do Limiar no MVP passa a ser a Maldição-chefe **Soberano do Limiar** (`chefes.md`). Emendas em §4, §5, §6, §12 e §13; o resto do documento não mudou.
> **Nota (emenda Alpha, 2026-11-24; decisão do usuário de 2026-11-23):** a arma da Pactos é o **Laço dos Pactos** (chicote do cânone), que reverte a adaptação de 2026-11-05 (Besta do Vínculo / Virote). Emendas em §4, §6, §12 e §13; Batráquio Colossal = Anomalia Maior como encontro do Veio; chefe do Limiar = Soberano do Limiar. Revisão final (2026-11-24): §4 e glossário passam de 2 regiões de 7 câmaras para os 9 reinos do Alpha ("reino" na UI, "zona" na ficção). Last Updated: 2026-11-24.
> **Data:** 2026-11-05 · **Engine:** Godot 4.7 / GDScript (ver `project.yaml`)
> **Fonte da verdade do universo:** `C:\Users\lucas\Desktop\Khaeros` (repo Khaeros).
> Este documento **traduz** o cânone para o jogo novo; nunca reescreve o cânone.
> Onde os dois discordarem, o repo Khaeros vence até o CD decidir o contrário.

## Legenda de status (usada em todo o documento)

| Marca | Significado |
|---|---|
| **[CÂNONE]** | Existe no repo Khaeros, com fonte citada. Não se altera aqui. |
| **[ADAPTAÇÃO]** | Cânone traduzido para ação/Godot; a ideia é canônica, a forma é nova. |
| **[PROPOSTA]** | Invenção nova, para o CD aprovar. Nada marcado assim é cânone ainda. |
| **[DESCARTADO]** | Invenção do protótipo "Eco das Brasas" — não usar (o CD disse que fez a ideia se perder). |

---

## 1. Pitch

**Um roguelike de ação sala-a-sala, em câmera 3/4, em que um Iniciado da
Universidade desce à Beira — a zona instável onde o Colapso ainda respira — e
volta mais forte, ou não volta, a cada tentativa, carregando as Tradições dos
seus Mestres como bênçãos.**

Referência de jogabilidade: **Hades II** (estrutura, câmera, combate, interface).
Nada de Hades é copiado — nem arte, nem personagens, nem nomes, nem textos.
Tudo o que aparece na tela é de Khaeros.

**Referência secundária: Mark of the Deep** (Mad Mimic, 2025; aventura de
exploração com combate de ritmo "soulslike"; pesquisa rápida em resenhas, 2026-11-13).
É referência de *sensação de combate e ritmo*, não de estrutura: o jogo é
metroidvania, e Khaeros segue sala a sala. Nada dele é copiado (arte, nomes,
mundo, textos, sistemas). O que ele empresta, sem mudar os pilares P1 a P5 nem o
escopo do MVP:

| Empréstimo | Onde já vive em Khaeros |
|---|---|
| Golpe com compromisso e leitura de janela: o jogador paga por errar o tempo, em vez de apertar botão sem custo | P3 (todo ataque é telegrafado; a esquiva sempre responde) e Combate núcleo (combo da Lâmina, o terceiro golpe pesado) |
| Peso do impacto: hitstop e resposta no corpo que acerta e no que é atingido | Combate núcleo (hitstop de 3 e 6 passos) e Feedback de combate |
| Armas novas que mudam o ritmo, não só os números | Armas das Doutrinas (uma por Doutrina) |

**O que evitar** (críticas recorrentes às resenhas do jogo): combate lento por
inimigo básico exigir golpes demais, e prioridade de animação alta demais, que
faz o jogador levar golpe no meio de uma ação já iniciada. Khaeros mantém o
ritmo de Hades II, com resposta rápida ao comando do jogador. O protótipo do combate
(`prototypes/combate-camara-concept/`) é onde se confere isso, jogando.

Fontes: resenhas e páginas de imprensa do jogo; não houve acesso à
documentação oficial de combate, então o resumo acima descreve a recepção
crítica e não o sistema interno.

## 2. Fantasia do jogador

Ser um aprendiz que **escolheu uma filosofia** (Doutrina) e a prova no lugar mais
perigoso do mundo. Cada bênção não é "mais dano": é uma **escola de pensamento
sobre a Maldição** que o jogador aceita carregar ([CÂNONE] — Doutrinas/Tradições
são "escolas de pensamento sobre a Maldição/Colapso", `baseline.md` §1). A Beira
cobra um preço por cada passo ([CÂNONE] Inviolável II, "A Beira Contada").

O jogador **escolhe o nome do seu Iniciado** ([PROPOSTA] — decisão do CD,
2026-11-05). O papel continua o canônico: "o Iniciado" que jura uma Doutrina no
Rito de Iniciação (`baseline.md` §54.6, Ficha do Iniciado §57.5).

## 3. Pilares de design

Os pilares abaixo derivam dos **7 Pilares congelados** de Khaeros
(`baseline.md` §2) e da revisão do pivô para ação (§54.2). Cada um diz de onde
vem.

| # | Pilar | O que significa na prática | Origem |
|---|---|---|---|
| P1 | **Toda bênção é uma filosofia** | A escolha de Tradição define o build e a identidade da run. Cartas dizem *o que a Tradição acredita*, não só o número. | Pilar 5 "Pertencimento por Filosofia" + §54.4 (18 Tradições → 18 bênçãos) |
| P2 | **A Beira cobra** | Toda vantagem tem preço visível: portas de risco (Altar de Provação), Vida que não volta inteira, troca de oferta limitada. Nada é de graça. | Pilar 4 "Escassez Real" + Inviolável I (Preço Equivalente) e II (Beira Contada) |
| P3 | **Reflexo que se lê** | Todo ataque inimigo é telegrafado no chão; a esquiva com invulnerabilidade sempre responde. Morrer tem que parecer culpa do jogador, nunca do jogo. | Pilar 2 rebalanceado (§54.2) + game feel (§55: hitstop, buffer, cancelamento) |
| P4 | **Ritual, não pressão** | Run curta, volta ao Campus, conversa, melhora, desce de novo. Sem FOMO, sem diária obrigatória. | Pilar 6 "Retenção por Ritual" |
| P5 | **O mundo não se explica de uma vez** | Lore chega em fragmento, nunca em biografia. Mistérios congelados continuam mistérios. | Lore Freeze v1.0 + Doc Nº 018 §3 ("fragmento, nunca biografia") |

**Anti-pilares (o que este jogo NÃO é):**
- Não é um serviço vivo: sem MMO, sem ranking obrigatório, sem monetização nem
  pay-to-win. A **run solo é a experiência completa**; o **co-op online de 1 a 4
  jogadores é opcional e vem depois do MVP** (decisão do usuário, 2026-11-13;
  ver seção 13b). PC.
- Não cria cosmologia nova (o Colapso, a Mentira e os 7 Invioláveis seguem sem conteúdo novo).
- Não é uma recriação de Hades: a estrutura de gênero é a referência, a identidade é Khaeros.

**Pilares de Khaeros que NÃO se aplicam a este jogo** ([PROPOSTA] — confirmar):
- Pilar 1 "A Interface É o Mundo" — já substituído no modo de ação (§54.2).
- Pilar 7 "Mobile-First" — este jogo é PC (Windows), teclado/mouse + gamepad parcial.
- Zero-Trust/servidor/replay determinístico (§54.3) — premissas técnicas do
  modo web. O MVP e a run solo são offline, sem servidor. O **determinismo**
  volta como requisito do **co-op online opcional** (pós-MVP): RNG e simulação
  precisam coincidir entre as máquinas dos jogadores. Isso não obriga ranking
  online nem serviço vivo.

## 4. Loop principal

```
Campus (hub) ─► Rito/escolha de arma ─► Run na Beira ─► morte ou vitória ─► Campus
   ▲                                       │
   └── Oficina de Reforja (Fragmentos) ◄───┘
```

**Run** ([ADAPTAÇÃO] de `arenaContent.ts` `ARENA_REGIONS`):
1. ~~**Limiar da Beira** — 7 câmaras (combate ×3, Santuário, combate ×2, chefe **Anomalia Maior** (substituído pela emenda Pactos: no MVP o chefe do Limiar é o Soberano do Limiar, ver "Chefe do Limiar no MVP" abaixo)).~~
2. ~~**Veio Instável** — 7 câmaras (combate ×2, Santuário, combate ×3, chefe **Guardião do Rito**).~~

**Run do Alpha — 9 reinos (emenda Alpha, 2026-11-24).** A run desce uma árvore de 9
reinos, cada um com chefe próprio (nomes aprovados pelo usuário em 2026-11-22,
`design/narrative/proposta-nomes-9-reinos.md` §1–§2). **"Reino" é rótulo de interface e
de produção; no texto in-world (códex, falas, gravuras) o termo é "zona".** Estrutura de
salas, ramos e multiplicadores: `run-e-regioes.md`; chefes: `chefes.md`.

| Ordem | Reino (UI) | id | Chefe |
|---|---|---|---|
| 0 | Limiar da Beira | `limiar_da_beira` | Soberano do Limiar (título da Anomalia Maior) |
| 1 | Floresta dos Sussurros | `floresta_dos_sussurros` | Devorador de Sussurros |
| 2 | Veio Instável | `veio_instavel` | Guardião do Rito |
| 3 | Fornalha Morta | `fornalha_morta` | Colosso de Cinza |
| 4 | Margem Alagada | `margem_alagada` | Serpente da Maré Errante |
| 5 | Escarpas Suspensas | `escarpas_suspensas` | Vigia das Escarpas |
| 6 | Observatório Despedaçado | `observatorio_despedacado` | Credor da Fenda |
| 7 | Fendas Cinzentas | `fendas_cinzentas` | Quebra-Grilhões |
| 8 | Garganta da Beira | `garganta_da_beira` | Pesadelo da Garganta |

A *Anomalia Maior* do cânone é o título do Soberano do Limiar; o id `anomalia_maior`
vira encontro do Veio Instável (Batráquio Colossal), não chefe.

**Escopo do MVP (emenda Pactos, 2026-11-15):**
- **Doutrinas jogáveis:** 3 — Lâmina, Ressonância e **Pactos** (~~Besta do Vínculo~~ **Laço dos Pactos**, emenda Alpha 2026-11-24, + Maldições; paridade atual em `armas-das-doutrinas.md` F7-A: piso `4,09%`, teto `2,62%`). A paridade de TTK das três está em `maldicoes.md` F6 (Pactos `10,47–10,53 s`, Lâmina `10,53 s`, Ressonância `10,45 s`).
- **Maldições:** 3 espécies de encontro (Vulto Mudo Comum, Espreitador da Fenda Refinado, Baluarte de Cinza Raro) + o Soberano do Limiar Primordial (`maldicoes.md` §Catálogo). O jogador leva 2 por expedição (uma em campo, outra na reserva).
- ~~**Chefe do Limiar no MVP:** a Maldição-chefe **Soberano do Limiar** na 7ª câmara (`chefes.md` Overview). O cânone e a lista acima dizem **Anomalia Maior**; no MVP ela não entra. A Anomalia Maior fica reservada no manifesto para a Fatia Vertical (`chefes.md` Overview e OQ3). O Guardião do Rito (Veio) segue reservado para o Alpha.~~
  **(emenda Alpha, 2026-11-24):** o chefe do Limiar é o **Soberano do Limiar**, título da **Anomalia Maior** (decisão do usuário de 2026-11-22). O **Guardião do Rito** é o chefe do Veio Instável no Alpha (`chefes.md` R5-A). A arte em forma de sapo da Anomalia Maior virou um encontro do Veio, não chefe. Pactuáveis: chefes dos reinos 0, 2 e 5.
- **Pacto ou derrota:** só quem jurou Pactos escolhe. O chefe Subjugado pode ser pactuado (0 Fragmentos do chefe) ou exorcizado (+6) (`chefes.md` F6).

**Câmara:** porta fecha → ondas de inimigos → câmara limpa → recompensa
aparece → portas abrem mostrando a **próxima recompensa** → jogador escolhe.

**Recompensas de porta** ([CÂNONE] tipos já existentes no modo de ação):
bênção de Tradição, Fragmentos de Eco, cura, **Altar de Provação** (porta
opcional de risco: elites em toda onda, +3 Fragmentos, bênção Rara+, §56.4),
Santuário Esquecido (descanso).

**Entre runs:** Fragmentos de Eco compram melhorias permanentes na **Oficina de
Reforja** ([CÂNONE] §57.2 — Vigor do Juramento, Ímpeto da Doutrina, Fluxo
Profundo, Fôlego da Beira, Juramento Renovado, Recusa dos Que Ficam).

## 5. Estrutura de Hades II → equivalente em Khaeros

| Elemento do gênero (ref. Hades II) | Em Khaeros | Status |
|---|---|---|
| Ataque | Ataque da arma da Doutrina (Corte, Pulso, Estocada…) | [CÂNONE] `ARENA_WEAPONS` |
| Especial | Especial da arma (Investida, Onda, Leque de Lâminas…) | [CÂNONE] |
| Esquiva com invulnerabilidade | **Esquiva** (cargas, cancela recuperação) | [CÂNONE] §54.4, §55.2 |
| Feitiço de área | **Selo** — gasta **Fluxo**, área que desacelera e fere | [CÂNONE] §54.4 |
| Bênçãos de deuses em cartas | **Tradições** oferecidas pelos **Mestres** da Doutrina, em cartas, com o jogo congelado | Tradições [CÂNONE]; Mestres como ofertantes [PROPOSTA] — ver §7 |
| Raridade de bênção | Comum / Rara / Épica (×1 / ×1,5 / ×2) | [CÂNONE] `ARENA_RARITY_NAMES` |
| Trocar oferta | "↻ Trocar ofertas", cargas pela Oficina | [CÂNONE] §57.3 |
| Moeda de meta-progressão | **Fragmento de Eco da Beira** | [CÂNONE] |
| Melhorias permanentes (cartas no hub) | **Oficina de Reforja** | [CÂNONE] §57.2 |
| "Desafio à morte" | **Recusa dos Que Ficam** / bênção Os Que Ficam | [CÂNONE] |
| Inimigos elite | Elites (armadura, aura dourada) a partir da profundidade 3 | [CÂNONE] §56.3 |
| Hub com NPCs e conversas | **Campus da Academia** (Universidade da Ressonância) | Local [CÂNONE]; Campus andável [PROPOSTA] (estava em aberto, §54.8) |
| Várias armas trocadas entre runs | 6 armas, uma por Doutrina; a Doutrina jurada é a inicial | [ADAPTAÇÃO] — decisão do CD 2026-11-05, ver §6 |
| Hitstop, buffer de entrada, quebra de guarda | Hitstop, buffer de 10 ticks, "Quebrou!", impacto na parede | [CÂNONE] §55.2 |
| Aliado que luta junto (familiar/companheiro) | **Maldições** da Doutrina de Pactos: autônomas, ligadas pelo fio de vínculo, troca e técnica combinada; o vínculo atravessa runs (`maldicoes.md`, `vinculo-e-pactos.md`) | [ADAPTAÇÃO] (emenda Pactos, 2026-11-15) |
| Chefe de fim de região | Limiar no MVP: **Soberano do Limiar** (Maldição-chefe, pactuável por quem jurou Pactos); Anomalia Maior reservada (§4) | [ADAPTAÇÃO] (emenda Pactos, 2026-11-15) |

## 6. Armas — uma por Doutrina, coerente com a filosofia

**Decisão do CD (2026-11-05):** o jogador pode trocar de arma entre runs, mas
cada arma é **desenhada para a filosofia da sua Doutrina**. A arma inicial é a
da Doutrina jurada no Rito de Iniciação; as outras se liberam com Fragmentos.
Exemplo dado pelo CD: quem faz pacto com criaturas não luta de espada, escudo e
armadura pesada — luta **de longe** enquanto a criatura do pacto luta por ele.

| Doutrina | Filosofia ([CÂNONE] Doc Nº 002/019) | Arma | Ataque / Especial | Status |
|---|---|---|---|---|
| **Lâmina** | foco, timing, ímpeto | Lâmina do Juramento (espada) | Corte em combo / Investida | [CÂNONE] `ARENA_WEAPONS.BLADE` |
| **Guardião** | imutabilidade, sacrifício defensivo | Escudo-Bastião (escudo + golpe pesado, armadura) | Golpe de Escudo / Muralha (reduz dano) | [CÂNONE] |
| **Véu** | ocultação, ação indireta | Adagas do Véu | Estocadas rápidas com Sangramento / Leque de Lâminas | [CÂNONE] |
| **Ressonância** | risco calculado perto do limite | Foco Ressonante (cajado/foco) | Pulso à distância / Onda de Ressonância | [CÂNONE] |
| **Transmutação** | adaptação, nada se desperdiça | Cálice da Transmutação | Gota Corrosiva (Queimadura) / Transmutar à distância | [CÂNONE] |
| ~~**Pactos**~~ | ~~vínculo, o fardo nunca é carregado sozinho~~ | ~~**Besta do Vínculo** (arma de longo alcance) + **Maldições** que lutam corpo a corpo (antes: "criatura do pacto")~~ | ~~Virote à distância / **Chamado do Pacto** (a Maldição em campo avança, segura e atrai inimigos)~~ | ~~**[ADAPTAÇÃO — aprovada 2026-11-05]** — substitui o "Laço dos Pactos" (chicote) do modo web. **MVP** (emenda Pactos, 2026-11-15)~~ |
| **Pactos** (emenda Alpha, 2026-11-24) | vínculo, o fardo nunca é carregado sozinho | **Laço dos Pactos** (chicote) + **Maldições** que lutam ao lado | **Chicote do Vínculo** em arco, perto, que marca o alvo da Maldição / **Círculo de Pacto** em volta do Iniciado, que dispara o **Chamado do Pacto** (a Maldição salta para o lado dele, segura e atrai) | **[CÂNONE]** `arenaContent.ts:67–74` — decisão do usuário de 2026-11-23, que **reverte a adaptação de 2026-11-05**. **MVP** (`armas-das-doutrinas.md` R2c) |

**Pactos com o Laço (emenda Alpha, 2026-11-24; decisão do usuário de
2026-11-23).** A arma da Pactos volta ao cânone: o **Laço dos Pactos**. A
~~Besta do Vínculo~~, o ~~Virote~~ e o Chamado como ~~Especial mirado~~ saem. O
Iniciado luta **perto, em dupla**: o Chicote marca o alvo da Maldição (marca do
Laço, `maldicoes.md` R4); o Círculo abre a roda e chama a Maldição para o lado
dele (`maldicoes.md` R13). Divisão ~55% arma / ~45% Maldição; paridade de TTK
`4,09%` no piso e `2,62%` no teto, meta `±5%` (`armas-das-doutrinas.md` F7-A).
Cura por acerto do cânone não herdada [a confirmar]. O exemplo do CD acima ("luta
de longe") fica como ~~registro~~: a dupla agora divide a mesma roda, e o "fardo
nunca carregado sozinho" passa a ser literal no espaço.

**Pactos no MVP (emenda Pactos, 2026-11-15).** A "criatura do pacto" agora tem
nome e sistema: as **Maldições** (`maldicoes.md` Overview). São resíduos de
Anomalia que aceitaram um pacto, da mesma natureza da Sombra Muda de Serel. O
jogador leva **duas** por expedição: uma em campo, autônoma, presa pelo fio de
vínculo; outra na reserva, que entra pela **Troca** (com Técnica Combinada) ou
sozinha quando a de campo fica Exausta. O jogador age sobre ela só por pedidos
(Chamado, Troca), porque o vínculo é "consentido, não comandado". O pacto nasce
num **encontro especial**: uma Maldição acuada que o jogador protege das
Anomalias, sem derrotá-la, e que consente. Pactos e vínculo são salvos entre
sessões (`vinculo-e-pactos.md`, `save-e-perfil.md`). ~~Números da Besta: Virote
`10` de dano a cada `0,25 s` (`40 DPS`), Chamado `17` de dano com recarga
`2,0 s` (`maldicoes.md` §Constantes).~~ **(emenda Alpha, 2026-11-24)** Números do
Laço: Chicote `12` a cada `0,333 s`, Círculo `16` a cada `2,0 s` (`36,67 DPS` da
arma com hitstop), Chamado `34` no pouso (`armas-das-doutrinas.md` R2c, F7-A).

**~~Por que Pactos muda~~ (registro da adaptação de 2026-11-05, revertida em
2026-11-23):** o "Laço dos Pactos" atual é um chicote corpo a corpo
que cura. A nova versão segue a decisão do CD **e** o cânone dos romances: Serel,
dos Pactos, tem vínculo com a **Sombra Muda**, uma Anomalia resgatada que age com
ela (Vol. I/II). A criatura do pacto do jogador é **da mesma natureza** — um
resíduo de Anomalia vinculado — sem ser a Sombra Muda (que é de Serel). A
Combat Bible já previa "Invocação com entidade própria" como proposta
(`GDD_CombatBible_CoreLoop_Tradicoes.md` §1.3, Fase 2B: vínculo com estado, sem
IA de aggro completa) — este jogo é onde ela nasce.

**Aspectos (variantes de arma):** fora do MVP. Se entrarem, cada Doutrina terá
3 aspectos, um por Tradição ([PROPOSTA] — combina com 6 × 3 = 18).

## 7. Mestres e bênçãos

**Decisão do CD (2026-11-05):** as bênçãos são oferecidas pelos **Mestres** de
cada Doutrina, ao estilo das bênçãos divinas do gênero. O CD abriu exceção de
Lore Freeze para criar os Mestres que faltam e registrar no repo Khaeros
(`docs/NARRATIVE_Mestres_Bencaos_Modo_Acao.md`).

**Como funciona dentro do mundo ([CÂNONE — aprovado 2026-11-05]):** o Mestre não está na Beira. Antes
da descida, cada Mestre "sintoniza" o Iniciado (o mesmo ato de ensinar uma
Tradição no Campus); dentro da Beira, quando uma câmara é limpa, o Fluxo
liberado faz essa sintonia **ressoar**, e a voz do Mestre chega por um instante
oferecendo três leituras da sua Doutrina. Escolher é aceitar a Tradição — e o
preço dela.

| Doutrina | Mestre que oferece | Status |
|---|---|---|
| Lâmina | **Mestre Halvar** | [CÂNONE — aprovado 2026-11-05] — nome novo, Mestre vivo do Campus (Tamsen é a fundadora histórica e **nunca aparece em cena**) |
| Guardião | **Mestre Berrin** | [CÂNONE] — Romance Vol. I (expedição à Zona) |
| Véu | **Mestra Endra** | [CÂNONE] — Romance Vol. I (Cap. 44) |
| Ressonância | **Mestra Maren** | [CÂNONE — aprovado 2026-11-05] — nome novo, Mestra viva (Corah é a fundadora histórica) |
| Transmutação | **Mestra-Conselheira Oreth** | [CÂNONE — aprovado 2026-11-05] — dá nome à "Mestra-Conselheira da Transmutação" que já existe sem nome no Vol. I |
| Pactos | **Mestre Sorcha** | [CÂNONE] — Romance Vol. I/II; continua valendo "Pactos sem fundador nomeado" (Sorcha é professora viva, não fundadora) |

**As 18 bênçãos** são as 18 Tradições com os **nomes canônicos de
`traditions.ts`** (nunca reescritos) e os efeitos de ação já definidos em
`arenaContent.ts` `BOON_EFFECTS` ([CÂNONE] — números são placeholders, regra 4).
Exemplos: O Traço Único (+25% dano do Ataque), O Corte Fantasma (a esquiva
corta), O Fundo do Poço (abaixo de 50% de Vida, +40% de dano), Os Que Ficam
(recusa a morte uma vez), A Matéria Residual (inimigos explodem ao morrer).

**Fora do MVP ([PROPOSTA]):** bênçãos de duas Doutrinas combinadas (equivalente
às "duo" do gênero) — exigem desenho próprio e combat-lab.

## 8. Mundo do jogo

| Elemento | Descrição | Status |
|---|---|---|
| **Campus da Academia / Universidade da Ressonância** | Hub entre runs; centro político e social, "cidade-estado"; instituição falível | [CÂNONE] Compilado §6–7 |
| **A Beira** | Zona instável onde a fronteira entre o Portador e sua própria beira afina; cobra algo pequeno a cada passo | [CÂNONE] Inviolável II, GDD Expedições |
| **Limiar da Beira** (*A Beira Contada*) | Região 1, mais calma | [CÂNONE] `BEIRA_LIMIAR` |
| **Veio Instável** (*As Profundezas*) | Região 2, mais hostil, veios de Fluxo cru | [CÂNONE] `BEIRA_VEIO_INSTAVEL` |
| **Santuário Esquecido** | Câmara de descanso — "um abrigo de pedra que alguém manteve de pé por tempo demais pra ter sido acaso" | [CÂNONE] |
| **Fragmento de Eco da Beira** | Moeda que sai da run | [CÂNONE] |
| **Altar de Provação** | Porta opcional de risco/recompensa | [CÂNONE] §56.4 |
| **Câmaras** | As salas fechadas da run | [CÂNONE] — "câmara" é o termo do modo de ação |
| "Câmaras de Ancoragem" | **Não existe no cânone.** O termo veio do protótipo Eco das Brasas (`mainMenu.ts`). | [DESCARTADO] — usar só "câmara" |
| ~~Beira Profunda (3ª região), Cidade da Cratera~~ | ~~Congelados de propósito, aguardando o CD~~ | ~~**Fora do jogo** até decisão~~ |
| Os 9 reinos (zonas, na ficção) | A Beira vira 9 zonas, todas de tipos de região já canônicos; lista na §4. A "3ª região" fica respondida por elas (proposta de nomes §1) | [ADAPTAÇÃO] (emenda Alpha, 2026-11-24) |
| Cidade da Cratera | Além da Garganta da Beira; nenhum texto do Alpha a cita (proposta de nomes §4.8) | **Fora do jogo** (Future Lore) (emenda Alpha, 2026-11-24) |

**Inimigos** ([CÂNONE] `ARENA_ENEMIES`, derivados dos encontros canônicos):

| Região | Inimigo | Comportamento |
|---|---|---|
| Limiar | Eco Perdido | corpo a corpo |
| Limiar | Anomalia Menor | à distância |
| Limiar | Fenda Errante | investida |
| Veio | Eco do Veio | corpo a corpo, mais rápido |
| Veio | Anomalia do Veio | à distância |
| Veio | Estilhaço Vivo | investida pesada |

**Chefes** ([CÂNONE]): **Anomalia Maior** ("a instabilidade aqui ganhou forma e
fome — maior, mais lenta, mais perigosa de ignorar") e **Guardião do Rito**
(título/função, sem biografia — Compilado §8).

## 9. Regras de Lore Freeze aplicadas a este jogo

Herdadas de `KHAEROS_COMPILADO_MESTRE_001-017.md` §10, com a exceção aberta pelo
CD em 2026-11-05:

1. **Não criar países, Doutrinas nem cosmologia.** O Colapso, a Mentira e os 7
   Invioláveis não ganham conteúdo novo aqui.
2. **Mestres novos só os 3 da §7**, com registro no repo Khaeros. Nenhum
   fundador novo de Tradição. Pactos continua sem fundador nomeado.
3. **Fragmento, nunca biografia.** Texto de jogo (cartas, Santuário, fragmentos
   de lore) não nomeia Mestres-Conselheiros, Cidades-Bastião, a Cratera nem
   resolve mistério dos romances — mesma regra do teste `beiraExpedition.test.ts`.
4. **Personagens dos romances** (Serel, Vahn, Ren, Yenna, Naeve, Isarn) **não
   têm arco no jogo** sem decisão do CD; podem, no máximo, ser mencionados.
5. **Toda invenção nasce [PROPOSTA]** e só vira cânone com sign-off do CD,
   registrado no repo Khaeros.

## 10. O que foi descartado do protótipo "Eco das Brasas"

[DESCARTADO], por decisão do CD (a ideia se perdeu):
- o título "Eco das Brasas";
- as Doutrinas inventadas "Brasas" e "Tempestade";
- os Mestres Ardhe, Sael, Korvan, Imre e Vaelis;
- os biomas Campus Abandonado, Bosque de Vidro e Santuário Submerso;
- o termo "Câmaras de Ancoragem" e "Beira Malfeita";
- os chefes Guardião de Coral, Sacerdotisa de Vidro, Batráquio Colossal e Coração
  do Colapso **como personagens/nomes** (a arte pode ser reaproveitada — §12).

**Mantido do protótipo** (técnica, não lore): câmera 3/4 com chão achatado,
chão pintado contínuo com bordas orgânicas e a pipeline de recorte do verde em
`eco-das-brasas/tools/`.

## 11. Direção de arte e câmera (referência de gênero, não cópia)

- **Câmera 3/4** com o chão achatado; personagem **pequeno na tela** (~1/12 da
  altura), arena inteira visível ou quase.
- **Câmaras fechadas** com bordas **pintadas e orgânicas** (sem grade de tiles
  aparente) e **primeiro plano em silhueta** escura emoldurando a tela.
- **Telégrafos no chão** (círculos, cones, linhas) para todo ataque inimigo.
- **Estilo de quadrinho**: traço preto grosso, cel-shading de 2–3 tons, acentos
  de cor saturada. Paleta de Khaeros: escuros frios + **magenta de Fluxo** +
  dourado de elite/ritual (o protótipo já chegou nisso).
- **Interface**: cartas de bênção com o jogo congelado, portas com o ícone da
  recompensa, HUD mínimo (Vida, Fluxo, cargas de esquiva, Fragmentos).
- Detalhamento vem no **Art Bible** (`/art-bible`), não aqui.

## 12. Arte pronta (Nano Banana) — avaliação

Fonte: `Khaeros/eco-das-brasas/art-in/` + `manifest.json`. Fundo verde #00FF00.
Achado geral: há **dois estilos misturados** — ilustração de quadrinho com
contorno (inimigos, chefes, retratos) e **pixel-art isométrica** (dioramas,
algumas poses). O Art Bible precisa escolher **um**; a recomendação é a
ilustração de quadrinho, que é a que se aproxima do alvo.

| Arte | Serve? | Uso proposto |
|---|---|---|
| **Iniciado** — ficha (frente/lado/costas) + 8 poses de frente + 8 de costas | ✅ Serve | Protagonista. A espada combina com Lâmina; outras Doutrinas precisam da arma trocada. Regerar as poses no estilo final se o Art Bible escolher quadrinho. |
| **Retratos do Iniciado** (várias versões, inclusive um rosto masculino de pele mais escura) | ✅ Serve | Retrato de diálogo; as variações podem virar opções de aparência na criação do personagem ([PROPOSTA]). |
| **Armas**: espada, cajado, adagas | ✅ 3 de 6 | Lâmina, Ressonância (foco), Adagas do Véu. **Faltam:** Escudo-Bastião (Guardião), cálice (Transmutação), ~~**besta**~~ **Laço dos Pactos, chicote** (Pactos; emenda Alpha, 2026-11-24) e a **criatura do pacto**. Emenda Pactos (2026-11-15): a criatura virou as **Maldições** — faltam 4 artes no MVP (Vulto Mudo, Espreitador da Fenda, Baluarte de Cinza e Soberano do Limiar nas formas aliada e de chefe; silhuetas em `maldicoes.md` §Catálogo e `chefes.md` CH-V1). |
| **Espectro** encapuzado | ✅ | **Eco Perdido** (e variante recolorida = Eco do Veio). |
| **Lodo** com olhos | ✅ | **Anomalia Menor** (à distância). |
| **Golem de cristal** (verde-água) / golem de coral (rosa) | ✅ | **Estilhaço Vivo** (investida pesada). |
| **Aranha de cristal**, **vespa de cristal** | ⚠️ Proposta | **Anomalia do Veio** / **Fenda Errante**, lidas como "a instabilidade que ganhou forma" imitando bichos. Precisa do aval do CD. |
| **Carapaça** (caranguejo vermelho), **inseto** (besouro laranja), **anfíbio** (sapo) | ⚠️ Reserva | Sem lugar canônico hoje; guardar para variantes ou descartar. |
| **Soldado** (armadura escura, lança e escudo) | ⚠️ Proposta | Base visual para o **Guardião do Rito** (regerar em escala de chefe). |
| **Batráquio Colossal** (sapo gigante com cristais e vórtice magenta) + arte de apresentação | ✅ Visual / ❌ Nome | ~~**Anomalia Maior** — combina com o texto canônico "ganhou forma e fome — maior, mais lenta". Regerar a arte de apresentação com o nome certo (a atual diz "Chefe do Ato II").~~ **(emenda Alpha, 2026-11-24)** A arte em forma de sapo é a **Anomalia Maior como encontro do Veio Instável**, não chefe. O chefe do Limiar é o **Soberano do Limiar** (título da Anomalia Maior; `chefes.md`). A arte de apresentação ainda precisa do nome certo (a atual diz "Chefe do Ato II"). |
| **Sacerdotisa de Vidro** | ❌ | Personagem do protótipo; não tem papel canônico. Alternativa ao Soldado para o Guardião do Rito só se o CD quiser. |
| **Coração do Colapso** (3 ovos/núcleos) | ❌ | Toca a cosmologia congelada do Colapso. Descartar. |
| **Dioramas isométricos** (floresta, ruínas, portal magenta) | ⚠️ Referência | Bom clima, mas pixel-art isométrica não é o chão 3/4 pintado. Usar como referência de clima, não como asset. |
| **Ícones e molduras de UI** (grades de itens, molduras de carta, painéis) | ⚠️ Parcial | As molduras servem de referência; os rótulos são do protótipo. Regerar com os nomes canônicos. |

Os prompts antigos (`eco-das-brasas/docs/PROMPTS_NANO_BANANA.md`) servem como
base técnica (fundo verde, bloco de estilo), mas precisam trocar todo nome do
protótipo pelos canônicos. Isso será feito em `/asset-spec`, depois do Art Bible.

## 13. Decisões pendentes (do CD)

| # | Pendência | Recomendação |
|---|---|---|
| 1 | ~~Aprovar os 3 Mestres novos~~ | ✅ Aprovado 2026-11-05 |
| 2 | ~~Besta do Vínculo + criatura do pacto~~ | ✅ Aprovado 2026-11-05; detalhar no GDD de combate. **Revertido em 2026-11-23** (emenda Alpha, 2026-11-24): Laço dos Pactos (cânone) + Maldições |
| 3 | Campus andável (como o hub do gênero) ou menu | Andável, pequeno, no 2º marco (o MVP pode ser menu) |
| 4 | Uso de aranha/vespa de cristal como Anomalias | Aprovar a leitura "instabilidade imita forma" |
| 5 | Guardião do Rito: base Soldado ou Sacerdotisa | Soldado (armadura = rito, guarda) |
| 6 | Estilo único: ilustração de quadrinho ou pixel-art | Ilustração de quadrinho com traço preto |
| 7 | Rito de Iniciação jogável dentro do jogo (escolha da Doutrina inicial + nome) | Sim, como tutorial curto |
| 8 | Anomalia Maior: volta na Fatia Vertical como 2º chefe possível do Limiar, ou sai | Reservada no manifesto para a Fatia Vertical (`chefes.md` Overview e OQ3, aprovado em 2026-11-16) |

**Decisões do usuário de 2026-11-15 (emenda Pactos; não reabrir):**
- Pactos ("Domadora de Pactos") é a **3ª Doutrina do MVP**, com ~~a Besta do Vínculo (Virote / Chamado do Pacto)~~ o **Laço dos Pactos** (Chicote do Vínculo / Círculo de Pacto, que dispara o Chamado; emenda Alpha, 2026-11-24).
- As criaturas do pacto se chamam **Maldições** (`maldicoes.md`).
- O jogador leva **2 Maldições** por expedição (uma em campo, outra na reserva). No MVP: 3 espécies de encontro (Vulto Mudo Comum, Espreitador da Fenda Refinado, Baluarte de Cinza Raro) + Soberano do Limiar Primordial.
- **Tudo atravessa runs:** pactos e vínculo de cada Maldição são salvos entre sessões (save mínimo no MVP).
- O pacto nasce num **encontro especial**: a Maldição acuada/ferida é protegida das Anomalias, sem ser derrotada, e consente. Cânone: vínculo "consentido, não comandado", "sem jaulas".
- Raridade é da **espécie** (Comum, Refinado, Raro, Épico, Primordial) e significa quantidade de habilidades.
- Só quem jurou Pactos escolhe entre pacto e derrota. A **Maldição-chefe Soberano do Limiar** fecha o Limiar já no MVP (Subjugado → Pactuar 0 Fragmentos do chefe / Exorcizar +6).
- Abates da Maldição contam como do dono; golpes dela são `de_arma` falso (sem Fluxo, sem hitstop).
- Inimigos miram o jogador salvo se atraídos; Exaustão com troca automática; técnica combinada na Troca manual; ação nova `Troca` com recarga.

## 13b. Escopo pós-MVP: co-op online (decisão do usuário, 2026-11-13)

**Decisão.** O jogo terá co-op online de **1 a 4 jogadores**, entrando **depois do
MVP solo**. O MVP e os pilares P1 a P5 **não mudam**. Regras já decididas:

- A dificuldade **escala com o número de jogadores**; com 4 é o máximo.
- Cada jogador escolhe **uma das 6 Doutrinas**: 6 Iniciados, um por Doutrina, com
  o nome escolhido pelo jogador. Sem personagens novos no cânone.

**Perguntas abertas** (nenhuma decidida; ficam para o GDD do Co-op online):

1. Duas pessoas podem escolher a **mesma Doutrina** na mesma run?
2. **Selo/Fluxo**, **bênçãos** e **recompensas** de porta: por jogador ou
   compartilhados? E as **Fragmentos**: saldo por jogador ou do grupo?
3. **Quem escolhe a porta**, e o que acontece quando os jogadores discordam?
4. **Revive**: existe? A run termina quando todos morrem, ou quando o primeiro
   morre?
5. **Câmera** com até 4 alvos: segue o grupo, divide a tela, ou limita a
   distância entre os jogadores?
6. **Seed e RNG**: uma seed compartilhada ou um fluxo por jogador? O "mesmo
   resultado dado o mesmo estado" do RNG precisa valer entre máquinas.
7. A **bênção modal** (que pausa o jogo) e a **pausa** em geral: o que significam
   online.
8. **Netcode**: modelo (host autoritativo ou outro), latência tolerada e
   desconexão. Hoje não há sistema para isso no índice.

**Conflitos com o texto anterior (resolvidos em 2026-11-14, com autorização do
usuário repassada pela aba de Produção).**

- O anti-pilar da seção 3 ("Não é online... single-player") foi reescrito: sem
  serviço vivo, sem ranking obrigatório, sem pay-to-win; a run solo é a
  experiência completa e o co-op online é opcional e pós-MVP.
- A frase sobre offline e determinismo foi reescrita: o MVP e a run solo seguem
  offline, e o determinismo volta como requisito do co-op.
- **P4 (Ritual, não pressão)** e o Campus como hub: o co-op precisa de lobby; não
  há conflito de pilar, mas há trabalho de design (Menus e Campus).
- Os pilares **P1, P2, P3 e P5** não conflitam em princípio. P2 ("a Beira cobra")
  e P1 (bênção como filosofia) dependem das respostas 2 e 3 acima.

Ganchos nos 22 GDDs aprovados: [co-op-ganchos.md](co-op-ganchos.md). Entrada no
índice: sistema 36, Alpha, Not Started.

## 14. Fontes consultadas (somente leitura)

- `Khaeros/docs/baseline.md` §1–3, §54–57
- `Khaeros/CLAUDE.md` (estado atual, regras de governança)
- `Khaeros/packages/combat-rules/src/arenaContent.ts`, `traditions.ts`
- `Khaeros/docs/KHAEROS_COMPILADO_MESTRE_001-017.md` §2–12 (cosmologia, Lore Freeze)
- `Khaeros/docs/GDD_Expedicoes_Beira.md` §1, §3–4
- `Khaeros/docs/GDD_Biblia_Integracao_Gameplay_Lore.md` §1–4
- `Khaeros/docs/GDD_CombatBible_CoreLoop_Tradicoes.md` (índice, §1.3)
- `Khaeros/docs/NARRATIVE_Mestres_Nomeados_Piloto.md` §0, `..._Expansao_Lamina_Ressonancia.md` §3
- `Khaeros/docs/ROMANCE_VOL_2.md` §2–3, `ROMANCE_VOL_3.md` (índice), `content/ebook/` (Mestres citados)
- `Khaeros/eco-das-brasas/art-in/manifest.json` + as 43 imagens
