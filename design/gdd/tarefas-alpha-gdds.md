# Tarefas nos GDDs aprovados para o alvo Alpha (2026-11-22)

> **Status:** AGUARDANDO APROVAÇÃO. Nenhum GDD aprovado foi editado. Cada linha é
> uma mudança a fazer; a aba de Produção (com o usuário) aprova a lista antes.
> Origem: decisões de 2026-11-22 em [proposta-alpha.md](proposta-alpha.md) §7 e §9.
> As linhas citadas são do levantamento por subagentes e podem ter mudado.

## A. Selo com dois papéis (decisão 4)

**selo-e-fluxo.md**
1. Summary e Overview (l.12-41): incluir a Ultimate e a Carga do Selo.
2. Core Rules: R2b nova (Ultimate: custo = carga cheia, prioridade, Domínio 4,5 s, não gera Fluxo) e R2c nova (+`carga_por_selo` por Selo plantado, junto da R2.3).
3. R1 (l.73): a carga começa em 0; R6 (l.178-181): a carga passa entre câmaras.
4. R7 `SealTuning` (l.183-198): `carga_max`, `carga_por_selo`, `duracao_dominio_s`.
5. States e Interactions (l.213-249): estado "Ultimate pronta"; HUD lê a carga.
6. Formulas: F8 nova (`T_ult`); nota de que F1–F5 não mudam; F5 l.474 confirma "Fluxo Profundo".
7. Edge Cases (l.605): Ultimate em esquiva, investida, troca de fase do chefe; aperto com carga incompleta.
8. UI (l.743), ACs (l.773) e OQ (l.834): critérios novos.

**input-e-controle.md**
9. l.76, l.106, l.1025: ação nova `selo_supremo` no F (teclado) e LB (gamepad); `selo` (círculo) fica no Q / B — decisão do usuário de 2026-11-22.

**hud.md**
10. Barra da Carga do Selo e rótulo do botão da Ultimate. *(não lido pelo levantamento)*

**feedback-de-combate.md**
11. Eventos `selo_supremo` e `carga_cheia`. *(não lido pelo levantamento)*

**armas-das-doutrinas.md**
12. Nenhuma, se o código voltar ao ganho de Fluxo da F1 (3 por acerto). Se o usuário preferir o ganho do código (8/14 com combo), a F3/F4 inteira precisa ser refeita.

## B. Oficina (decisão 5)

**oficina-de-reforja.md** (Designed, não aprovado — emenda direta possível após o OK)
13. l.12, l.20-21, R1 l.43: `canalizacao_selo` vira `fluxo_profundo` (+0,20 por nível, 3 níveis).
14. R5 l.89: chave de save `fluxo_profundo: 0..3` e migração da chave antiga.
15. F1 l.126-127: custos 10/15/20 = 45; total 355.
16. AC-OR-01 l.181 e AC-OR-10 l.190: ids e +60%.
17. Registrar a divergência das 6 melhorias canônicas (falta Juramento e Recusa) como Open Question para o usuário.

**modificadores-e-atributos.md**
18. l.931 (AC-32, "6 melhorias, 17 níveis"): nota da divergência até a decisão da tarefa 17.

## C. Escopo de 9 reinos (decisão 3)

**run-e-regioes.md**
19. R3/R3-P/F1-P: 5 camadas por reino a partir de 7 modelos de sala, no lugar de "Limiar = 7 câmaras".
20. R10: árvore de 9 nós (grafo acíclico), conexões, escolha de ramo, transição pelo portal.
21. R4-P: vitória = chefe do reino 8; papel dos chefes intermediários.
22. F2/F2-P: renda por reino e `hp_mult`/`dmg_mult` por reino (fórmula nova).
23. R7: resumo com reinos percorridos e ramo escolhido.
24. Fluxos novos de RNG para árvore e salas (com tarefa 40).

**camaras-e-ondas.md**
25. R1/R1-P: tipos `emboscada`, `combate_denso`, `altar_pacto`, `elite_guarda` (além de `santuario_cura` e `chefe`).
26. R3: profundidade = camada × tier do reino.
27. R6/F1: ondas por orçamento, sorteadas do pool de fauna do reino, no lugar das ondas fixas.
28. R5/R14: props, pilares e sala "pacífica" por modelo; arenas de chefe por reino.
29. R2: tamanho de arena por reino (hoje fixo em 1920×1080).

**portas-e-recompensas.md**
30. R6/R6-P: 1 ou 2 portas por sala segundo o grafo, mais o portal de reino.
31. R8: o que a porta mostra quando leva a santuário, altar ou elite.
32. Regra nova: minimapa e revelação do grafo (com tarefa 38).
33. Urnas e altar: entram na `RewardTable` ou ficam proibidos.

**chefes.md**
34. R4/R5: um `BossPatternDef` por chefe com 4 padrões próprios, no lugar do pool comum.
35. R7: Fase 2 por percentual, por chefe; regra nova de interação com a mecânica de arena.
36. R9: quais chefes são pactuáveis; R11: espólios e pontos fracos em dados.

**conteudo-orientado-a-dados.md**
37. `RegionDef` ampliado (tier, multiplicadores, paleta, posição e conexões na árvore, mecânica ambiental, arena do chefe); `EnemyDef` para 36 espécies + 9 guardas; tipos `BossPatternDef`, `ArenaDef`, `RoomModelDef`; validação do grafo; corrigir o id `veio` × `veio_instavel` (`v5_nomes_canonicos.gd:93-96`); textos em chaves de tradução.

**hud.md**
38. R2 l.78: tirar o minimapa da lista de excluídos; regra nova de minimapa com escala de acessibilidade; barra de chefe com nome canônico e Fase 2; indicador de reino.

**economia-de-fragmentos.md**
39. F3/F3-P: renda por reino (fragmentos de chefe de 28 a 75); dono único da fonte "urnas"; rever `saldo_max`.

**Outros**
40. `rng-com-seed.md`: fluxos da árvore e das salas.
41. `ia-de-inimigos-e-elites.md`: guarda exclusivo por reino; ≥ 2 padrões por espécie.
42. `maldicoes.md`: quais espécies de fauna podem virar Maldição.
43. `pipeline-visual.md` e `cena-3-4-e-camera.md`: paleta/LUT e zoom de câmera por reino.
44. `telemetria-local.md`: escolha de ramo e de reino.
45. `save-e-perfil.md`: progresso da árvore e das descobertas.

## D. Nomes sem cânone (decisão 3)

46. Depois da revisão do CD (proposta §9.3), trocar nos GDDs e no `bestiario-oficial.md`/`novos-bosses-e-mapas.md` os nomes de reinos, chefes e espécies sem cânone pelos nomes aprovados — em sincronia com a aba de Arte, que troca nos assets.
47. Escrever a linha de cânone de cada nome novo aprovado como [PROPOSTA] para o repo Khaeros.

## E. GDDs novos (sem edição de aprovado)

48. `design/levels/reino-limiar.md` (A1, L) pelo modelo da proposta §9.3.
49. GDDs dos reinos 1–8 (A2).
50. GDDs dos sistemas 39–49 pela skill `khaeros-padrao-alpha`, na ordem do índice.
