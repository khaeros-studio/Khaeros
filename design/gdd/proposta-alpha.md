# Proposta: um alvo único "Alpha" para o índice de sistemas

> **Status:** PROPOSTA (2026-11-22). Nada no `systems-index.md` nem em GDD
> aprovado foi alterado. O usuário aprova antes de qualquer edição no índice.
> **Origem:** pedido da aba de Produção (direção nova do usuário: Alpha jogável de
> qualidade final, rumo à Steam) e skill `khaeros-padrao-alpha`.
> **Como foi feito:** 3 subagentes em paralelo (inventário do código contra os GDDs;
> avaliação dos sistemas 1–19; avaliação dos sistemas 20–38 e dos ausentes), só
> leitura. O jogo **não foi executado** e os testes **não rodaram**: tudo o que é
> visual ou de sensação está como hipótese até haver captura.

## 1. Resumo

- As faixas MVP / Vertical Slice / Alpha viram **um alvo, o Alpha**, com 4 marcos
  internos: **A0 Fundação**, **A1 Uma região completa e polida**, **A2 Conteúdo
  do Alpha**, **A3 Polimento e prontidão para Steam**.
- Dos 38 sistemas: **36 entram no Alpha**; **Co-op online (#36) e Netcode (#37)
  ficam depois**, mantendo no Alpha só os ganchos baratos (RNG por fluxos, hash do
  catálogo, `co-op-ganchos.md`).
- **11 sistemas novos** propostos (seção 5), pedidos pelo padrão anti-superficialidade.
- **17 sistemas marcados como superficiais hoje** (seção 4; a lista da seção 6 destaca os principais), com o sintoma.

## 2. Diagnóstico confirmado pela leitura do código

O ponto mais importante desta proposta não é de escopo, é de arquitetura:

1. **O jogo que roda não usa os módulos que seguem os GDDs.** `src/app/main.gd`
   monta a fatia antiga `GameSession` (`src/gameplay/game_session.gd`, ~2.700
   linhas num arquivo) e lê `data/integration/gameplay.json`, não o catálogo
   `.tres`. Em `src/app/adaptadores_da_fatia.gd` os módulos do passo, menos
   combate e movimento, são `PassoVazio`. IA, Chefes, Bênçãos, Maldições, Câmaras,
   Portas, Status, Selo e Vínculo existem em `src/gameplay/*`, com testes
   unitários, **e estão desligados do jogo**. Telemetria, HUD do módulo e Áudio
   entram como consumidores nulos.
2. **Muito conteúdo novo nasceu fora dos GDDs e fora dos dados:** os 9 reinos (45
   salas), 9 chefes jogáveis, 36 espécies de fauna, Ultimate do Selo, quests,
   Codex/bestiário, urnas/altar/monólito, intros de chefe, minimapa. Quase tudo em
   constantes GDScript (`catalogo_mapas_bosses.gd` ~1.800 linhas,
   `catalogo_campanha.gd`, `bioma_fauna.gd`, `codex_historia.gd` ~650 linhas de
   texto). Isso viola "valores em dados" e "texto localizável".
3. **Divergências com GDD aprovado:** Selo (GDD: círculo que desacelera; código:
   ultimate de projéteis); Bênçãos (GDD: 18 Tradições com filosofia; jogo: 15
   bônus de atributo, os 18 `.tres` sem uso); Telégrafos (Vulto Mudo com preparo
   0,34 s, abaixo do mínimo de 0,4 s do GDD); Oficina (GDD total 380 e
   "Canalização do Selo"; código total 390 e "Selo Amplificado", valores no código);
   Run e regiões (GDD: Limiar + Veio Instável; código: 9 reinos).
4. **O meta não é salvo:** o perfil usado é `PerfilNulo`; Oficina, quests e Codex
   não vão para o disco.

**Consequência para o plano:** sem migrar a fatia para os módulos, todo conteúdo
novo continua nascendo no monólito e terá de ser refeito — o oposto de "nada
descartável" (Padrão Alpha §1). Por isso o A0 abaixo é de fundação, não de conteúdo.

## 3. Marcos internos

| Marco | Objetivo | Pronto quando (evidência) |
|---|---|---|
| **A0 Fundação** | O jogo real roda sobre os módulos dos GDDs, com dados em `.tres`, meta salvo e divergências resolvidas | `main.gd` chama Combate, IA, Bênçãos, Câmaras, Portas, Status, Selo, Maldições e Vínculo; busca por dicionários de definição em `src/gameplay/` dá zero; o validador do catálogo passa com todo o conteúdo; save e load preservam todo o meta; as 4 divergências da seção 2 têm decisão escrita |
| **A1 Uma região completa e polida** | O Limiar (ou a região escolhida) do Campus ao chefe, com a qualidade definitiva | Run completa Campus → chefe → Campus com captura; atmosfera com camadas, luz e partículas; música e ambiência da região; ≥ 2 padrões por inimigo; ondas por orçamento; 18 Tradições ativas; playtest com veredito |
| **A2 Conteúdo do Alpha** | Todas as Doutrinas, as regiões e chefes do escopo decidido, eventos e segredos | 6 Doutrinas jogáveis com TTK do chefe em ±15%; cada região com identidade própria (regra, fauna, paleta, música); ≥ 3 tipos de evento por região; telemetria de escolha |
| **A3 Polimento e Steam** | Opções, acessibilidade, desempenho, builds | Matriz de resoluções e opções gráficas testada; perfil em máquina modesta dentro do orçamento; export reproduzível e checklist de instalação limpa |

## 4. Os 38 sistemas no alvo Alpha

Legenda dos pilares: **S** sensação de jogo · **P** profundidade · **I** identidade ·
**R** rejogabilidade · **T** qualidade técnica. "Sup." = superficial hoje.

| # | Sistema | Faixa atual | O que precisa existir no Alpha | Pilar | Evidência de conclusão | Sup. | Marco |
|---|---|---|---|---|---|---|---|
| 1 | Conteúdo orientado a dados | MVP | Todo inimigo, chefe, reino, bênção, quest e texto sai de dados validados | T | Zero definição de conteúdo em `.gd`; validador passa com todo o Alpha | **Sim**: definições no código | A0 |
| 2 | Modificadores e atributos | MVP | Bênçãos, elites, status e Oficina mudam números só por aqui | P, T | Bênção e melhoria aparecem como `Fonte` no portador (teste de integração) | **Sim**: variáveis soltas na fatia | A0 |
| 3 | RNG com seed | MVP | Todos os sorteios da run (inclusive a árvore de reinos) por fluxos | R, T | Mesma seed + mesmas escolhas = mesma run no jogo real | Parcial | A0 |
| 4 | Input e controle | MVP | Remapeamento completo, gamepad, buffer, no jogo real | S, T | Run inteira só no gamepad (captura) | Não | A0 |
| 5 | Cena 3/4 e câmera | MVP | 11 camadas, y-sort, impulsos com escala de acessibilidade | S, I | Testes da cena + captura com tremor reduzido | Não verificado | A0 |
| 6 | Pipeline visual | MVP | LUT por região, telégrafo SDF, névoa, primeiro plano | I, S | Uma captura por região com grading e camadas | Hipótese de sim | A1 |
| 7 | Movimento e esquiva | MVP | Módulo `Movimento` no lugar do `movement.gd` da fatia | S | Testes + playtest | Não | A0 |
| 8 | Combate núcleo | MVP | Módulo `Combate` ligado; hitstop, "Quebrou!", parede no jogo real | S | Captura de hitstop e "Quebrou!" | Duplicado | A0 |
| 9 | Armas das Doutrinas | MVP | 6 armas (falta Transmutação) com identidade e paridade | P, I | Planilha de TTK; uma build por arma vence o 1º chefe | Transmutação ausente | A2 |
| 10 | Selo e Fluxo | MVP | **Decidir** entre o Selo do GDD e a Ultimate Q | P | GDD e código batem | **Sim, divergente** | A0 |
| 11 | Efeitos de status | MVP | Sangramento, Queimadura e Abalo ativos no jogo | P | Bênção aplica status visível (teste de integração) | **Sim**: ausente no jogo | A1 |
| 12 | Maldições | MVP | 3 espécies + Soberano com kit, técnica e pacto | I, P | Run de Pactos com 2 aliados distintos (captura) | **Sim**: aliado é um orbe genérico | A1 |
| 13 | Telégrafos | MVP | Preparo ≥ 0,4 s, forma = acerto, em todo inimigo e chefe | S | Validador recusa preparo < 0,4 s | **Sim**: viola o GDD | A0 |
| 14 | IA de inimigos e elites | MVP | ≥ 2 padrões por espécie; elites com modificador próprio | P, R | Matriz de encontros; cada espécie com 2+ padrões | **Sim**: 1 padrão por espécie, várias só mudam números | A1–A2 |
| 15 | Chefes | MVP | Chefes do escopo decidido, com padrões próprios e fases | S, I | Cada chefe vencido por 3 armas em playtest | **Sim**: pool comum de 8 padrões para todos | A1/A2 |
| 16 | Câmaras e ondas | MVP | Ondas por orçamento e profundidade | R | Duas seeds dão composições diferentes | **Sim**: ondas fixas | A1 |
| 17 | Portas e recompensas | MVP | Portas mostram a recompensa; Altar e Santuário com risco | P, R | Telemetria de escolha não trivial | Não avaliado | A1 |
| 18 | Run e regiões | MVP | **Escopo de regiões decidido** (seção 7) | R, I | Run completa com captura e resumo | **Escopo divergente** | A1 → A2 |
| 19 | Bênçãos (Tradições) | MVP | As 18 Tradições no jogo no lugar dos bônus de atributo | P, I | Cada Tradição muda o modo de jogar (teste de build) | **Sim**: bônus genéricos | A1 |
| 20 | Mestres ofertantes | VS | Retrato na carta, afinidade, falas por marco, em dados | I, R | Fala ao abrir a oferta (captura); afinidade salva | **Sim**: falas fixas em ciclo | A1 |
| 21 | Economia de Fragmentos | MVP | Todas as fontes em `economy_rates` (inclusive urnas) | P | Fontes e gastos batem com a F3 | Não (urnas fora do GDD) | A0 |
| 22 | Oficina de Reforja | VS | GDD e código reconciliados; valores em dados; salva | P, R | Compra, reset e save/load testados; custo total igual ao GDD | **Sim**: diverge, não salva | A0 |
| 23 | Desbloqueio de armas | Alpha | Desbloqueio por marcos, não por grind | R | Curva em dados; teste de save | Sem GDD nem código | A2 |
| 24 | Rito de Iniciação | VS | Mínimo: nome e Doutrina inicial (prólogo já existe) | I | Perfil novo até a 1ª run (captura) | Só o prólogo | A1 |
| 25 | Campus (hub) | VS | Dressing, luz e densidade do Art Bible §6.4 | I, R | Captura com densidade "alta"; 4 zonas funcionando | **Sim**: zonas são pontos sem dressing | A1 |
| 26 | Diálogo e lore | VS | Um sistema de dados único para falas, Codex e bestiário | I | Zero texto narrativo em `.gd` | **Sim**: ~650 linhas no código | A1 |
| 27 | Save e perfil | MVP | Ampliado para Oficina, quests, Codex, Mestres e desbloqueios | T | Teste de ida e volta por seção; recuperação de corrompido | **Sim**: o jogo usa `PerfilNulo` | A0 |
| 28 | HUD | MVP | Módulo de HUD ligado ao jogo | S, T | Captura por estado | Não avaliado | A1 |
| 29 | Tela de bênção e carta | MVP | Raridade visível e impacto de obtenção | P, I | Captura e teste de foco | Não avaliado | A1 |
| 30 | Menus | VS | Título, continuar, opções, créditos | T | Fluxo completo com captura | Improvisado em `main.gd` | A1 |
| 31 | Feedback de combate | MVP | Módulo ligado; hitstop, tremor, números | S | Captura + playtest | Não avaliado | A1 |
| 32 | Áudio | VS | SFX completo + música por região + mix por barramento | S, I | Cada região com faixa própria | **Sim**: 13 SFX, nenhuma música | A1 |
| 33 | Acessibilidade e opções | VS | As 12 opções do Art Bible §7.9 | T | Matriz de opções testada | Parcial | A3 |
| 34 | Localização | VS | Só PT-BR no Alpha, mas toda string em chave | T | Nenhuma string de jogador no código | **Sim**: strings no código | A0 |
| 35 | Telemetria local | MVP | Módulo ligado ao jogo | R, T | Linhas por câmara na run real | Desligado | A0 |
| 36 | Co-op online | Alpha | **Pós-Alpha.** No Alpha: só os ganchos | R | — | — | Pós-A3 |
| 37 | Netcode | Alpha | **Pós-Alpha** | T | — | Sem código | Pós-A3 |
| 38 | Vínculo e pactos | MVP | Módulo ligado; encontro de pacto no jogo | P, I | Run de Pactos com encontro (captura) | Desligado | A1 |

**Por que Co-op e Netcode ficam depois:** a run solo é a experiência completa
(`game-concept.md` §3); são duas entregas XL sem código, que disputariam o A0; o
netcode exige determinismo, e hoje o meta altera o catálogo em tempo de execução.

## 5. Sistemas ausentes que o padrão exige

Numeração provisória a partir de 39. APIs `Light2D`, `PointLight2D`,
`CanvasModulate`, `GPUParticles2D` e `AudioStreamInteractive`: **NOT SOURCEABLE**
— não estão em `docs/engine-reference/godot/modules/` (rendering.md, audio.md).
Verificar antes do GDD. O parallax é manual por ADR-0007.

| # | Sistema | Categoria | Por que o padrão exige | Pilar | Evidência | Marco | Depende de | Tam. |
|---|---|---|---|---|---|---|---|---|
| 39 | Atmosfera de ambiente (luz 2D, névoa, partículas, primeiro plano) | Presentation | Hoje não há nenhum nó de luz ou partícula; a "luz" são círculos desenhados | S, I | Captura por região com as camadas de névoa e primeiro plano; perfil no orçamento | A1 | 5, 6 | L |
| 40 | Dressing e narrativa ambiental | Level | "Chão com objetos soltos"; densidade do Art Bible §6.4 | I | Checklist do §6.4 por tipo de sala; revisão do narrative-director | A1 | 39, 16 | L |
| 41 | Variedade de encontros (modificadores de sala, elites temáticas, composições) | Gameplay | Ondas fixas e inimigos que só mudam números | R, P | N composições por região; sem repetição em 2 runs | A1 | 14, 16 | M |
| 42 | Identidade por região (regra própria, fauna, paleta) | Content | Hoje só os 5 chefes novos têm mecânica de arena; os "ambientes ativos" do Codex são texto | I | Uma regra mecânica por região; captura comparativa | A1/A2 | 39, 32, 18 | L |
| 43 | Música adaptativa e ambiência | Audio | Zero música e zero ambiência | S, I | Faixa por região + camada de combate, sem corte na transição | A1 | 32 | M |
| 44 | Impacto de recompensa (raridade visível, obtenção) | Presentation | "Recompensa sem impacto" | S | Raridade legível a distância (playtest); VFX e som de obtenção | A1 | 29, 31 | S |
| 45 | Eventos e segredos (salas especiais, escolhas com risco) | Gameplay | Zero segredos; só 7 tipos fixos de sala | R, P | ≥ 3 tipos de evento por região; telemetria de escolha | A2 | 17, 3, 26 | M |
| 46 | Narrativa por run (Codex, bestiário, descobertas) | Narrative | Existe no código sem GDD nem persistência | I, R | Descobertas persistem; textos em dados | A2 | 26, 27 | M |
| 47 | Quests e objetivos | Progression | 11 quests fixas no código, sem GDD nem save | R | GDD + save + teste | A2 | 27 | S |
| 48 | Opções gráficas, resolução e desempenho | Meta | Preparação para Steam (Padrão §6) | T | Matriz de resoluções e janela; perfil em máquina modesta | A3 | 30 | M |
| 49 | Gestão de builds e QA de instalação | Tooling | Preparação para Steam | T | Export reproduzível; checklist de instalação limpa | A3 | — | S |

**Itens já implementados sem GDD** (ficam NOT ASSESSED para o gate até ganharem
a linha de Pilar e Evidência): Árvore dos 9 reinos, os 9 chefes novos, fauna de 36
espécies, Ultimate do Selo, quests, Codex/bestiário, urnas/altar/monólito, intros
de chefe, minimapa, teto de dano, máscara de navegação por reino. Os sistemas 42,
46 e 47 cobrem parte deles; os chefes entram em #15 e a ultimate na decisão do #10.

## 6. Superficiais hoje

- **Confirmado pela leitura:** Bênçãos (#19, bônus genéricos), Status (#11,
  ausente no jogo), Câmaras (#16, ondas fixas), Telégrafos (#13, abaixo do
  mínimo), Selo (#10, divergente), Dados (#1, no código), IA (#14, 1 padrão por
  espécie), Chefes (#15, pool comum), Maldições (#12, orbe genérico), Oficina
  (#22, não salva), Save (#27, `PerfilNulo`), Mestres (#20), Campus (#25), Diálogo
  (#26), Áudio (#32, sem música).
- **Hipótese (precisa de captura):** cenário plano por sala (#6; todas as salas de
  um reino repetem o mesmo fundo), 9 reinos com pouca identidade e poucos encontros
  em cada um.

## 7. Decisões do usuário (2026-11-22)

A decisão 2 veio direto do usuário nesta aba; as demais foram repassadas pela aba
de Produção em 2026-11-22.

1. ✅ **Alpha único com A0–A3:** aprovado.
2. ✅ **A0 = migrar a fatia para os módulos** antes de qualquer conteúdo novo. O
   jogo real passa a rodar sobre os módulos dos GDDs; conteúdo novo fica parado até
   o A0 fechar.
3. ✅ **Escopo = os 9 reinos já implementados.** Cada reino ganha GDD próprio,
   revisão do CD e checagem do Lore Freeze. Os nomes sem cânone serão trocados por
   nomes canônicos: a aba de Arte troca nos assets, a aba de Design nos GDDs.
   **Esclarecido pelo usuário nesta aba (2026-11-22):** os 9 ficam no Alpha; os 7
   reinos sem cânone, seus chefes e a fauna **não** viram Future Lore — ganham nomes
   novos [PROPOSTA] revisados pelo diretor criativo (`design/narrative/proposta-nomes-9-reinos.md`),
   que o usuário registra no repo Khaeros.
4. ✅ **Selo com os dois papéis:** o círculo do GDD e a Ultimate Q do código. Os
   papéis, a interação e o custo de cada um ficam na seção 9.
5. ✅ **Oficina delegada à aba de Design:** decisão e justificativa na seção 9.
6. ✅ **Co-op e Netcode depois do Alpha:** aprovado.
7. ✅ **Sistemas novos 39–49:** aprovados.

## 8. O que não foi avaliado

- O jogo não foi executado e os testes não rodaram: sensação, leitura visual e
  animações ficam como hipótese.
- HUD (#28), Tela de bênção (#29), Feedback (#31), Telemetria (#35) e Portas (#17)
  foram vistos só pelo índice e pelo estado de ligação, não pelo código em detalhe.
- Balanceamento: **NOT ASSESSED**, exceto a divergência de custo da Oficina.
- Coerência dos 9 reinos e 10 chefes com o Lore Freeze: não verificada no cânone.
- Há mudanças não commitadas em `src/` de outra ferramenta; o inventário as leu,
  mas elas podem mudar.

## 9. Selo com dois papéis, Oficina e 9 reinos (2026-11-22)

### 9.1 Os dois Selos

> **Atualizado em 2026-11-24:** valores vigentes estão em `selo-e-fluxo.md` — `carga_por_selo` = **15** (n = 7, não 12,5); a arma dos Pactos é o **Laço dos Pactos** (a Besta saiu em 2026-11-23), com T_ult de 29,2 s em 1 alvo. Os exemplos abaixo são o registro da proposta original.

Fato do código: hoje a Ultimate **substitui** o círculo — com Fluxo ≥ 100 o botão
do Selo zera a barra e dispara a Ultimate (`game_session.gd:448-452`), e o Fluxo do
código não segue o GDD (começa em 0, ganha 8/14 por acerto com combo, fontes extras).

| | **Círculo** (GDD aprovado) | **Ultimate** (do código) |
|---|---|---|
| Verbo | Controle de zona: prende e desgasta o grupo | Explosão de dano e Domínio de 4,5 s |
| Recurso | Fluxo, custo 40, recarga 0,5 s; F1–F5 do Selo sem mudança | **Carga do Selo** própria, 0–100, gasta inteira |
| Como enche | Acertos de arma e regeneração (F1) | **Só plantando círculos:** +`carga_por_selo` (12,5, faixa 10–20) por Selo plantado |
| Escala com | `dano_selo` e Fluxo Profundo | M da arma |
| Botão | `selo` | `selo_supremo` (novo) |

- **Interação:** o círculo carrega a Ultimate, nunca o contrário (a Ultimate não gera
  Fluxo; o círculo não gera carga por dano), sem laço positivo. Não saem no mesmo
  passo (a Ultimate tem prioridade); durante o Domínio, plantar círculos continua
  valendo. A lentidão do círculo segura o grupo no raio da Ultimate; o dano não se
  multiplica. A carga passa entre câmaras e começa em 0 na run.
- **Ritmo (F8 proposta):** `T_ult = (U_max / c) × T_selo + t_dom`. Com c = 12,5:
  Lâmina 1 alvo ≈ 24,5 s, Ressonância ≈ 18,5 s, Besta ≈ 20,5 s, só regeneração ≈ 89 s.
  Meta de playtest: mediana de 15–30 s.
- **Nenhum fica inútil:** sem círculos não há Ultimate; o círculo ainda vale ~5–20%
  do dano (meta da F5); a Ultimate não disputa o Fluxo.
- **Pilar(es): Profundidade, Sensação de jogo — Evidência de conclusão:** testes
  gdUnit da F8 e da exclusão no mesmo passo; captura do círculo + Ultimate; mediana
  de T_ult entre 15 e 30 s em playtest; f_selo dentro da meta.
- ✅ **Botão decidido pelo usuário (2026-11-22): `selo` (círculo) no Q e `selo_supremo` (Ultimate) no F.** Gamepad: B no círculo e LB na Ultimate, como recomendado. Registro anterior: hoje `selo` = Q (F) / B (LB).
  Recomendado: separar `selo` em Q / B e `selo_supremo` em F / LB (o círculo, usado
  a cada 2–3 s, fica na tecla melhor). Alternativas: Ultimate no Q; segurar Q (atrasa
  o círculo e contraria Input R6).

### 9.2 Oficina (decidida pela aba de Design, por delegação)

**Uma só melhoria de Selo, a canônica Fluxo Profundo: 3 níveis, +20% de `dano_selo`
por nível, custos 10/15/20 (45), aplicada ao círculo. Saem a Canalização do Selo
(GDD) e o Selo Amplificado (código).** Justificativa: o cânone tem exatamente uma
melhoria de Selo, de dano (`Khaeros/packages/combat-rules/src/arenaContent.ts:203-210`),
a F5 do Selo já mede o círculo com ela, e a Ultimate escala pela arma.

- O "Selo Amplificado" do código **não mexe no Selo**: é bônus de alcance da arma
  (`oficina_de_reforja.gd:147` → `oficina_reach_mult`). Fica para uma história de
  código renomear ou remover.
- ~~Total da Oficina no GDD: 380 − 70 + 45 = 355.~~ **Atualizado (2026-11-22):** o usuário aprovou as 6 melhorias canônicas; Fluxo Profundo fica com os custos do cânone 6/12/20 (38) e a Oficina inteira soma **350** em 17 níveis (`oficina-de-reforja.md` F1/F4).
- **Divergência à parte (decisão do usuário):** o cânone tem 6 melhorias (vigor,
  ímpeto, fluxo, fôlego, juramento, recusa; total 350); o GDD e o código têm 5
  (sem Juramento nem Recusa, com Passada Firme). O índice e o AC-32 do Modificadores
  já cobram "6 melhorias, 17 níveis".

### 9.3 Os 9 reinos

| Ordem | Nome no código | Cânone | Chefe no código | Mecânica de arena no código |
|---|---|---|---|---|
| 0 | O Limiar da Beira | Existe | Soberano do Limiar (cânone: Anomalia Maior) | nenhuma |
| 1 | Colina das Raízes Profundas | Sem — [PROPOSTA] Floresta dos Sussurros | Devorador da Coroa de Espinhos | sensor de raízes, pulso de esporos |
| 2 | Veio Instável | Existe | Guardião do Rito (kit diverge do cânone) | nenhuma |
| 3 | Fosso das Cinzas | Sem — [PROPOSTA] Zona de Beira da Fornalha Morta | Colosso de Cinza | nenhuma |
| 4 | Costa Abissal | Sem — o cânone não tem mar: decisão do CD | Leviatã da Maré Morta | maré, correnteza |
| 5 | Escarpas da Copa Quebrada | Sem — [PROPOSTA] Cidade-Bastião caída | Vigia da Coroa Partida | ondas sísmicas, beirada letal |
| 6 | Santuário Partido | Sem como região (o cânone tem Santuário Esquecido como câmara) | Arconte da Fenda | nenhuma |
| 7 | Fendas Cinzentas | Sem — [PROPOSTA] Terras Cicatrizadas | Tirano Quebra-Grilhões | correntes que lentificam |
| 8 | Terras Baldias Subterrâneas | Sem — [PROPOSTA] Beira Profunda / Enclaves | Pesadelo das Fendas Subterrâneas | escavação, tremor |

Grafo 0→{1,2}→3→{4,5}→6→7→8; 5 camadas por reino a partir de 7 modelos de sala;
uma run passa por 7 reinos (35 salas) — confirmar. Fonte: `arvore_dos_reinos.gd`,
`bioma_fauna.gd`, `catalogo_mapas_bosses.gd`.

**Para o CD (Lore Freeze):** Soberano × Anomalia Maior no Limiar ("Soberano" não
existe no repo do cânone); Espreitador da Fenda × "Espreitador da Névoa"; kit do
Guardião do Rito; vocabulário de realeza e império (Soberano, Tirano, Coroa, "Rei
Sem Povo"); nomes com "Selo" que podem resolver o Inviolável VII; "Luz Sagrada" e
Serafim; "Altar Primordial" e "Vazio"; mar e Leviatã; ranks D–Cataclísmico × Graus;
~30 das 36 espécies sem cânone (criaturas canônicas não usadas: Eco do Veio,
Anomalia do Veio, Estilhaço Vivo, Golem de Raízes); a Cidade da Cratera nunca aparece.

**GDD por reino** em `design/levels/reino-<id>.md`, pelo Padrão Alpha: identidade e
regra mecânica própria; fauna e encontros (3 comuns + 1 guarda, ≥ 2 padrões cada,
ondas por orçamento); chefe (4 padrões próprios, telégrafo ≥ 0,4 s, Fase 2, arena);
atmosfera e camadas; música e ambiência; eventos e segredos (≥ 3); layout e pacing;
narrativa ambiental com Lore Freeze; dados (`RegionDef`); critérios de aceitação; e a
linha `Pilar(es): Identidade, Rejogabilidade — Evidência de conclusão: captura por
camada + playtest com veredito + revisão do CD + Lore Freeze OK`. Ordem: **A1** reino
0 (L, fixa o modelo); **A2** Veio, Fosso, Santuário (M, precisam de regra própria),
depois Colina, Costa, Escarpas, Fendas, Terras Baldias (S/M).

As mudanças nos GDDs aprovados estão em [tarefas-alpha-gdds.md](tarefas-alpha-gdds.md),
para aprovação antes de qualquer edição.
