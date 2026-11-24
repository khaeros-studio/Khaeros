# Systems Index: Khaeros

> **Status**: Approved (enumeração, dependências e prioridades aprovadas pelo CD em 2026-11-05)
> **Reclassificado para alvo único Alpha em 2026-11-22** (`proposta-alpha.md`; decisões do usuário de 2026-11-22: alvo único Alpha com marcos A0–A3; A0 = migrar a fatia `GameSession` para os módulos dos GDDs antes de qualquer conteúdo novo; escopo = os 9 reinos já implementados, cada um com GDD próprio; Selo com dois papéis; Co-op e Netcode depois do Alpha; sistemas novos 39–49 aprovados)
> **Created**: 2026-11-05
> **Last Updated**: 2026-11-24 (lote Alpha executado: emendas Alpha em 24 GDDs aprovados com as 50 tarefas; Pactos usa o Laço dos Pactos, chicote do cânone; Selo com dois papéis, carga_por_selo 15; Oficina com as 6 melhorias canônicas, 350; 9 GDDs de reino Designed em design/levels/reino-*.md com fauna exclusiva; revisão final aplicada, decisões em production/session-state/decisoes-revisao-final.md); 2026-11-22 (reclassificação para o alvo Alpha; 11 sistemas novos 39–49; antes, 2026-11-18: Alpha iniciada: GDDs 36 Co-op online e 37 Netcode e sincronização criados em estado Designed + recursos iniciais da 2ª Região Veio Instável e Guardião do Rito; antes: Vertical Slice iniciada: GDDs 20 Mestres ofertantes, 22 Oficina de Reforja e 25 Campus (hub) criados em estado Designed; antes: 26/26 GDDs do MVP Approved e consolidados sem pendências provisórias; 7 pendências de QA de 2026-11-16 resolvidas; Next Steps do MVP concluídos; antes, 2026-11-16: lote Pactos aprovado pelo usuário — Vínculo e pactos, Save e perfil, Maldições, Chefes e emendas nos 20 GDDs do MVP; antes, 2026-11-15: Chefes e Maldições Approved; antes, 2026-11-11: Telemetria local Approved (22/22 MVP original))
> **Source Concept**: design/gdd/game-concept.md (v1.0)
> **Art Bible**: design/art/art-bible.md (aprovado)
> **Padrão de qualidade**: `.claude/skills/khaeros-padrao-alpha/SKILL.md` — todo sistema declara `Pilar(es)` e `Evidência de conclusão`; sem isso fica NOT ASSESSED
> **Revisões de diretor**: TD-SYSTEM-BOUNDARY, PR-SCOPE e CD-SYSTEMS puladas — modo lean (`modes.rigor: standard`)

---

## Overview

Khaeros é um roguelike de ação sala-a-sala em câmera 3/4 (referência de gênero:
Hades II), no universo canônico do repo Khaeros. O loop que o MVP precisa provar
é o canônico do modo de ação: **câmara → bênção → porta** (baseline §54.2), com
**Restart Rate ≥ 40%** como métrica-chave. Os sistemas se organizam em torno de
cinco pilares: P1 *Toda bênção é uma filosofia*, P2 *A Beira cobra*, P3 *Reflexo
que se lê*, P4 *Ritual, não pressão*, P5 *O mundo não se explica de uma vez*.

**Fundação e núcleo.** Todo valor de jogo vive em **dados** (Resources `.tres`),
nunca no código. Um sistema de **modificadores** é o encanamento comum por onde
bênçãos, melhorias da Oficina e efeitos de status alteram atributos; sem ele cada
bênção vira código especial. O **RNG com seed** torna cada run reproduzível
(bugs, playtests, um futuro "seed do dia"), sem trazer de volta o servidor do
modo web. **Input**, **cena 3/4** e **pipeline visual** dão a base que o Art
Bible exige: 11 camadas de render (9 de arte), y-sort, grading regional por shader, telégrafo em SDF.

**Combate (P3).** **Movimento e esquiva** (invulnerabilidade, cargas,
cancelamento) e o **combate núcleo** (hitbox, dano, Vida, hitstop, empurrão,
cambaleio, "Quebrou!", impacto na parede — tudo herdado do baseline §55) são o
coração do jogo e o maior gargalo. Sobre eles ficam as **armas das 6
Doutrinas** (MVP: Lâmina, Ressonância e Pactos, com as **Maldições** como aliados), o **Selo** com seu recurso **Fluxo**, os
**status**, os **telégrafos** no chão e a **IA** de Ecos e Anomalias, com elites.

**A run (P2).** **Câmaras e ondas** fecham a porta e soltam inimigos;
**portas e recompensas** mostram o que vem a seguir (bênção, Fragmentos, cura,
Altar de Provação, Santuário Esquecido); a **run** encadeia Limiar da Beira →
Veio Instável. As **bênçãos** são as 18 Tradições canônicas (P1), oferecidas
pelos **Mestres** de cada Doutrina. A **economia de Fragmentos de Eco** liga a
run à meta.

**Meta e Campus (P4).** **Oficina de Reforja** (as 6 melhorias canônicas; ver tarefas-alpha-gdds.md sobre a divergência GDD × cânone),
**desbloqueio de armas**, **Rito de Iniciação** (nome, aparência, Doutrina
jurada) e o **Campus** como hub dão o ritual de voltar, melhorar e descer de
novo. **Diálogo e lore** entregam falas curtas e fragmentos dentro da Lore
Freeze (P5).

**Apresentação e polimento.** HUD, componente de carta (bênção, arma, Oficina),
menus, feedback de combate (VFX), áudio, acessibilidade (as 12 opções do Art
Bible §7.9), localização e **telemetria local** (Restart Rate, mortes,
escolhas).

**Fora do escopo:** ranking online, servidor e Zero-Trust; Benfeitores e
monetização; bênçãos duplas; aspectos de arma; Beira Profunda e Cidade da Cratera
(congeladas no cânone). A ferramenta de recorte de arte é ferramental, não
sistema de jogo (Art Bible §8.8).

> **Nota de 2026-11-22:** o texto acima descreve a visão de 2026-11-05. A run do
> Alpha passa a ser a dos **9 reinos** (ver "Escopo de conteúdo por nível"), o
> Selo tem dois papéis e o Co-op online fica depois do Alpha.

---

## Systems Enumeration

Priority = marco do alvo Alpha (`proposta-alpha.md` §4–§5). Pilares: **S** sensação
de jogo · **P** profundidade · **I** identidade · **R** rejogabilidade · **T**
qualidade técnica. "**superficial hoje**" = marcado pela proposta (§4, coluna Sup.).
Status não foi alterado pela reclassificação.

| # | System Name | Category | Priority | Status | Design Doc | Depends On | Pilar / Evidência |
|---|-------------|----------|----------|--------|------------|------------|-------------------|
| 1 | Conteúdo orientado a dados (inferred) | Core | A0 | Approved (emenda Pactos, 2026-11-16) | [conteudo-orientado-a-dados.md](conteudo-orientado-a-dados.md) | — | T — zero definição de conteúdo em `.gd`; validador passa com todo o Alpha. **superficial hoje** |
| 2 | Modificadores e atributos (inferred) | Core | A0 | Approved (emenda Pactos, 2026-11-16) | [modificadores-e-atributos.md](modificadores-e-atributos.md) | Conteúdo orientado a dados | P, T — bênção e melhoria aparecem como `Fonte` no portador (integração). **superficial hoje** |
| 3 | RNG com seed (inferred) | Core | A0 | Approved (emenda Pactos, 2026-11-16) | [rng-com-seed.md](rng-com-seed.md) | Conteúdo orientado a dados (suave) | R, T — mesma seed + mesmas escolhas = mesma run no jogo real, inclusive a árvore de reinos (parcial hoje) |
| 4 | Input e controle (inferred) | Core | A0 | Approved (emenda Pactos, 2026-11-16) | [input-e-controle.md](input-e-controle.md) | Conteúdo orientado a dados (suave), Cena 3/4 e câmera (forte, mira do mouse) | S, T — run inteira só no gamepad (captura) |
| 5 | Cena 3/4 e câmera | Core | A0 | Approved | [cena-3-4-e-camera.md](cena-3-4-e-camera.md) | Conteúdo orientado a dados (suave), Input e controle (suave, lookahead; ciclo por contrato) | S, I — testes da cena + captura com tremor reduzido (não verificado) |
| 6 | Pipeline visual | Core | A1 | Approved (emenda Pactos, 2026-11-16) | [pipeline-visual.md](pipeline-visual.md) | Cena 3/4 e câmera, Conteúdo orientado a dados, Combate núcleo (suave, por contrato), Movimento e esquiva (suave), Run e regiões (suave, por contrato), Câmaras e ondas (suave, por contrato) | I, S — uma captura por reino com grading e camadas (hipótese: fundo único por reino) |
| 7 | Movimento e esquiva | Gameplay | A0 | Approved | [movimento-e-esquiva.md](movimento-e-esquiva.md) | Input e controle, Cena 3/4 e câmera, Modificadores e atributos, Conteúdo orientado a dados | S — módulo `Movimento` no lugar do `movement.gd` da fatia; testes + playtest |
| 8 | Combate núcleo | Gameplay | A0 | Approved (emenda Pactos, 2026-11-16) | [combate-nucleo.md](combate-nucleo.md) | Movimento e esquiva, Modificadores e atributos, Conteúdo orientado a dados, Input e controle, IA de inimigos e elites (por contrato), Câmaras e ondas (suave, por contrato) | S — módulo ligado; captura de hitstop e "Quebrou!" (duplicado hoje) |
| 9 | Armas das Doutrinas | Gameplay | A2 | Approved (emenda Pactos, 2026-11-16) | [armas-das-doutrinas.md](armas-das-doutrinas.md) | Combate núcleo, Modificadores e atributos, Conteúdo orientado a dados, Input e controle, Tela de bênção e componente de carta (suave, por contrato) | P, I — planilha de TTK; uma build por arma vence o 1º chefe (Transmutação ausente) |
| 10 | Selo e Fluxo (dois papéis: círculo do GDD + Ultimate Q do código; decisão do usuário 2026-11-22) | Gameplay | A0 | Approved (emenda Pactos, 2026-11-16; emenda dos dois papéis pendente) | [selo-e-fluxo.md](selo-e-fluxo.md) | Combate núcleo, Modificadores e atributos, Conteúdo orientado a dados, Input e controle, Movimento e esquiva (suave), Armas das Doutrinas (suave), IA de inimigos e elites (por contrato), Câmaras e ondas (suave, por contrato), Run e regiões (suave, por contrato) | P — GDD e código batem nos dois papéis. **superficial hoje** (divergente) |
| 11 | Efeitos de status (inferred) | Gameplay | A1 | Approved (emenda Pactos, 2026-11-16) | [efeitos-de-status.md](efeitos-de-status.md) | Combate núcleo, Modificadores e atributos, Conteúdo orientado a dados, Selo e Fluxo (suave), Armas das Doutrinas (suave), IA de inimigos e elites (por contrato), Câmaras e ondas (suave, por contrato) | P — bênção aplica status visível (integração). **superficial hoje** (ausente no jogo) |
| 12 | Maldições (aliados do pacto; antes "Criatura do pacto") | Gameplay | A1 | Approved (emenda Pactos, 2026-11-16) | [maldicoes.md](maldicoes.md) | Combate núcleo, IA de inimigos e elites, Armas das Doutrinas, Movimento e esquiva (suave), Modificadores e atributos, Telégrafos (suave), Conteúdo orientado a dados, Vínculo e pactos (por contrato) | I, P — run de Pactos com 2 aliados distintos (captura). **superficial hoje** (orbe genérico) |
| 13 | Telégrafos | Gameplay | A0 | Approved (emenda Pactos, 2026-11-16) | [telegrafos.md](telegrafos.md) | Pipeline visual, Combate núcleo, Conteúdo orientado a dados, IA de inimigos e elites (por contrato), Câmaras e ondas (suave, por contrato) | S — validador recusa preparo < 0,4 s. **superficial hoje** (viola o GDD) |
| 14 | IA de inimigos e elites | Gameplay | A1 → A2 | Approved (emenda Pactos, 2026-11-16) | [ia-de-inimigos-e-elites.md](ia-de-inimigos-e-elites.md) | Combate núcleo, Telégrafos, RNG com seed, Conteúdo orientado a dados, Modificadores e atributos, Selo e Fluxo (suave), Efeitos de status (suave), Câmaras e ondas (por contrato), Movimento e esquiva (suave) | P, R — matriz de encontros; cada espécie com 2+ padrões. **superficial hoje** |
| 15 | Chefes (MVP: a Maldição-chefe do Limiar, decisão do usuário 2026-11-15; Alpha: os chefes dos 9 reinos) | Gameplay | A1 → A2 | Approved (emenda Pactos, 2026-11-16) | [chefes.md](chefes.md) | IA de inimigos e elites, Telégrafos, Modificadores e atributos, Combate núcleo, Câmaras e ondas, Conteúdo orientado a dados, Maldições (suave), Vínculo e pactos (por contrato) | S, I — cada chefe vencido por 3 armas em playtest. **superficial hoje** (pool comum de 8 padrões) |
| 16 | Câmaras e ondas | Gameplay | A1 | Approved (emenda Pactos, 2026-11-16) | [camaras-e-ondas.md](camaras-e-ondas.md) | IA de inimigos e elites, RNG com seed, Conteúdo orientado a dados, Cena 3/4 e câmera, Modificadores e atributos, Combate núcleo (por contrato), Portas e recompensas (por contrato), Run e regiões (por contrato) | R — duas seeds dão composições diferentes. **superficial hoje** (ondas fixas) |
| 17 | Portas e recompensas | Gameplay | A1 | Approved (emenda Pactos, 2026-11-16) | [portas-e-recompensas.md](portas-e-recompensas.md) | Câmaras e ondas, RNG com seed, Conteúdo orientado a dados, Run e regiões (por contrato), Bênçãos (Tradições) (por contrato), Economia de Fragmentos (suave, por contrato) | P, R — telemetria de escolha não trivial (não avaliado) |
| 18 | Run e regiões (Alpha: os 9 reinos, um GDD por reino) | Gameplay | A1 → A2 | Approved (emenda Pactos, 2026-11-16; emenda dos 9 reinos pendente) | [run-e-regioes.md](run-e-regioes.md) | Câmaras e ondas, Portas e recompensas, Chefes (a partir da fatia vertical, reservado), Conteúdo orientado a dados, RNG com seed, Combate núcleo (suave), Bênçãos (Tradições) (por contrato), Economia de Fragmentos (por contrato) | R, I — run completa com captura e resumo (escopo divergente hoje: GDD 2 regiões, código 9 reinos) |
| 19 | Bênçãos (Tradições) | Gameplay | A1 | Approved (emenda Pactos, 2026-11-16) | [bencaos-tradicoes.md](bencaos-tradicoes.md) | Modificadores e atributos, RNG com seed, Armas das Doutrinas (suave), Conteúdo orientado a dados, Portas e recompensas, Run e regiões (suave) | P, I — cada uma das 18 Tradições muda o modo de jogar (teste de build). **superficial hoje** (bônus genéricos) |
| 20 | Mestres ofertantes | Narrative | A1 | Designed | [mestres-ofertantes.md](mestres-ofertantes.md) | Bênçãos (Tradições), Diálogo e lore | I, R — fala ao abrir a oferta (captura); afinidade salva. **superficial hoje** |
| 21 | Economia de Fragmentos | Economy | A0 | Approved (emenda Pactos, 2026-11-16) | [economia-de-fragmentos.md](economia-de-fragmentos.md) | Run e regiões (por contrato), Portas e recompensas (por contrato), Conteúdo orientado a dados | P — todas as fontes (inclusive urnas) em `economy_rates`; fontes e gastos batem com a F3 |
| 22 | Oficina de Reforja (Alpha: uma só melhoria de Selo, a canônica Fluxo Profundo; decisão da aba de Design por delegação do usuário, 2026-11-22) | Progression | A0 | Designed (emenda pendente) | [oficina-de-reforja.md](oficina-de-reforja.md) | Economia de Fragmentos, Modificadores e atributos, Save e perfil, Conteúdo orientado a dados | P, R — compra, reset e save/load testados; custo total igual ao GDD. **superficial hoje** (diverge, não salva) |
| 23 | Desbloqueio de armas | Progression | A2 | Not Started | — | Economia de Fragmentos, Armas das Doutrinas, Save e perfil | R — desbloqueio por marcos; curva em dados; teste de save |
| 24 | Rito de Iniciação e criação do Iniciado | Progression | A1 | Not Started | — | Armas das Doutrinas, Save e perfil, Diálogo e lore | I — mínimo: nome e Doutrina inicial; perfil novo até a 1ª run (captura) |
| 25 | Campus (hub) | Meta | A1 | Designed | [campus-hub.md](campus-hub.md) | Oficina de Reforja, Desbloqueio de armas, Rito de Iniciação e criação do Iniciado, Mestres ofertantes | I, R — captura com densidade "alta" (Art Bible §6.4); 4 zonas funcionando. **superficial hoje** |
| 26 | Diálogo e lore (inferred) | Narrative | A1 | Not Started | — | Conteúdo orientado a dados, Localização | I — um sistema de dados para falas, Codex e bestiário; zero texto narrativo em `.gd`. **superficial hoje** |
| 27 | Save e perfil (inferred; MVP mínimo: pactos e vínculo, 2026-11-15; Alpha: ampliado) | Persistence | A0 | Approved | [save-e-perfil.md](save-e-perfil.md) | Conteúdo orientado a dados | T — ida e volta por seção (Oficina, quests, Codex, Mestres, desbloqueios); recuperação de corrompido. **superficial hoje** (`PerfilNulo`) |
| 28 | HUD | UI | A1 | Approved (emenda Pactos, 2026-11-16) | [hud.md](hud.md) | Combate núcleo, Selo e Fluxo, Movimento e esquiva, Economia de Fragmentos, Chefes (barra de chefe, fatia vertical) | S, T — módulo ligado; captura por estado (não avaliado) |
| 29 | Tela de bênção e componente de carta | UI | A1 | Approved (emenda Pactos, 2026-11-16) | [tela-de-bencao-e-carta.md](tela-de-bencao-e-carta.md) | Bênçãos (Tradições), Mestres ofertantes (retrato, fatia vertical), Input e controle | P, I — raridade visível; captura e teste de foco (não avaliado) |
| 30 | Menus (inferred) | UI | A1 | Not Started | — | Save e perfil, Input e controle | T — título, continuar, opções, créditos; fluxo completo com captura |
| 31 | Feedback de combate (VFX) | UI | A1 | Approved (emenda Pactos, 2026-11-16) | [feedback-de-combate.md](feedback-de-combate.md) | Combate núcleo, Pipeline visual, Telégrafos, Cena 3/4 e câmera | S — módulo ligado; captura + playtest (não avaliado) |
| 32 | Áudio (inferred) | Audio | A1 | Not Started | — | Combate núcleo, Telégrafos, Run e regiões | S, I — SFX completo, mix por barramento, faixa por reino. **superficial hoje** (13 SFX, sem música) |
| 33 | Acessibilidade e opções | Meta | A3 | Not Started | — | HUD, Tela de bênção e componente de carta, Menus, Feedback de combate (VFX), Input e controle | T — matriz das 12 opções do Art Bible §7.9 testada (parcial hoje) |
| 34 | Localização (inferred) | Meta | A0 | Not Started | — | — | T — só PT-BR no Alpha, toda string em chave; nenhuma string de jogador no código. **superficial hoje** |
| 35 | Telemetria local | Meta | A0 | Approved (emenda Pactos, 2026-11-16) | [telemetria-local.md](telemetria-local.md) | Run e regiões, Bênçãos (Tradições), RNG com seed | R, T — módulo ligado; linhas por câmara na run real (desligado hoje) |
| 36 | Co-op online (1 a 4 jogadores; decisão do usuário em 2026-11-13, pós-MVP solo) | Gameplay | Pós-Alpha | Designed | [co-op-online.md](co-op-online.md) | Netcode e sincronização, Run e regiões, Câmaras e ondas, RNG com seed, Input e controle, Cena 3/4 e câmera, Combate núcleo, IA de inimigos e elites, Armas das Doutrinas, Bênçãos (Tradições), Portas e recompensas, Economia de Fragmentos, HUD, Save e perfil, Rito de Iniciação e criação do Iniciado (um Iniciado por jogador), Menus (lobby). Ganchos listados em [co-op-ganchos.md](co-op-ganchos.md) | R — Pós-Alpha; no Alpha só os ganchos baratos (RNG por fluxos, hash do catálogo, `co-op-ganchos.md`) |
| 37 | Netcode e sincronização (co-op online) | Core | Pós-Alpha | Designed | [netcode-e-sincronizacao.md](netcode-e-sincronizacao.md) | Co-op online, RNG com seed, Input e controle, Cena 3/4 e câmera, Combate núcleo, Run e regiões, Conteúdo orientado a dados (impressão SHA-256 do catálogo no lobby). Modelo Host Autoritativo (60 Hz simulação, 20–30 Hz snapshots), buffer de jitter, desconexão e latência alvo < 150 ms | T — Pós-Alpha (sem código) |
| 38 | Vínculo e pactos (decisão do usuário, 2026-11-15) | Progression | A1 | Approved | [vinculo-e-pactos.md](vinculo-e-pactos.md) | Maldições, Save e perfil, Conteúdo orientado a dados, Modificadores e atributos, Câmaras e ondas (encontro de pacto, por contrato), Portas e recompensas (por contrato), Chefes (pacto ou derrota, por contrato), RNG com seed | P, I — módulo ligado; run de Pactos com encontro (captura; desligado hoje) |
| 39 | Atmosfera de ambiente (luz 2D, névoa, partículas, primeiro plano) | Presentation | A1 | Not Started | — | Cena 3/4 e câmera, Pipeline visual | S, I — captura por reino com névoa e primeiro plano; perfil no orçamento. APIs de luz/partícula NOT SOURCEABLE (verificar antes do GDD) |
| 40 | Dressing e narrativa ambiental | Level | A1 | Not Started | — | Atmosfera de ambiente, Câmaras e ondas | I — checklist do Art Bible §6.4 por tipo de sala; revisão do narrative-director |
| 41 | Variedade de encontros (modificadores de sala, elites temáticas, composições) | Gameplay | A1 | Not Started | — | IA de inimigos e elites, Câmaras e ondas | R, P — N composições por reino; sem repetição em 2 runs |
| 42 | Identidade por região (regra própria, fauna, paleta) | Content | A1 → A2 | Not Started | — | Atmosfera de ambiente, Áudio, Run e regiões | I — uma regra mecânica por reino; captura comparativa |
| 43 | Música adaptativa e ambiência | Audio | A1 | Not Started | — | Áudio | S, I — faixa por reino + camada de combate, sem corte na transição |
| 44 | Impacto de recompensa (raridade visível, obtenção) | Presentation | A1 | Not Started | — | Tela de bênção e componente de carta, Feedback de combate (VFX) | S — raridade legível a distância (playtest); VFX e som de obtenção |
| 45 | Eventos e segredos (salas especiais, escolhas com risco) | Gameplay | A2 | Not Started | — | Portas e recompensas, RNG com seed, Diálogo e lore | R, P — ≥ 3 tipos de evento por reino; telemetria de escolha |
| 46 | Narrativa por run (Codex, bestiário, descobertas) | Narrative | A2 | Not Started | — | Diálogo e lore, Save e perfil | I, R — descobertas persistem; textos em dados |
| 47 | Quests e objetivos | Progression | A2 | Not Started | — | Save e perfil | R — GDD + save + teste (hoje 11 quests fixas no código) |
| 48 | Opções gráficas, resolução e desempenho | Meta | A3 | Not Started | — | Menus | T — matriz de resoluções e janela; perfil em máquina modesta |
| 49 | Gestão de builds e QA de instalação | Tooling | A3 | Not Started | — | — | T — export reproduzível; checklist de instalação limpa |

**Escopo de conteúdo por nível** (o sistema é um só; o conteúdo cresce):
- **Regiões (Run e regiões, #18; Identidade por região, #42):** o Alpha tem os
  **9 reinos** já implementados (árvore de 45 salas), e **cada reino terá GDD
  próprio** (regra, fauna, paleta, música, chefe). Nomes sem cânone serão
  trocados por nomes canônicos, com checagem do Lore Freeze. **A1** = o primeiro
  reino completo e polido, do Campus ao chefe — **Limiar da Beira** (escolha da
  proposta; o nome ainda não aparece em `arvore_dos_reinos.gd`, ver Next Steps);
  **A2** = os outros 8 reinos.
- **Armas das Doutrinas:** **6 Doutrinas** no Alpha — Lâmina, Ressonância,
  Pactos (~~Besta do Vínculo~~ Laço dos Pactos — emenda Alpha, 2026-11-24 — com 3 Maldições, das quais o jogador leva 2; decisão
  do usuário, 2026-11-15), Guardião e Véu; **Transmutação em A2**.
- **Maldições:** raridade por espécie na escala do cânone (Comum, Refinado, Raro,
  Épico, Primordial); só quem jurou Pactos escolhe entre pacto e derrota.
- **Selo e Fluxo:** **dois papéis** (decisão do usuário, 2026-11-22): o círculo
  que desacelera, do GDD, e a Ultimate Q, do código. A emenda do GDD é A0.
- **Economia de Fragmentos:** contar, mostrar e gastar na Oficina; todas as
  fontes (inclusive urnas) em dados.
- **Co-op online e Netcode:** **depois do Alpha**; no Alpha, só os ganchos.

---

## Categories

| Category | Description | Neste jogo |
|----------|-------------|------------|
| **Core** | Fundação de que tudo depende | dados, modificadores, RNG, input, cena 3/4, pipeline visual |
| **Gameplay** | O que torna o jogo divertido | movimento, combate, armas, Selo, status, telégrafos, IA, chefes, câmaras, portas, run, bênçãos, Maldições, variedade de encontros, eventos e segredos |
| **Progression** | Crescimento entre runs | Oficina de Reforja, desbloqueio de armas, Rito de Iniciação, vínculo e pactos, quests |
| **Economy** | Criação e gasto de recurso | Fragmentos de Eco da Beira |
| **Persistence** | Continuidade | save e perfil |
| **UI** | Informação na tela | HUD, cartas, menus, feedback de combate |
| **Presentation** | Atmosfera e impacto visual fora da UI (2026-11-22) | atmosfera de ambiente, impacto de recompensa |
| **Level** | Composição e narrativa ambiental das salas (2026-11-22) | dressing e narrativa ambiental |
| **Content** | Identidade de conteúdo por região (2026-11-22) | identidade por região |
| **Audio** | Som e música | áudio, música adaptativa e ambiência |
| **Narrative** | Entrega de história | Mestres ofertantes, diálogo e lore, narrativa por run |
| **Meta** | Fora do loop principal | Campus, acessibilidade, localização, telemetria, opções gráficas |
| **Tooling** | Ferramental de produção (2026-11-22) | gestão de builds e QA de instalação |

---

## Priority Tiers

| Marco | Objetivo | Pronto quando (evidência) | Design Urgency |
|-------|----------|---------------------------|----------------|
| **A0 Fundação** | O jogo real roda sobre os módulos dos GDDs, com dados em `.tres`, meta salvo e divergências resolvidas | `main.gd` chama Combate, IA, Bênçãos, Câmaras, Portas, Status, Selo, Maldições e Vínculo; busca por dicionários de definição em `src/gameplay/` dá zero; o validador do catálogo passa com todo o conteúdo; save e load preservam todo o meta; as 4 divergências (Selo, Bênçãos, Telégrafos, Oficina) e a de Run e regiões têm decisão escrita | Design FIRST — conteúdo novo parado até o A0 fechar |
| **A1 Uma região completa e polida** | O Limiar da Beira (1º reino) do Campus ao chefe, com a qualidade definitiva | Run completa Campus → chefe → Campus com captura; atmosfera com camadas, luz e partículas; música e ambiência do reino; ≥ 2 padrões por inimigo; ondas por orçamento; 18 Tradições ativas; playtest com veredito | Design SECOND |
| **A2 Conteúdo do Alpha** | As 6 Doutrinas, os outros 8 reinos e seus chefes, eventos e segredos | 6 Doutrinas jogáveis com TTK do chefe em ±15%; cada reino com identidade própria (regra, fauna, paleta, música); ≥ 3 tipos de evento por reino; telemetria de escolha | Design THIRD |
| **A3 Polimento e Steam** | Opções, acessibilidade, desempenho, builds | Matriz de resoluções e opções gráficas testada; perfil em máquina modesta dentro do orçamento; export reproduzível e checklist de instalação limpa | Design FOURTH |
| **Pós-Alpha** | Co-op online e Netcode | Fora do gate do Alpha; no Alpha só os ganchos (RNG por fluxos, hash do catálogo, `co-op-ganchos.md`) | Design as needed |

**Por que cada marco** (`proposta-alpha.md` §2–§4 e decisões do usuário, 2026-11-22):
- **A0 (14):** o jogo que roda (`GameSession`) não usa os módulos que seguem os
  GDDs; todo conteúdo feito antes da migração nasceria no monólito e teria de ser
  refeito — o oposto de "nada descartável" (Padrão Alpha §1). Por isso o A0 é de
  fundação, não de conteúdo: dados, modificadores, RNG, input, cena, movimento,
  combate, Selo, telégrafos, economia, Oficina, save, localização e telemetria.
- **A1 (25 começam aqui, 4 continuam no A2):** um reino com a qualidade
  definitiva prova que o Alpha é representativo da experiência final — atmosfera,
  música, encontros variados, Tradições reais, Mestres, Campus e o ritual de
  voltar (P4).
- **A2 (5):** largura — Transmutação, desbloqueio, eventos, narrativa por run e
  quests — mais o conteúdo dos 8 reinos restantes nos sistemas que vêm do A1.
- **A3 (3):** preparação para a Steam (Padrão Alpha §6): opções gráficas,
  acessibilidade, builds e instalação.
- **Pós-Alpha (2):** a run solo é a experiência completa (`game-concept.md` §3);
  Co-op e Netcode são duas entregas XL sem código, e o netcode exige
  determinismo que o meta ainda não garante.

<details>
<summary><b>Histórico (antes de 2026-11-22)</b></summary>

| Tier | Definition | Target Milestone |
|------|------------|------------------|
| MVP | Necessário para o loop câmara → bênção → porta funcionar | M2 — combate prova (protótipo) |
| Vertical Slice | Uma região completa e polida: Campus → Limiar → Anomalia Maior → Campus | M3 — fatia vertical |
| Alpha | Todo o escopo mecânico canônico: 6 armas, 2 regiões, 2 chefes | Alpha |
| Full Vision | Polimento, casos de borda, conteúdo extra e decisões de CD congeladas | Beta / Release |

Contagem antiga: MVP 26 (22 + lote Pactos, 2026-11-15), Vertical Slice 11, Alpha
4 + conteúdo (inclusive Co-op online como pós-MVP solo). Escopo antigo de
regiões: MVP = Limiar com a Maldição-chefe; fatia vertical = Limiar com a
Anomalia Maior; Alpha = + Veio Instável e Guardião do Rito. Doutrinas: MVP =
Lâmina, Ressonância, Pactos; fatia vertical = + Guardião e Véu; Alpha = +
Transmutação. Priority original de cada sistema: ver o histórico do git deste
arquivo.

</details>

---

## Dependency Map

### Foundation Layer (no dependencies)

1. Conteúdo orientado a dados — todo valor de jogo vive em dados (padrão de código do estúdio)
2. RNG com seed — todo sorteio passa por ele, para a run ser reproduzível (suave: ordem do manifesto e impressão do catálogo do Conteúdo)
3. Input e controle — teclado/mouse e gamepad jogáveis, remapeamento completo nos dois, buffer de 10 passos (suave: Conteúdo; forte: Cena 3/4, conversão tela → mundo da mira do mouse)
4. Cena 3/4 e câmera — viewport 1920×1080, plano de jogo = tela, y-sort em 11 camadas de render (9 de arte), câmera com limites (suave: Conteúdo; suave por contrato: Input, lookahead)
5. Localização — textos fora do código desde o início (PT-BR primeiro)
6. Gestão de builds e QA de instalação (#49) — sem dependências de jogo

### Core Layer (depends on foundation)

1. Modificadores e atributos — depends on: Conteúdo orientado a dados
2. Pipeline visual — depends on: Cena 3/4 e câmera
3. Movimento e esquiva — depends on: Input e controle, Cena 3/4 e câmera, Modificadores e atributos, Conteúdo orientado a dados
4. Combate núcleo — depends on: Movimento e esquiva, Modificadores e atributos, Conteúdo orientado a dados, Input e controle
5. Save e perfil — depends on: Conteúdo orientado a dados

### Feature Layer (depends on core)

1. Armas das Doutrinas — depends on: Combate núcleo, Modificadores e atributos, Conteúdo orientado a dados
2. Selo e Fluxo — depends on: Combate núcleo, Modificadores e atributos, Conteúdo orientado a dados, Input e controle
3. Efeitos de status — depends on: Combate núcleo, Modificadores e atributos, Conteúdo orientado a dados
4. Telégrafos — depends on: Pipeline visual, Combate núcleo
5. IA de inimigos e elites — depends on: Combate núcleo, Telégrafos, RNG com seed, Conteúdo orientado a dados, Modificadores e atributos
6. Maldições — depends on: Combate núcleo, IA de inimigos e elites, Armas das Doutrinas, Modificadores e atributos
6b. Vínculo e pactos — depends on: Maldições, Save e perfil, Conteúdo orientado a dados
7. Chefes — depends on: IA de inimigos e elites, Telégrafos, Modificadores e atributos (fonte `chefe`)
8. Câmaras e ondas — depends on: IA de inimigos e elites, RNG com seed, Conteúdo orientado a dados, Cena 3/4 e câmera, Modificadores e atributos (fonte `profundidade`)
9. Portas e recompensas — depends on: Câmaras e ondas, RNG com seed, Conteúdo orientado a dados
10. Run e regiões — depends on: Câmaras e ondas, Portas e recompensas, Chefes, Conteúdo orientado a dados, RNG com seed
11. Bênçãos (Tradições) — depends on: Modificadores e atributos, RNG com seed, Armas das Doutrinas, Conteúdo orientado a dados
12. Diálogo e lore — depends on: Conteúdo orientado a dados, Localização
13. Mestres ofertantes — depends on: Bênçãos (Tradições), Diálogo e lore
14. Economia de Fragmentos — depends on: Run e regiões, Portas e recompensas, Conteúdo orientado a dados
15. Oficina de Reforja — depends on: Economia de Fragmentos, Modificadores e atributos, Save e perfil, Conteúdo orientado a dados
16. Desbloqueio de armas — depends on: Economia de Fragmentos, Armas das Doutrinas, Save e perfil
17. Rito de Iniciação e criação do Iniciado — depends on: Armas das Doutrinas, Save e perfil, Diálogo e lore
18. Campus (hub) — depends on: Oficina de Reforja, Desbloqueio de armas, Rito de Iniciação, Mestres ofertantes
19. Variedade de encontros (#41) — depends on: IA de inimigos e elites, Câmaras e ondas
20. Eventos e segredos (#45) — depends on: Portas e recompensas, RNG com seed, Diálogo e lore
21. Narrativa por run (#46) — depends on: Diálogo e lore, Save e perfil
22. Quests e objetivos (#47) — depends on: Save e perfil

### Presentation Layer (depends on features)

1. HUD — depends on: Combate núcleo, Selo e Fluxo, Movimento e esquiva, Economia de Fragmentos, Chefes
2. Tela de bênção e componente de carta — depends on: Bênçãos (Tradições), Mestres ofertantes, Input e controle
3. Menus — depends on: Save e perfil, Input e controle
4. Feedback de combate (VFX) — depends on: Combate núcleo, Pipeline visual, Telégrafos, Cena 3/4 e câmera
5. Áudio — depends on: Combate núcleo, Telégrafos, Run e regiões
6. Atmosfera de ambiente (#39) — depends on: Cena 3/4 e câmera, Pipeline visual
7. Dressing e narrativa ambiental (#40) — depends on: Atmosfera de ambiente, Câmaras e ondas
8. Identidade por região (#42) — depends on: Atmosfera de ambiente, Áudio, Run e regiões
9. Música adaptativa e ambiência (#43) — depends on: Áudio
10. Impacto de recompensa (#44) — depends on: Tela de bênção e componente de carta, Feedback de combate (VFX)

### Polish Layer (depends on everything)

1. Acessibilidade e opções — depends on: HUD, Tela de bênção e componente de carta, Menus, Feedback de combate (VFX), Input e controle
2. Telemetria local — depends on: Run e regiões, Bênçãos (Tradições), RNG com seed
3. Opções gráficas, resolução e desempenho (#48) — depends on: Menus

**Gargalos (muitos dependentes — alto risco):** Modificadores e atributos;
Combate núcleo (o mais carregado); Conteúdo orientado a dados; IA de inimigos e
elites; Câmaras e ondas; Atmosfera de ambiente (base de 40 e 42).

**Folhas (podem ser desenhadas por último):** Acessibilidade, Telemetria,
Campus, Menus, Opções gráficas, Gestão de builds.

---

## Recommended Design Order

Ordem por marco. Sistemas já Approved/Designed entram como **emenda ou revisão**
do GDD existente (não reescrita). A migração de Input, Cena, Movimento e Combate
para os módulos é trabalho de implementação do A0, não de design novo.

| Order | System | Priority | Layer | Agent(s) | Est. Effort |
|-------|--------|----------|-------|----------|-------------|
| A0-1 | Conteúdo orientado a dados (emenda: reinos, chefes, fauna, quests e texto em dados) | A0 | Foundation | systems-designer, godot-specialist | M |
| A0-2 | Modificadores e atributos (emenda: bênçãos, elites, status e Oficina só por aqui) | A0 | Core | systems-designer | S |
| A0-3 | RNG com seed (emenda: árvore de reinos por fluxos) | A0 | Foundation | systems-designer | S |
| A0-4 | Selo e Fluxo (emenda dos dois papéis: círculo + Ultimate Q) | A0 | Feature | game-designer, systems-designer | M |
| A0-5 | Oficina de Reforja (reconciliar GDD × código; decisão 5 pendente) | A0 | Feature | economy-designer, systems-designer | S |
| A0-6 | Save e perfil (ampliado: Oficina, quests, Codex, Mestres, desbloqueios) | A0 | Core | systems-designer | M |
| A0-7 | Localização | A0 | Foundation | localization-lead | S |
| A0-8 | Telemetria local (emenda: ligação ao jogo real) | A0 | Polish | analytics-engineer | S |
| A0-9 | Telégrafos (validador ≥ 0,4 s) e Economia de Fragmentos (urnas em `economy_rates`) | A0 | Feature | game-designer, economy-designer | S |
| A1-1 | Atmosfera de ambiente (#39) | A1 | Presentation | technical-artist, art-director | L |
| A1-2 | Dressing e narrativa ambiental (#40) | A1 | Presentation | level-designer, narrative-director | L |
| A1-3 | Variedade de encontros (#41) | A1 | Feature | level-designer, systems-designer, ai-programmer | M |
| A1-4 | Identidade por região (#42; contrato comum dos reinos) | A1 | Presentation | game-designer, art-director, audio-director | L |
| A1-5 | Música adaptativa e ambiência (#43) | A1 | Presentation | audio-director, sound-designer | M |
| A1-6 | Impacto de recompensa (#44) | A1 | Presentation | ux-designer, technical-artist | S |
| A1-7 | GDD do reino 1: Limiar da Beira (regra, fauna, chefe, paleta, música) | A1 | Content | game-designer, level-designer, narrative-director | L |
| A1-8 | Mestres ofertantes (revisão) | A1 | Feature | narrative-director, game-designer | M |
| A1-9 | Campus (hub) (revisão: dressing e densidade §6.4) | A1 | Feature | level-designer, game-designer | M |
| A1-10 | Diálogo e lore (dados únicos para falas, Codex e bestiário) | A1 | Feature | narrative-director, writer | M |
| A1-11 | Rito de Iniciação (mínimo: nome e Doutrina inicial) | A1 | Feature | game-designer, narrative-director, ux-designer | S |
| A1-12 | Menus | A1 | Presentation | ux-designer | M |
| A1-13 | Áudio (SFX completo e mix) e revisões A1 de Status, Maldições, IA, Chefes, Câmaras, Portas, Bênçãos, HUD, Carta e Feedback | A1 | Vários | donos de cada GDD | L |
| A2-1 | GDDs dos reinos 2–9 (um por reino; nomes canônicos; Lore Freeze) | A2 | Content | game-designer, level-designer, narrative-director | L ×8 |
| A2-2 | Armas das Doutrinas: Transmutação | A2 | Feature | game-designer, systems-designer | M |
| A2-3 | Eventos e segredos (#45) | A2 | Feature | game-designer, level-designer | M |
| A2-4 | Narrativa por run (#46) | A2 | Feature | narrative-director, writer | M |
| A2-5 | Quests e objetivos (#47) | A2 | Feature | game-designer | S |
| A2-6 | Desbloqueio de armas | A2 | Feature | economy-designer | S |
| A3-1 | Opções gráficas, resolução e desempenho (#48) | A3 | Polish | ux-designer, performance-analyst | M |
| A3-2 | Gestão de builds e QA de instalação (#49) | A3 | Foundation | devops-engineer, qa-lead | S |
| A3-3 | Acessibilidade e opções | A3 | Polish | accessibility-specialist, ux-designer | M |
| PA-1 | Co-op online (1 a 4 jogadores) — já Designed | Pós-Alpha | Feature | game-designer, network-programmer, systems-designer | XL |
| PA-2 | Netcode e sincronização — já Designed | Pós-Alpha | Foundation | network-programmer, technical-director | XL |

S = 1 sessão, M = 2–3 sessões, L = 4+ sessões. Sistemas independentes da mesma
camada podem ser desenhados em paralelo. Antes de qualquer GDD de A1–A3, a linha
`Pilar(es): … — Evidência de conclusão: …` é obrigatória (Padrão Alpha §2).

<details>
<summary><b>Histórico: ordem anterior (MVP → Vertical Slice → Alpha)</b></summary>

1–22 MVP (Conteúdo, RNG, Input, Cena, Modificadores, Movimento, Combate,
Pipeline, Armas, Selo, Status, Telégrafos, IA, Câmaras, Portas, Bênçãos, Run,
Economia, HUD, Carta, Feedback, Telemetria) + 22a–22f lote Pactos (Maldições,
Chefes, ~~Besta do Vínculo~~ Laço dos Pactos (emenda Alpha, 2026-11-24), Vínculo e pactos, Limiar com chefe, Save mínimo) —
todos Approved; 23–33 Vertical Slice (Chefe Anomalia Maior, Localização,
Diálogo, Mestres, Save restante, Oficina, Rito, Campus, Menus, Áudio,
Acessibilidade); 35–37 Alpha (Desbloqueio, Co-op, Netcode).

</details>

---

## Circular Dependencies

- **Run e regiões ↔ Economia de Fragmentos.** A run gera Fragmentos e a economia
  define quanto cada fonte paga. **Resolução por contrato:** a Economia é dona
  das taxas (em dados); a Run só emite eventos (`camara_limpa`, `chefe_derrotado`,
  `vitoria`, `provacao_vencida`). Nenhum dos dois chama o outro diretamente.
- **Input e controle ↔ IA de inimigos e elites.** A IA depende do Combate, que
  depende do Movimento, que depende do Input; o Input usa a consulta de alvos da
  IA para a mira automática do gamepad. **Resolução por contrato:** o Input só
  define a interface da consulta; a IA a implementa e ela é injetada. Nenhum dos
  dois chama o outro diretamente.
- **Input e controle ↔ Cena 3/4 e câmera.** O Input usa a conversão tela → mundo
  da Cena para a mira do mouse (Cena R9/F6). A Cena usa a fonte da mira, a
  intensidade e a consulta de cursor do Input para o lookahead (Input R2/R5, Cena
  F2). **Resolução por contrato:** os dois lados só expõem interfaces de leitura,
  injetadas. Nenhum chama a lógica do outro (decisão do usuário, 2026-11-06).
- **Movimento e esquiva ↔ Combate núcleo.** O Combate depende da posição e da
  consulta "em esquiva"; o Movimento depende da recuperação, da investida e da
  invulnerabilidade do Combate. **Resolução por contrato:** o Movimento define a
  interface (consultas e pedidos, Movimento OQ2); o Combate a implementa (Combate
  R18), injetada. Nenhum chama a lógica interna do outro (2026-11-09).
- **Combate núcleo ↔ IA de inimigos e elites.** A IA depende do dano, do
  cambaleio e do "Quebrou!"; o Combate precisa do estado da IA e da lista de
  inimigos. **Resolução por contrato:** o Combate define a interface (estado,
  pedido de "Quebrou!", `ferir_jogador`, `disparar_projetil`); a IA a implementa
  e chama, por injeção (Combate Dependencies, 2026-11-09).

---

## High-Risk Systems

| System | Risk Type | Risk Description | Mitigation |
|--------|-----------|-----------------|------------|
| Combate núcleo | Design / Technical | A sensação do baseline §55 (hitstop, buffer, cancelamento) foi provada em TypeScript, não em Godot; se o combate não for bom, nada mais importa | Protótipo de uma câmara logo após o GDD (`/prototype combate-camara`), com veredito PROCEED/PIVOT/KILL |
| Modificadores e atributos | Technical / Scope | Gargalo: bênçãos, Oficina e status escrevem nele; um modelo errado obriga a reescrever os três | Desenhar antes de qualquer bênção; ADR crítico na arquitetura; testes unitários das fórmulas |
| Pipeline visual | Technical | Vários pontos do Godot 4.7 estão marcados NÃO VERIFICADO no Art Bible §8.6 (contagem de draw calls 2D, `TIME` no hitstop, global uniforms com sampler) | Medir no protótipo: captura no PIX/RenderDoc, A/B dos fundos |
| Bênçãos (Tradições) | Design | Os 18 efeitos de `arenaContent.ts` são placeholders calibrados por piloto automático, não por pessoas | Playtest humano + telemetria de escolha; `/balance-check` antes do fim do A1 |
| Maldições (aliados do pacto) | Design / Technical / Scope | Aliado com IA própria precisa ser legível como aliado (Art Bible §3.3, §5.5) e não roubar o protagonismo | Protótipo isolado antes da integração; regras de leitura do Art Bible como critério de aceite |
| Animação por rig 2D com arte de IA (afeta Armas, IA, Chefes) | Technical / Scope | Risco de cara de "boneco recortado"; folhas de IA não mantêm consistência entre poses | Testar o rig com o Iniciado (Lâmina) no protótipo de combate; regra de pose alta (Art Bible §5.8) |
| Migração da fatia para os módulos (A0) | Technical / Schedule | `GameSession` (~2.700 linhas) e os catálogos em GDScript (~1.800 + ~650 linhas) concentram o jogo real; os módulos dos GDDs estão desligados (`PassoVazio`, `PerfilNulo`). Migrar tudo de uma vez pode quebrar o jogo jogável e congelar o conteúdo por tempo indefinido | Migração em etapas pequenas e reversíveis, um módulo por vez, com o jogo rodando e captura a cada passo (Padrão Alpha §4); teste de integração por módulo ligado; critério de saída do A0 objetivo (busca por definições em `src/gameplay/` = zero) |
| 9 reinos: profundidade × largura e Lore Freeze | Design / Scope / Narrative | 9 reinos com 45 salas tendem a ter pouca identidade e poucos encontros cada (hipótese da proposta §6); vários nomes não têm cânone; 9 GDDs de reino e chefes com padrões próprios multiplicam o custo do A2 | A1 prova um reino com qualidade definitiva antes de abrir os outros 8; contrato comum em Identidade por região (#42); cada GDD de reino passa por revisão do CD e checagem do Lore Freeze; nomes não canônicos nascem `[PROPOSTA]` |

---

## Progress Tracker

| Metric | Count |
|--------|-------|
| Total systems identified | 49 (38 + 11 novos em 2026-11-22) |
| Sistemas no alvo Alpha | 47 (Co-op e Netcode são Pós-Alpha) |
| Design docs started | 31 (26 Approved + 5 Designed) |
| Design docs reviewed | 26 (revisão cruzada do lote Pactos em 2026-11-16) |
| Design docs approved | 26 (lote Pactos aprovado pelo usuário em 2026-11-16) |
| Not Started | 18 (7 antigos + 11 novos) |
| A0 Fundação | 14 sistemas — 12 Approved, 1 Designed, 1 Not Started; todos pedem emenda ou ligação ao jogo real |
| A1 Uma região completa e polida | 25 sistemas começam aqui (inclui 14, 15, 18 e 42, que continuam no A2) — 13 Approved, 2 Designed, 10 Not Started |
| A2 Conteúdo do Alpha | 5 sistemas (9, 23, 45, 46, 47) + 8 GDDs de reino — 1 Approved, 4 Not Started |
| A3 Polimento e Steam | 3 sistemas (33, 48, 49) — 3 Not Started |
| Pós-Alpha | 2 sistemas (36, 37) — 2 Designed |
| Marcados "superficial hoje" | 17 na tabela §4 da proposta (o resumo da proposta cita 15; a diferença são #2 e #34) |
| Sistemas com linha Pilar / Evidência no próprio GDD | 0 (por ora só nesta tabela; NOT ASSESSED para o gate até cada GDD ganhar a linha) |

---

## Next Steps

- [x] Review and approve this systems enumeration (CD, 2026-11-05)
- [x] Design MVP-tier systems first — **26/26 Approved** (2026-11-16, consolidado em 2026-11-18)
- [x] `/review-all-gdds` dos GDDs do MVP (2026-11-06 e 2026-11-16) e 7 pendências de implementação resolvidas em 2026-11-18
- [x] UX das telas do MVP (`design/ux/*`, todas `Approved`, 2026-11-18)
- [x] Prototipar o combate (`prototypes/combate-camara-concept/`, veredito **PROCEED**)
- [x] `/gate-check technical-setup` (ADRs 0001–0022 aprovados; epics/stories do MVP concluídos)
- [x] Reclassificar o índice para o alvo único Alpha (2026-11-22)
- [ ] **Decisão pendente do usuário:** Oficina segue o GDD (total 380, "Canalização do Selo") ou o código (390, "Selo Amplificado") — proposta §7, item 5; bloqueia A0-5
- [ ] Confirmar que o reino 1 do A1 é o **Limiar da Beira** e mapear os 9 reinos do código para nomes canônicos (o nome "Limiar" não aparece em `src/gameplay/run/arvore_dos_reinos.gd`)
- [ ] **A0:** emendas na ordem A0-1 → A0-9 e migração da fatia `GameSession` para os módulos, um módulo por vez, com captura; fechar com o "pronto quando" do A0
- [ ] Acrescentar `Pilar(es): … — Evidência de conclusão: …` em cada GDD existente (Padrão Alpha §2)
- [ ] Emendar Run e regiões (#18) para os 9 reinos e Selo e Fluxo (#10) para os dois papéis; `/design-review` de cada emenda
- [ ] **A1:** GDDs 39–44 e do reino 1; revisões de Mestres, Campus, Diálogo, Rito, Menus, Áudio; run Campus → chefe → Campus com captura e playtest com veredito
- [ ] **A2:** GDDs dos reinos 2–9, Transmutação, 45–47, Desbloqueio; `/review-all-gdds` do lote
- [ ] **A3:** GDDs 48, 49 e Acessibilidade; matriz de opções e perfil em máquina modesta
- [ ] Verificar no `docs/engine-reference/godot/` as APIs de luz 2D, partículas e áudio interativo antes dos GDDs 39 e 43 (hoje NOT SOURCEABLE)
