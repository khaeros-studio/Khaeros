# Reino 0 — Limiar da Beira (*A Beira Contada*)

> **Status**: Designed
> **Author**: level-designer (subagente, aba de Design) — 2026-11-22
> **Last Updated**: 2026-11-22 (criação; marco A1, tamanho L; modelo para os GDDs dos reinos 1–8) · 2026-11-24 (emenda Alpha: id `limiar_da_beira`; OQ-LB1 e OQ-LB6 fechadas pelas decisões da revisão final; "Altar do Preço")
> **Tipo**: GDD de reino (`design/levels/reino-<id>.md`, proposta Alpha §9.3)
> **Id de dado**: ~~`limiar`~~ `limiar_da_beira` (emenda Alpha, 2026-11-24) · **Ordem**: 0 · **Profundidade**: 1 · `d` 0 · `t` 1 · `a` 0 · **Filhos**: 1, 2
> **Canon level das invenções**: Under Review. Toda invenção deste documento é **[PROPOSTA]**. Quem registra no repo Khaeros é o usuário.
> **Fontes**: `design/gdd/proposta-alpha.md` §9.3; `design/narrative/proposta-nomes-9-reinos.md` (nomes aprovados em 2026-11-22); `chefes.md` (R1–R11, emenda Alpha); `camaras-e-ondas.md` (emenda Alpha); `run-e-regioes.md` (emenda Alpha); `maldicoes.md` (R25-A); `vinculo-e-pactos.md` (V4–V7); `ia-de-inimigos-e-elites.md` (R23-A, R24-A); `conteudo-orientado-a-dados.md` (R1-A, R2-A); `design/world/bestiario-oficial.md` (Região 1); `design/art/art-bible.md` (§2.2, §4.1, §4.3, §4.4, §6.3–§6.5); cânone `Khaeros/docs/GDD_Expedicoes_Beira.md` §1.1, §4.1, §4.1-bis, §4.1-ter.
> **Código lido (só leitura, 2026-11-22)**: `arvore_dos_reinos.gd:51-65`, `bioma_fauna.gd:6-151`, `mapa_masmorra.gd:43-204`, `catalogo_campanha.gd:20-72`, `run.gd:105-122`.

**Pilar(es): Identidade, Rejogabilidade, Profundidade — Evidência de conclusão:** captura por camada (fundo, névoa, parede, chão, objetos, primeiro plano, partículas, luz) das 7 salas e da arena em `production/qa/evidence/`; playtest com veredito (≥ 3 jogadores; ≥ 2 de 3 dizem a regra da zona sem tutorial); revisão do CD; checagem do Lore Freeze OK (§10); testes gdUnit de AC-LB-01 a AC-LB-16 verdes; AC-LB-17 a AC-LB-19 aprovados.

---

## 1. Summary

O **Limiar da Beira** é o reino 0 de toda run: a raiz da árvore e o primeiro frio além da Academia. Ele ensina a ler. A fauna (Eco Perdido, Vulto Mudo, Fenda Errante e o guarda Sentinela do Pórtico) apresenta as três classes de custo de onda. A regra própria da zona é a **Fenda Calma que conta** [PROPOSTA]: fendas pequenas no chão contam as mortes ao redor e, na terceira, despertam com um pulso telegrafado que fere **todos** no raio. O chefe é a **Anomalia Maior** que os Portadores chamam de **Soberano do Limiar**: 4 padrões em ciclo, Fase 2 a 50%, arena de 4 pilares e desfecho Morto ou Subjugado. Este documento também fixa o **modelo** de GDD de reino para os outros 8.

> **Quick reference** — Camadas: 5 · Salas visitadas: 5 de 7 · Tempo: 2,5–4 min · Intensidade: 2 → 5 · Regra: `fenda_calma` · Chefe: `soberano_do_limiar` (pactuável)

## 2. Overview

O Limiar é a zona da Beira que o cânone chama de *A Beira Contada* (`BEIRA_LIMIAR`). No cânone ela é a região **barata e calma**: 5 de 6 do peso dos encontros eram sem hostilidade (`GDD_Expedicoes_Beira.md` §4.1). Por isso a intensidade aqui é a mais baixa da run, e o ambiente tem contraste baixo para os telégrafos não competirem com nada (Art Bible §2.2).

Cada run entra pelo átrio do Limiar, passa por 5 salas (uma por camada) e sai pelo portal escolhido na câmara do chefe: Floresta dos Sussurros (ramo seguro) ou Veio Instável (ramo arriscado), irreversível (Run R10-A). O grafo de salas é fixo (Run R3-A); a variação vem das ondas por orçamento, do layout de pilares, das recompensas, dos eventos (§8) e da regra da zona.

**Confirmado pela inspeção do código:** o Limiar existe em `arvore_dos_reinos.gd` (índice 0, rank "D", conexões `[1, 2]`), tem 3 comuns e 1 guarda em `bioma_fauna.gd`, usa os 7 modelos de sala genéricos de `mapa_masmorra.gd` (sem nomes próprios de sala) e **não tem mecânica de reino** (proposta Alpha §9.3: "nenhuma"). As ondas são 3 formações fixas, sem orçamento.

**Proposta deste GDD:** regra própria (§3), padrões por espécie e matriz por orçamento (§4), nomes de sala e narrativa ambiental (§10), eventos e segredos (§8), paleta corrigida (§6) e o `RegionDef` completo (§11).

## 3. Identidade e regra mecânica própria

### 3.1 Identidade

- **Emoção-alvo:** apreensão contida, melancolia, curiosidade cautelosa (Art Bible §2.2).
- **Uma frase:** *a Beira ainda se contém, mas está contando.*
- **Âncoras canônicas:** os encontros reais do Limiar — `ecos_perdidos` ("vozes que não terminam frases"), `fenda_calma` ("quieta por enquanto… desta vez"), `anomalia_menor`, `santuario_esquecido` e `marco_inscrito` (§4.1 e §4.1-bis do cânone). O nome narrativo *A Beira Contada* dá o verbo da regra.
- **O que só existe aqui:** a zona responde à violência do jogador. Matar perto de uma fenda é um ato com consequência visível.

### 3.2 Por que não a "Ficha de Ambiente" do Bestiário

O Bestiário propõe *Tributo da Hesitação*, *Laje que Esquece* (queda) e *Sopro de Névoa*. Recomendo **não** adotar como regra do Limiar:
- a queda de laje repete a identidade das **Escarpas Suspensas** (gravidade que hesita, beirada; `chefes.md` R13-A). Duas zonas com queda diluem as duas;
- punir quem fica parado é o que o combate já faz; não cria decisão nova;
- nenhuma das três tem âncora num encontro canônico do Limiar. A Fenda Calma tem.

### 3.3 Regra: **Fenda Calma que conta** [PROPOSTA] (id de mecânica `fenda_calma`)

**R-LB1. O que é.** Uma Fenda Calma é uma rachadura pequena no chão, com magenta abaixo do teto (instabilidade ambiente, Art Bible §4.3). Não é corpo: não bloqueia movimento nem projéteis. Não é atingível.

**R-LB2. Onde nasce.** Só nas salas de combate do Limiar, por modelo:

| Modelo | Fendas | Âncoras candidatas, em ordem (frações da sala) |
|---|---|---|
| `atrio` | 1 | (0,50; 0,62), (0,50; 0,34) |
| `emboscada` | 1 | (0,50; 0,62), (0,38; 0,55), (0,62; 0,55) |
| `combate_denso` | 2 | (0,38; 0,55), (0,62; 0,55), (0,50; 0,34) |
| `elite_guarda` | 1 | (0,50; 0,58), (0,50; 0,34) |
| `santuario_cura`, `altar_preco` | 0 | — (o santuário mostra uma **fenda tapada**, §10) |
| `camara_chefe` | 0 | — (arena aprovada em Chefes R2; ver OQ-LB3) |

- Cada fenda ocupa a 1ª âncora **válida**: a `≥ r_pilar + folga_entre_objetos_px` (92) do centro de cada pilar, a `≥ margem_seguranca_px` (180) da entrada e das portas, e a `≥ raio_pulso_px + 60` do ponto de entrada do jogador. Duas fendas da mesma sala ficam a `≥ 2 × raio_escuta_px` uma da outra; se não ficarem, a 2ª passa para a próxima âncora.
- Sem âncora válida, a fenda **não nasce** e sai o aviso de log `LB-FENDA-OMITIDA(sala, i)`. Não consome RNG: a posição depende só dos pilares já montados (fluxo `layout`, Câmaras R5-A). A ordem do fluxo não muda.

**R-LB3. Contagem.** Cada fenda tem `contagem` de 0 a `limiar_contagem` (3).
- Quando um inimigo morre (Vida ≤ 0 na varredura do Combate) com o centro a `≤ raio_escuta_px` (280) de uma fenda em estado `Calma`, a contagem sobe 1. Vale para morte por arma, Selo, Ultimate, status ou Maldição aliada.
- Se duas fendas escutam a mesma morte, conta só a mais próxima (empate: menor índice).
- **Não contam:** mortes causadas pelo próprio pulso de qualquer fenda (evita cadeia), lacaios limpos em massa pela queda de um chefe, a Maldição acuada do encontro de pacto.
- A contagem aparece no chão como **3 ramos** da rachadura que acendem um a um (magenta, L* ≤ 45). Sem número, sem texto.

**R-LB4. Despertar.** Ao chegar a `limiar_contagem`, a fenda entra em `Despertando`:
1. telégrafo `circulo` de raio `raio_pulso_px` (190), crescimento `borda_ao_centro`, preparo `preparo_fenda_s` (0,80 s), no canal de telégrafo (núcleo L* ≥ 88, Art Bible §4.5);
2. no disparo, **se houver ≥ 1 inimigo vivo na sala**, o pulso fere **todo corpo** no raio que não esteja invulnerável (esquiva/salto): inimigos comuns perdem `dano_fenda_inimigo_frac` (0,50) da Vida máxima; elites e o guarda perdem metade disso (`fator_fenda_elite` 0,50); o jogador e a Maldição aliada em campo sofrem `dano_fenda_jogador` (F-LB2);
3. **se não houver inimigo vivo** no disparo (fim da sala, ou entre ondas), a fenda se acalma sem pulso: o telégrafo se desfaz em fiapos e ninguém é ferido;
4. depois do disparo (ou do desfazer), a fenda vai a `Repouso` por `recarga_fenda_s` (6,0 s), com contagem 0, e não escuta mortes. Ao fim, volta a `Calma`.

**R-LB5. Uma de cada vez.** No máximo `max_fendas_despertando` (1) fenda em `Despertando` por sala. Uma 2ª que chegue ao limiar espera em `Cheia` (3 ramos acesos, sem telégrafo) até a 1ª entrar em `Repouso`, e então começa o próprio preparo.

**R-LB6. Abate pelo pulso.** Um inimigo morto pelo pulso conta abate no resumo da run, mas **não** dispara efeitos `ao_abater` do jogador: o golpe não é do jogador. **[a confirmar com `combate-nucleo.md`]**.

**R-LB7. Estados.**

| Estado | Entra quando | Sai para |
|---|---|---|
| `Calma` | montagem da sala; fim do `Repouso` | `Cheia` ou `Despertando` (contagem = limiar) |
| `Cheia` | contagem = limiar com outra fenda em `Despertando` | `Despertando` quando a outra entra em `Repouso` |
| `Despertando` | contagem = limiar e nenhuma outra despertando | `Repouso` (após o disparo ou o desfazer) |
| `Repouso` | fim de `Despertando` | `Calma` após `recarga_fenda_s` |
| `Apagada` | `camara_limpa` da sala | — (fim) |

**Por que esta regra** (pilares):
- **Profundidade:** o jogador escolhe onde matar. Levar um grupo para uma fenda com 2 ramos acesos e matar o 3º ali vira dano em área; matar sem olhar acorda a fenda ao seu lado. Lâmina corpo a corpo precisa sair do raio em 0,8 s (≈ 300 px a ~380 px/s: possível com folga); Ressonância à distância tem mais conforto e menos controle da posição das mortes.
- **Identidade:** "conta" vem de *A Beira Contada*; "quieta por enquanto… desta vez" vem do micro-texto canônico da Fenda Calma.
- **Ensino:** no `atrio` (1 onda, orçamento 3,0, 2–3 inimigos), a 3ª morte costuma ser a última: a fenda desperta e **se acalma sem pulso**. O jogador vê a regra inteira sem risco. Na `emboscada` (2 ondas), ela passa a disparar de verdade.
- **Modelo para os outros reinos:** a regra é dado (`mecanicas`, §11), tem estados explícitos, telégrafo ≥ 0,6 s e não consome RNG. Cada reino de A2 propõe a sua na mesma forma.

## 4. Fauna e encontros

### 4.1 Espécies

Ids do código; nomes aprovados em 2026-11-22. Atributos de partida do código (`bioma_fauna.gd:31-34`); dano comum `9`, guarda `17` (`:118`, índice 0). Padrões: IA R23-A (comum 2, guarda 3); detalhes novos são [PROPOSTA].

| Espécie (id) | Papel | Patamar | Classe / `custo_onda` | Vida · vel. | Papel no encontro |
|---|---|---|---|---|---|
| **Eco Perdido** (`eco_perdido`) | comum, `melee` | 1 | enxame · 1,0 | 34 · 150 | Horda. Ensina a podar e a ler o setor. Lacaio do chefe. |
| **Vulto Mudo** (`vulto_mudo`) | comum, `melee` | 2 | atirador · 1,5 [PROPOSTA: classe por custo, não por alcance] | 36 · 212 | Oportunista. Pune quem gasta a esquiva. Elegível a Maldição (R25-A). |
| **Fenda Errante** (`corvo_sineiro`) | comum, `ranged` | 2 | pesado · 2,0 (cânone: Fenda 2) | 43 · 150 | Atirador. Força o jogador a sair do lugar e a escolher alvo. |
| **Sentinela do Pórtico** (`sentinela_do_portico`) | guarda (elite fixo) | 3 | fora do orçamento | 104 · 150 | Ensaio do chefe: círculo, avanço e anel que os pilares cortam. |

O trio cobre as 3 classes (WV12 OK) e o mais barato custa 1,0 ≤ `orcamento_base` 3 (WV4 OK).

**Fauna exclusiva (emenda fauna exclusiva, 2026-11-24).** Regra do usuário: nenhum monstro, arte ou variação aparece em dois reinos. Auditoria do Limiar:
- **Fenda Errante** é exclusiva do Limiar. O id `fenda_errante` e o atlas `assets/art/runtime/fenda_errante/` saem do Observatório (lá entra o Ponteiro Solto) e passam a ser só desta espécie, que hoje roda com o id `corvo_sineiro` (troca de id = história de programação). O id `corvo_sineiro` sai de uso.
- **Eco Perdido** é o único Eco do Alpha: o Eco Fraturado (Observatório) e o Eco do Veio (Garganta) saem. **Vulto Mudo** é o único quadrúpede canino: o Mastim (Fendas) sai. **Sentinela do Pórtico** é a única "sentinela" de pedra entre os guardas: a das Escarpas vira o Íbex de Basalto.
- O texto do Bestiário que leva Anomalias Menores desgarradas ao Limiar (`bestiario-oficial.md` l.129) deixa de valer para o Alpha: nenhuma Anomalia Menor entra nas ondas do Limiar (pedido ao narrative-director).
- Pilar(es): Identidade, Rejogabilidade — Evidência de conclusão: grep dos 9 `reino-*.md` e de `bioma_fauna.gd` sem id, nome exibido ou atlas de fauna em dois reinos.

### 4.2 Padrões (≥ 2 por espécie)

| Espécie | # | Padrão | Forma | `condicao` | `preparo_s` | `dano_mult` | Leitura e resposta |
|---|---|---|---|---|---|---|---|
| Eco Perdido | 1 | *Ceifa* (código `strike`) | setor | `sempre` | 0,66 | 1,00 | braço-lâmina se afasta do tronco; atravessar o arco com esquiva pune pelas costas |
| | 2 | *Último Arrasto* — investida curta [PROPOSTA] | retangulo | `longe` (> 220 px) | 0,50 | 0,85 | fecha distância; esquiva lateral |
| Vulto Mudo | 1 | *Bote de Penumbra* (código `lunge`) | retangulo | `sempre` | 0,48 | 1,00 | torso rente ao chão; esquiva perpendicular deixa a derrapagem exposta |
| | 2 | *Giro Mudo* — golpe giratório [PROPOSTA] | circulo | `perto` (≤ 120 px) | 0,65 | 1,10 | pune quem cola; sair do raio |
| Fenda Errante | 1 | *Eco Duplo* (código `eco_duplo`) | 2 disparos | `sempre` | 0,66 | 1,00 | o segundo disparo repete o primeiro com atraso: esquivar o eco, não só o tiro |
| | 2 | *Leque de Três* [PROPOSTA] | setor | `perto` (≤ 260 px) | 0,82 | 0,90 | pune quem se aproxima em linha reta |
| Sentinela do Pórtico | 1 | *Pisada no Limiar* (código `quake`) | circulo | `sempre` | 0,82 | 1,00 | **vínculo com a regra:** se uma fenda em `Calma` estiver dentro do círculo, a contagem dela sobe 1 [PROPOSTA] |
| | 2 | *Avanço do Pórtico* [PROPOSTA] | retangulo | `longe` (> 260 px) | 0,70 | 1,10 | para ao tocar pilar (como o chefe, R5.2) |
| | 3 | *Anel do Pórtico* — assinatura (IA R24-A) | anel + 6 projéteis | `sempre` | 0,95 | 0,80 (proj.) | os pilares bloqueiam os projéteis: abrigar-se atrás de um pilar |

Todos têm `preparo_s ≥ 0,40` e, dentro de cada espécie, forma diferente (IA R23-A.2). A escolha é determinística (R23-A.1). Dano final: `round(dano_base × dano_mult × dmg_mult(0))` com `dmg_mult(0) = 1,00`.

**Nota:** o Bestiário dá *Ceifa* com `0,45 s`; o código tem `0,66 s`. Fica o código (mais legível na zona que ensina).

**Profundidade da Sentinela:** a *Pisada* acorda fendas contra o jogador; o jogador pode atrair a Sentinela para uma fenda com 2 ramos e ficar fora do raio, e o pulso fere a própria Sentinela (25% da Vida máxima com `fator_fenda_elite`).

### 4.3 Matriz de ondas por orçamento (F1-A das Câmaras, `d` 0, `t` 1)

`orçamento = (3 + 0,9 × p + 0,5 × 0) × k_modelo`. Composição sorteada no fluxo `ondas` (Câmaras R6-A). Exemplos ilustrativos, não fixos.

| Camada | Sala | `p` | Orçamento por onda | Ondas | Inimigos por onda | Composições possíveis (exemplos) | Fendas |
|---|---|---|---|---|---|---|---|
| 0 | `atrio` | 0 | 3,00 | 1 | 2–3 | 3 Ecos · Eco + Fenda Errante · 2 Vultos | 1 (ensino) |
| 1 | `emboscada` | 1 | 2,93 (× 0,75) | 2 (+1) | 2 | Eco + Vulto · 2 Ecos · Fenda Errante; a 2ª nasce com ≤ 1 vivo, a 300 px | 1 |
| 1 | `santuario_cura` | 1 | — | 0 | — | pacífica (cura 40%) | 0 |
| 2 | `combate_denso` | 2 | 6,24 (× 1,30) | 2 | 4–5 | 2 Ecos + Vulto + Fenda Errante · 3 Ecos + Vulto + Eco | 2 |
| 2 | `altar_preco` | 2 | — | 0 | — | pacífica (barganha, Portas R14-A) | 0 |
| 3 | `elite_guarda` | 3 | onda 1: 4,56 (× 0,80); última: guarda + 2,85 (× 0,50) | 2 | 3–4; depois guarda + 2 | Eco + Vulto + Eco · depois Sentinela + 2 Ecos | 1 |
| 4 | `camara_chefe` | 4 | — | — | chefe + ≤ 3 lacaios | Soberano; Convergência invoca até 2 Ecos (teto 3 vivos) | 0 |

Teto de 9 por onda nunca é batido no Limiar (WV5 sem aviso). A Vida de cada inimigo leva `+5%` por `p` (IA): Eco na sala de elite `34 × 1,15 = 39`.

## 5. Chefe — Anomalia Maior, chamada de **Soberano do Limiar**

**Identidade.** "Anomalia Maior" é **o que a criatura é** (categoria canônica). "Soberano do Limiar" é **o título** que os Portadores lhe dão (nomes §2.1, decisão do usuário). A soberania é sobre um limiar, não sobre um povo. Epíteto: *o que Guarda Sem Ser Chamado*. A silhueta mantém os cristais abertos sobre a cabeça; o texto diz "cristais", nunca "coroa". Isso fecha a OQ3 de `chefes.md`: não há dois chefes no Limiar.

**Ficha (Chefes R1, F8-A, F7-A).** `id = soberano_do_limiar` · Patamar 4 ("Chefe de Zona") · Vida `round(700 × 1,00 × 1,00) = 700` · raio 45 px · andar 162 px/s · armadura total · `fator_empurrao_chefe = 0,12` · imune a imobilização · `pactuavel = true` (presente em todas as opções de Chefes R9-A).

**Os 4 padrões (Chefes R5, sem mudança).** Ciclo fixo `0 → 1 → 2 → 3 → 0` (R4).

| # | Id | Nome exibido [PROPOSTA de chave] | Forma | Preparo | Exec. | Recarga F1 / F2 | Dano | Extra |
|---|---|---|---|---|---|---|---|---|
| 0 | `garra_veu_rasgado` | *Garra do Véu Rasgado* | setor 165 px, 78,46° | 0,50 s | 0,167 s | 1,00 / 0,60 s | 16 | engaja a ≤ 180 px |
| 1 | `irrupcao_limiar` | *Irrupção do Limiar* | retangulo 144 × 414 px | 0,60 s | 0,40 s | 1,25 / 0,75 s | 18 | 675 px/s; para em pilar; **padrão de arena** |
| 2 | `pulso_soberania` | ~~*Pulso de Soberania*~~ → *Pulso do Pórtico* [PROPOSTA] | anel 210 px | 0,60 s | 0,20 s | 1,50 / 0,90 s | 15 + 12 projéteis de 12 | empurrão 900 px/s; vãos de 30° |
| 3 | `convergencia_fenda` | *Convergência da Fenda* | circulo 225 px + tracejado 420 px | 0,70 s | 0,20 s | 1,75 / 1,05 s | 14 | puxão 75 px; invoca ≤ 2 Ecos (teto 3) |

O id do padrão 2 não muda; só a chave de tradução (`chefes.md` emenda Alpha: golpes com "Soberania" ganham nome novo). Todos os preparos ≥ 0,4 s de telégrafo.

**Fase 2 (R7, `limiares_fase = [0,50]`).** Em `Vida ≤ 350`: `TransicaoFase` de 30 passos, invulnerável, pulso repulsor sem dano de 240 px (afasta 120 px). Depois: andar `× 1,15` (186,3 px/s), recargas `× 0,60`, **preparos iguais**. `variante_f2`: nenhuma no reino 0 (o chefe que ensina não muda de forma). Leitura: rachaduras do torso e dos cristais com magenta contínuo; passos deixam rastro curto de tinta (CH-V3).

**Arena (Chefes R2; Câmaras R14-A: "o Limiar mantém as 4 pedras, convertidas a frações").** Sem sorteio. `ArenaDef limiar_arena`:

| Campo | Valor |
|---|---|
| `forma` | `retangular` |
| tamanho | 1920 × 1080 (a câmara do chefe usa a `ArenaDef`, sem escala) |
| `obstaculos` | 4 pilares de 51 px em (0,203; 0,278), (0,797; 0,278), (0,203; 0,694), (0,797; 0,694) = (390; 300), (1530; 300), (390; 750), (1530; 750) |
| `spawn_jogador` / `spawn_chefe` | (0,500; 0,861) = (960; 930) / (0,500; 0,264) = (960; 285) |
| `mecanicas` | nenhuma periódica; os pilares são a mecânica (R13-A.7) |
| `pontos_fracos` | `{gatilho: irrupcao_bate_pilar, efeito: exposto}` — 1,5 s, dano × 1,25, recarga 12 s **[a confirmar em Chefes: acrescenta efeito ao AC-CH-06]** |
| `camera_zoom_arena` | 1,12 (código `CAMERA_ZOOM_ORIGINAL`) |

```
   +--------------------------------------------------+
   |  (névoa alta abre em círculo — CH-V2)            |
   |      [P]                                [P]      |  P = pilar 51 px
   |                     (S)                          |  S = Soberano (960; 285)
   |                                                  |
   |                    · · ·                         |  centro livre: telégrafos
   |      [P]                                [P]      |
   |                     (J)                          |  J = jogador (960; 930)
   +--------------------------------------------------+
```

Leitura tática: o pilar é ao mesmo tempo **escudo** (bloqueia os 12 projéteis do Padrão 2) e **armadilha para o chefe** (a Irrupção para nele e abre o `exposto`). O puxão da Convergência arrasta para o centro, longe dos pilares. A Fase 2 testa se o jogador ainda usa os pilares com recargas menores.

**Desfecho (R9, R9b).**
- **Lâmina, Ressonância** (ou Pactos com chefe não pactuável): `Morto` em `s + 37`; credita `frag_chefe(0) = 2` (Economia F3-A: `1 + 1`) (corrigido em 2026-11-29); câmaras emitem `camara_limpa(4, chefe)`; abrem-se **2 portais** (reino 1 e reino 2).
- **Pactos:** `Subjugado` → escolha. **Pactuar:** 0 Fragmentos, registra o pacto com a Primordial `soberano_do_limiar`, dissolve em luz de Osso. **Exorcizar:** `+2` Fragmentos (corrigido em 2026-11-29), abate e `cura_ao_abater`. Depois, os mesmos 2 portais. "Abandonar run" fica desabilitado em `Subjugado`.
- **Espólios (R11-A):** `{fragmentos}` + `{registro: CODEX_ANOMALIA_MAIOR_LIMIAR}` ("Anomalia Maior — chamada de Soberano do Limiar"). Os itens do código "Elo de Ouro Partido" e "Selo do Juramento Subjugado" saem: sem consumidor, e "Selo" é reservado (nomes §4.2).

## 6. Atmosfera e camadas

**Paleta (`RegionPaletteDef limiar`)** — Art Bible §4.1 e §4.4:

| Chave | Valor proposto | Origem | Código hoje |
|---|---|---|---|
| `fundo` | `#18202A` (sombra do Limiar) | §4.4 | `#0E101A` |
| `chao` | `#343C4A` (Ardósia, chão) | §4.1 | `#1D212B` |
| `nevoa` | `#6F8494` | §4.4 | — |
| `acento` | `#E0259C` usado raro e pequeno (fendas) | §4.4: "magenta raro e pequeno" | **`#E3B23C` (Dourado de Rito)** |
| `borda` | `#2B3240` | §4.1 | `#383B46` |
| `perigo` | família magenta do telégrafo | §4.5 | — |
| `seguro` | `#B8C4CE` (luz difusa) | §4.4 | — |

**Achado:** o acento dourado do código viola o Art Bible §4.1 ("Dourado de Rito: nada da Beira comum"). O dourado fica para escolhas, portas e elite. Contrato para a programação (não editado aqui).

**Camadas (Art Bible §6.3), conteúdo do Limiar:**

| # | Camada | Conteúdo no Limiar | Movimento |
|---|---|---|---|
| 1 | Fundo / teto de névoa | 3 faixas chapadas `#6F8494` → `#8A9BA8` → `#B8C4CE`; sem horizonte com depressão ou centro (§6.5) | deriva lateral lenta |
| 2 | Névoa distante | lajes suspensas e arcos sem topo, meio engolidos; traço 1,5 px falhado | paralaxe leve |
| 3 | Parede / borda traseira | muros de pedra erodida, arcos sem destino, estátuas **sem cabeça** | fixo |
| 4 | Chão de combate | lajes cinza-azuladas, rachaduras escuras ramificadas só nas bordas; miolo ≤ 2 tons; **Fendas Calmas** (R-LB1) | fixo; ramos acendem |
| 5 | Objetos (y-sort) | pilares (3 px), marcos de patrulha, blocos caídos no flanco | fixo |
| 6 | Personagens | Ecos (névoa clara sem acento), Vultos e Fenda Errante (magenta nu) | — |
| 7 | Telégrafo | canal próprio, 0% de grading | — |
| 8 | Primeiro plano | mancha de tinta ≤ 15% da tela nos cantos inferiores + névoa de borda | deriva lenta |
| — | Partículas | fiapos de névoa horizontais rasantes **nas bordas**; poeira fria suspensa no ar (Limiar = "suspenso"); nunca sobre o miolo | baixa densidade |
| — | Luz | difusa, sem direção, `#B8C4CE`; feixes pintados ≤ 20% de opacidade em diagonal fora do chão (§4.4.3); cada camada mais funda escurece um pouco (§4.4.5) | — |

**Densidade (§6.4):** combate — miolo 0 decorativos, borda 70–80% dos objetos, ≤ 1 fragmento narrativo; chefe — borda com metade disso.

**Implementação (APIs):**
- `TileMapLayer` para chão e paredes: sourced em `docs/engine-reference/godot/deprecated-apis.md` (substitui `TileMap`, um nó por camada).
- `NOT SOURCEABLE — Light2D, CanvasModulate, CanvasLayer e Parallax2D não estão em docs/engine-reference/godot/`. A escolha fica com o technical-artist depois de conferir a referência.
- Partículas: a referência só registra `restart(keep_seed)` (`modules/rendering.md`). `NOT SOURCEABLE — o nó de partículas 2D e suas propriedades não estão em docs/engine-reference/godot/`.
- Glow: processa antes do tonemapping no 4.6+ (`modules/rendering.md`). O brilho magenta das fendas deve ser validado em captura com essa ordem.

**Orçamento:** partículas e névoa de borda dentro do orçamento de máquinas modestas (Padrão Alpha §7). Meta numérica **NOT ASSESSED**: sem perfil medido; pedir ao technical-artist.

## 7. Música e ambiência

**Estados e trocas:**

| Momento | Música | Ambiência | Gancho de áudio |
|---|---|---|---|
| Entrada no reino (meio do wipe) | tema de exploração do Limiar: drone frio, cordas longas, sino distante e abafado | vento baixo, pano úmido arrastando longe | `limiar_entrada` |
| Sala pacífica / limpa | exploração | idem; no santuário, o vento para na soleira | — |
| 1ª onda nasce | camada de combate entra (percussão seca, pulsos graves) em ≤ 1 compasso | ambiência cai 6 dB | `limiar_combate_inicio` |
| Fenda: ramo acende | — | estalo de pedra fria, curto | `fenda_conta` |
| Fenda: `Despertando` | — | inspiração grave crescente (0,8 s) | `fenda_desperta` |
| Fenda: pulso / desfaz | — | golpe surdo / suspiro | `fenda_pulso`, `fenda_acalma` |
| Última morte da sala | camada de combate sai em 2 s; nota de resolução | volta a ambiência | `limiar_combate_fim` |
| Sala de elite | combate com camada extra de metais graves | — | `limiar_elite` |
| Chefe `Surgindo` | tema do Soberano (chefes CH-A1) | ferro e ozônio, elos que retinem | `chefe_surgimento` |
| `TransicaoFase` | corte seco de 0,5 s; volta com tempo mais denso | — | `chefe_transicao_furia` |
| `Subjugado` | música cai a um drone | silêncio quase total | `chefe_subjugado` |
| Abatido / portal | resolução; fôlego (Art Bible §2.9) | vento abre | `chefe_derrotado`, `portal_reino` |

**Implementação:** dois `AudioStreamPlayer` no bus `Music` com troca por `Tween` em `volume_db` e um pool de `AudioStreamPlayer` no bus `SFX` (padrões sourced em `modules/audio.md`). Camadas sincronizadas no mesmo compasso: `NOT SOURCEABLE — streams interativos/sincronizados não estão em docs/engine-reference/godot/modules/audio.md`.

## 8. Eventos e segredos (≥ 3 tipos)

| # | Tipo | Nome | Onde | Gatilho | Efeito | Âncora |
|---|---|---|---|---|---|---|
| E1 | evento de combate | **Anomalia Desgarrada** [PROPOSTA] | `emboscada` ou `combate_denso` | `chance_desgarrada` (0,25) por run, sorteada com 1 real extra **no fim** do fluxo `ondas` da sala (consumo fixo) | 1 `anomalia_menor` (espécie do Veio) entra na última onda; não sai do orçamento; zumbido elétrico em dois tempos antes de nascer | cânone: `anomalia_menor` tem peso 1 no Limiar; Bestiário: "desgarradas alcançam o Limiar"; prenuncia o ramo do Veio |
| E2 | nó de lore | **Marco Inscrito** | monólito do `atrio` (Câmaras R5b-A) | Interagir | revela `lore_beira_marco_inscrito` no Codex (registro, sem número novo) | cânone: `encounter_beira_marco_inscrito` (Limiar, `lore_node`) |
| E3 | alívio | **Santuário Esquecido** | `santuario_cura` | entrar | cura 40% (Câmaras R12); fenda tapada visível (§10) | cânone: `encounter_beira_santuario_esquecido` |
| E4 | encontro de pacto (só Pactos) | **Vulto acuado** | ver OQ-LB1 | sorteio do Vínculo (V6) | Maldição acuada; espécie do reino: `vulto_mudo` (R25-A) | `vinculo-e-pactos.md` V4–V7 |
| S1 | segredo | **Eco que Não Termina a Frase** [PROPOSTA] | borda do `atrio` ou da `emboscada` | `chance_eco_quieto` (0,20) por run, 1 real extra no fim do fluxo `sala` do reino (consumo fixo) | um Eco não hostil na borda. Se o jogador fica `≤ 160 px` dele por 3 s **sem atacar**, ele se desfaz e concede **Eco Ouvido**: a próxima Fenda Calma do reino começa com contagem 1, e sai `registro` no Codex. Se for atacado, some sem nada | cânone: `encounter_beira_ecos_perdidos` (`safe`: "nada os segue") |
| S2 | segredo | **Laje Suspensa** [PROPOSTA] | `elite_guarda`, atrás de um prop de flanco | caminhar sobre a laje que flutua mais baixa que as outras | revela no Codex a entrada `registro: LIMIAR_LAJE` e acende 1 ramo extra de luz na fenda da sala (só visual) | Art Bible §2.2 "suspenso" |

- E1 e S1 pedem consumo novo em fluxos existentes: **contrato pedido a `rng-com-seed.md`** (R3-A/R7-A) antes de implementar.
- O Eco Ouvido dá recompensa com impacto ligado à regra da zona (anti-superficialidade), sem mexer na Economia.

## 9. Layout e pacing

### 9.1 Grafo do reino (Run R3-A, fixo)

```
                 [6] Câmara dos Quatro Pilares (chefe, c4)
                              |
                 [5] Pórtico Sem Arco (elite_guarda, c3)
                       /              \
   [3] Salão dos Ecos (combate_denso)   [4] Laje das Amarras (altar_preco)   c2
                       \              /
   [1] Passagem das Lajes (emboscada)   [2] Santuário Esquecido (santuario)  c1
                       \              /
                 [0] Átrio do Marco (atrio, c0)  <- entrada do reino
```

Nomes de sala [PROPOSTA] (chaves `ROOM_LIMIAR_<i>_NAME`); hoje o Limiar usa os nomes genéricos de `mapa_masmorra.gd` ("Átrio da Fenda", "Altar do Pacto Sombrio" etc.). "Altar" pressupõe culto (nomes §4.5): vira **Laje das Amarras**.

### 9.2 Leitura espacial por sala

- **Átrio do Marco (c0):** entrada embaixo, portas no alto. Marco de patrulha no flanco esquerdo (halo de clareza). A fenda fica no eixo entre entrada e portas: o jogador passa por ela. Linha de visão aberta: 2–4 pilares.
- **Passagem das Lajes (c1):** 3–5 pilares formam corredores; emboscada nasce a 300 px. A fenda no meio vira ponto de decisão: puxar a 2ª onda para ela.
- **Santuário Esquecido (c1):** fonte no centro, 2 pilares fixos, névoa para na soleira. Silêncio.
- **Salão dos Ecos (c2):** 2 fendas simétricas, 3–5 pilares. O pico de fauna; o jogador alterna as fendas.
- **Laje das Amarras (c2):** altar no centro; borda média; sem combate.
- **Pórtico Sem Arco (c3):** duas bases de pilar sem o arco entre elas no fundo (ausência). Fonte de respiro (20%) usável depois de limpa. A Sentinela na última onda.
- **Câmara dos Quatro Pilares (c4):** §5.

### 9.3 Gráfico de intensidade (Câmaras F5-A)

```
5 |                                   ####
4 |               ####      ####      ####
3 |       ####    ####      ####      ####
2 | ####  ####    ####      ####      ####
1 | ####  ####    ####      ####      ####    (ramo pacífico: c1 = 0–1, c2 = 1)
  +---------------------------------------------
    c0    c1      c2        c3        c4   -> portal -> c0 do reino 1 ou 2
  10-25s 15-35s  25-60s    30-60s   60-150s
```

- `t_reino ≈ Σ t_sala + 5 × t_transição` ≈ **2,5–4 min** (o mais curto da run: Vida 700 do chefe e orçamentos baixos).
- Rotas: **combate** (c1 emboscada + c2 denso) ≈ pico 4 duas vezes antes da elite; **respiro** (santuário + altar) ≈ curva quase plana até a elite. A escolha de rota é a primeira decisão de risco da run.
- A regra da zona sobe a intensidade **dentro** da sala sem mudar o orçamento: c0 ensina (pulso que se desfaz), c1 mostra o primeiro pulso real, c2 dá duas fendas, c3 junta a Sentinela à regra.

## 10. Narrativa ambiental e checagem do Lore Freeze

**Princípio (Art Bible §6.5):** o lugar mostra marcas de uso, nunca a história de alguém.

| Sala | Fragmento (1 por sala de combate, na borda) | Lê-se como |
|---|---|---|
| Átrio do Marco | marco de patrulha gasto, marcas fundas ilegíveis | alguém patrulhava aqui; não se sabe quem |
| Passagem das Lajes | sulcos paralelos de garra na névoa baixa, rentes às quinas | o Vulto passa por aqui |
| Santuário Esquecido | pedras recolocadas com argamassa mais clara; **uma fenda tapada**; pano dobrado sobre uma pedra | alguém manteve isto de pé e tapou uma fenda — a mesma que conta lá fora |
| Salão dos Ecos | pegadas rasas de tinta que evaporam antes do calcanhar | os Ecos andam sem chegar |
| Laje das Amarras | anel de pedra gasto ao redor da laje central, sem símbolo | algo foi preso aqui por um tempo |
| Pórtico Sem Arco | duas bases sem o arco; estátua sem cabeça de cada lado | uma passagem que não leva a lugar nenhum |
| Câmara dos Quatro Pilares | anel de **cristais** rachados no piso; névoa que abre em círculo | a Anomalia Maior se fixou aqui desde o Rasgo |

**Checagem do Lore Freeze (v1.0)** — itens deste reino:

| Item | Fonte | Risco | Resolução neste GDD |
|---|---|---|---|
| "Ruptura do Limiar" como evento | Bestiário (Eco, Vulto, Soberano); códex | inventa evento nomeado | vira **o Rasgo** (nomes §4.10) |
| "Rei Sem Povo do Pórtico", "Coroa da Inquebrantável", coroa | Bestiário (Soberano) | realeza | *o que Guarda Sem Ser Chamado*; *Cristais Inquebrantáveis* (nomes §2.1) |
| "guardião anterior às muralhas da Academia" | Bestiário | figura histórica pré-Academia | "Anomalia que se fixou no Limiar desde o Rasgo" |
| "anel de selos dourados rachados"; espólio "Selo do Juramento Subjugado" | Bestiário; `arvore_dos_reinos.gd:64` | "Selo" que sugere contenção resolvida (Inviolável VII) | anel de **cristais**; espólio vira `registro` |
| Subtítulo "As Lajes do Primeiro Juramento" | `arvore_dos_reinos.gd:55` | insinua evento fundador | **"As Lajes Suspensas"** [PROPOSTA] |
| Fivela "da 1ª Turma"; Mestre Halvar reconhece; "madrugada da Ruptura" | Bestiário (Eco, loot) | Mestre ligado a evento e a um morto identificável | **sai** do jogo; decisão do narrative-director (OQ-LB5) |
| "Colar de Amarra Rompida" com insígnia de Pactos; "Iniciado anterior falhou" | Bestiário (Vulto, loot) | forma de Doutrina em ruína da Beira e pertence de Iniciado morto (Art Bible §6.5) | **sai** do jogo; decisão do narrative-director |
| Fala de entrada "que a lâmina honre o juramento" | `catalogo_campanha.gd:35` | não é Lore Freeze; fala de uma Doutrina só | "A Beira observa em silêncio. Ela ainda está contando." [PROPOSTA; 50 caracteres] |
| Fenda Calma que conta | este GDD | nova entidade? | não: comportamento de uma fenda (termo canônico), sem cosmologia. Linha a registrar: *Fenda Calma — fenômeno — fenda estreita no ar que fica quieta até que mortes por perto a despertem.* `Canon level: Under Review` |
| Anomalia Desgarrada, Marco Inscrito, Santuário Esquecido, Eco quieto | cânone §4.1/§4.1-bis | — | todos de encontros canônicos do Limiar |
| Fundo, horizonte, estátuas | Art Bible §6.5 | Cratera, rostos, heráldica, Doutrinas | sem depressão nem centro; estátuas sem cabeça; sem brasão; sem formas de Doutrina |
| Cidade da Cratera | LORE §2 | — | não aparece |

**Resultado:** **OK condicionado** — passa se as 4 trocas de texto acima forem aplicadas pelos donos (narrative-director no Bestiário e códex; programação nos catálogos). Revisão do CD: **pendente** (não executada por este agente).

## 11. Dados — `RegionDef limiar`

Campos de `conteudo-orientado-a-dados.md` R1-A; valores deste GDD. Ids de dado; textos em chaves (R7-A).

(emenda Alpha, 2026-11-24) Id de dado `limiar_da_beira` (decisão 6 da revisão final); o id `limiar` do código vira migração na story-015. As conexões usam os slugs novos.

```
RegionDef limiar_da_beira               # era: limiar (emenda Alpha, 2026-11-24)
  ordem              = 0                 # profundidade derivada = 1
  tier               = 1
  d / a              = 0 / 0             # Run R10-A
  hp_mult / dmg_mult = 1.00 / 1.00       # Run F4-A
  fragmentos_chefe   = 2                 # era 1; Economia F3-A (corrigido em 2026-11-29); faixa 1–3
  paleta             = &"limiar"         # RegionPaletteDef, §6
  camera_zoom_sala   = 1.12
  posicao_arvore     = Vector2(0.50, 0.86)
  conexoes           = [&"floresta_dos_sussurros", &"veio_instavel"]   # era colina_raizes_profundas (emenda Alpha, 2026-11-24)
  mecanicas          = [&"fenda_calma"]  # novo id registrado (Conteúdo R8)
  arena_chefe        = &"limiar_arena"   # ArenaDef, §5
  chefe              = &"soberano_do_limiar"
  comuns             = [&"eco_perdido", &"vulto_mudo", &"corvo_sineiro"]
  guarda             = &"sentinela_do_portico"
  modelos_sala       = [atrio, emboscada, santuario_cura, combate_denso, altar_preco, elite_guarda, camara_chefe]
  camadas            = 5
  arena_escala       = 1.00
  props              = [&"marco_patrulha", &"bloco_laje", &"estatua_sem_cabeca", &"base_de_arco"]
  chaves             = REGION_LIMIAR_NAME | REGION_LIMIAR_SUBTITLE | REGION_LIMIAR_HINT
```

**`FendaCalmaTuning`** [PROPOSTA] (`assets/data/tuning/fenda_calma_tuning.tres`; contrato pedido ao Conteúdo):

| Campo | Inicial | Faixa segura | O que quebra fora dela |
|---|---|---|---|
| `limiar_contagem` | 3 | 2–5 | < 2: dispara toda hora; > 5: quase nunca no Limiar |
| `raio_escuta_px` | 280 | 220–360 | > 360: fendas da mesma sala disputam mortes |
| `raio_pulso_px` | 190 | 150–240 | > 240: Lâmina não sai a tempo |
| `preparo_fenda_s` | 0,80 | 0,60–1,20 | < 0,60: viola o mínimo de mecânica (Chefes R13-A.3) |
| `dano_fenda_inimigo_frac` | 0,50 | 0,30–0,70 | > 0,70: a fenda limpa a sala sozinha |
| `fator_fenda_elite` | 0,50 | 0,25–1,00 | 1,00: o guarda cai em 2 pulsos |
| `dano_fenda_jogador_base` | 8 | 5–12 | > 12: maior que um golpe comum do reino (9) |
| `recarga_fenda_s` | 6,0 | 4,0–10,0 | < 4: duas despertadas por onda |
| `max_fendas_despertando` | 1 | 1–2 | 2: dois telégrafos de fendas no mesmo instante |
| `fendas_por_modelo` | 1/1/2/1 | 0–3 | > 2 em salas de 2880 px: miolo poluído |
| `chance_desgarrada` / `chance_eco_quieto` | 0,25 / 0,20 | 0–0,5 | > 0,5: deixa de ser evento |

### 11.1 Fórmulas

**F-LB1. Contagem.** `contagem' = min(limiar_contagem, contagem + Σ morte_k)`, com `morte_k = 1` se `dist(inimigo_k, fenda) ≤ raio_escuta_px`, a fenda é a mais próxima entre as que escutam e a morte não veio de pulso; senão 0. Faixa: 0–5.

**F-LB2. Dano do pulso.**
`dano_inimigo = round(vida_max × dano_fenda_inimigo_frac × (fator_fenda_elite se elite ou guarda, senão 1))`
`dano_jogador = round(dano_fenda_jogador_base × dmg_mult(r))`

| Variável | Tipo | Faixa | Fonte |
|---|---|---|---|
| `vida_max` | int | 30–60 (Limiar) | `EnemyDef` × `hp_mult` × (1 + 0,05 p) |
| `dmg_mult(r)` | float | 1,00 no Limiar | Run F4-A |
| saída `dano_inimigo` | int | 15–30 comum; 7–15 elite/guarda (Limiar) | — |
| saída `dano_jogador` | int | 5–12 | — |

**Exemplos.** Eco no `combate_denso` (`p` 2): `vida_max = round(34 × 1,10) = 37` → `round(37 × 0,50) = 19` (o Eco fica com 18). Sentinela na elite (`p` 3): `round(104 × 1,15) = 120` → `round(120 × 0,50 × 0,50) = 30`. Jogador: `round(8 × 1,00) = 8` — abaixo do golpe de um Eco (9): a fenda pune, mas não mata quem a lê.

**F-LB3. Pulsos esperados por sala (alvo de playtest).** `pulsos ≈ floor(mortes_perto / limiar_contagem)`, menos 1 se a última morte da sala fecha a contagem. Átrio com 3 inimigos: 0 pulsos efetivos (ensino). Salão dos Ecos com ~9 mortes e 2 fendas: 1–3 pulsos.

## 12. Edge Cases

- **Última morte fecha a contagem:** a fenda desperta, chega ao disparo sem inimigo vivo e se desfaz sem dano (R-LB4.3). Se uma onda nascer durante o preparo, o pulso dispara normalmente (há inimigo vivo no disparo).
- **`camara_limpa` com fenda em `Despertando` ou `Cheia`:** todas vão a `Apagada` no mesmo passo; o telégrafo é cancelado sem dano.
- **Jogador em esquiva no disparo:** invulnerável, não sofre o pulso (como qualquer telégrafo).
- **Jogador morre pelo pulso:** é morte comum (`jogador_morreu`); a recusa de morte, se houver, vale como para qualquer dano.
- **Morte simultânea de 2 inimigos, a 3ª e a 4ª contagem:** a contagem satura em 3; a sobra se perde.
- **Pulso mata um inimigo dentro do raio de outra fenda:** não conta (R-LB3, evita cadeia).
- **Duas fendas cheias ao mesmo tempo:** a de menor índice desperta; a outra espera em `Cheia` (R-LB5).
- **Lacaios da Convergência:** não há fenda na arena; se a OQ-LB3 mudar isso, os lacaios limpos pela queda do chefe não contam.
- **Maldição acuada no raio do pulso:** não é ferida e sua morte não conta [a confirmar com Vínculo].
- **Maldição aliada no raio:** sofre `dano_jogador` como o jogador; pode ficar Exausta (Maldições R9).
- **Sentinela pisa numa fenda em `Repouso`:** não conta (só `Calma` escuta).
- **Fenda sem âncora válida:** não nasce, aviso `LB-FENDA-OMITIDA`; a sala segue jogável. No Salão dos Ecos com 5 pilares, a 2ª fenda pode faltar: aceito, com telemetria.
- **Anomalia Desgarrada e o trio de custo:** ela não sai do orçamento nem conta para WV12; morte dela conta para a fenda.
- **Eco Ouvido sem fenda restante no reino:** se expira ao sair do reino; não passa para o reino seguinte.
- **Pactos pactua o Soberano:** 0 Fragmentos de chefe; a renda do Limiar fica só nas portas.
- **Hitstop:** a contagem e os timers da fenda só andam em passos vivos.

## 13. Dependencies

| Sistema | Direção | O que este GDD usa / pede | Precisa citar este GDD? |
|---|---|---|---|
| `run-e-regioes.md` | upstream | `d`, `t`, `a`, filhos, `hp_mult`, `dmg_mult`, `frag_chefe`, grafo R3-A | sim (Cross-References) |
| `camaras-e-ondas.md` | upstream | modelos, F1-A, layout R5-A, arena R14-A; **pede:** montar fendas depois dos pilares, estado `Apagada` no `camara_limpa` | sim |
| `chefes.md` | upstream | R1–R11, R13-A.7; **pede:** confirmar o `exposto` por pilar; nome exibido do padrão 2 | sim |
| `ia-de-inimigos-e-elites.md` | upstream | R23-A/R24-A; **pede:** padrões 2/3 desta tabela, vínculo da *Pisada* com a fenda | sim |
| `combate-nucleo.md` | upstream | varredura de mortes; **pede:** abate por pulso sem `ao_abater` (R-LB6) | sim |
| `telegrafos.md` | upstream | forma `circulo` para a fenda | sim |
| `conteudo-orientado-a-dados.md` | upstream | `RegionDef`, `ArenaDef`, `RegionPaletteDef`; **pede:** id `fenda_calma` no registro R8 e `FendaCalmaTuning` | sim |
| `rng-com-seed.md` | upstream | **pede:** consumo fixo de 1 real no fim de `ondas` (E1) e de `sala` (S1) | sim |
| `maldicoes.md` / `vinculo-e-pactos.md` | upstream | `vulto_mudo` elegível (R25-A); encontro de pacto (V4–V7); OQ-LB1 | sim |
| `economia-de-fragmentos.md` | upstream | `fragmentos_chefe` = ~~1~~ 2 | não (só dado) |
| `hud.md` | downstream | barra de chefe com 1 entalhe | não |
| Art Bible / Pipeline visual | upstream | paleta, camadas; **pede:** acento sem dourado | sim (art-director) |
| Bestiário / códex | downstream | trocas de texto do §10 | sim (narrative-director) |
| GDDs dos reinos 1–8 | downstream | usam este documento como modelo | sim |

## 14. Acceptance Criteria

- **AC-LB-01 (R-LB2):** **GIVEN** o `atrio` do Limiar montado com pilares que não ocupam (0,50; 0,62), **WHEN** a sala monta, **THEN** nasce 1 fenda em (0,50; 0,62) em `Calma`, contagem 0, sem consumir nenhum fluxo do RNG.
- **AC-LB-02 (R-LB2):** **GIVEN** um pilar a menos de `r_pilar + 92 px` de todas as âncoras de uma fenda, **WHEN** a sala monta, **THEN** a fenda não nasce e sai 1 aviso `LB-FENDA-OMITIDA`.
- **AC-LB-03 (R-LB3, F-LB1):** **GIVEN** uma fenda em `Calma` e um Eco morto a 250 px dela, **WHEN** a varredura roda, **THEN** a contagem passa a 1; um Eco morto a 300 px não muda nada.
- **AC-LB-04 (R-LB3):** **GIVEN** duas fendas a 200 px e 260 px de uma morte, **WHEN** conta, **THEN** só a de 200 px sobe 1.
- **AC-LB-05 (R-LB4):** **GIVEN** contagem 2 e 2 inimigos vivos, **WHEN** um morre no raio, **THEN** a fenda entra em `Despertando`, o telégrafo `circulo` de 190 px dura 48 passos e no disparo o inimigo vivo no raio perde 50% da Vida máxima e o jogador no raio perde 8.
- **AC-LB-06 (R-LB4.3):** **GIVEN** contagem 2 e 1 inimigo vivo, **WHEN** ele morre no raio e nenhuma onda nasce em 48 passos, **THEN** a fenda se desfaz sem dano e entra em `Repouso`.
- **AC-LB-07 (R-LB4.4):** **GIVEN** uma fenda que acabou de disparar, **WHEN** um inimigo morre no raio nos 360 passos seguintes, **THEN** a contagem não sobe; no passo 361 a fenda está em `Calma`.
- **AC-LB-08 (R-LB5):** **GIVEN** duas fendas que chegam a 3 no mesmo passo, **WHEN** resolvem, **THEN** a de menor índice desperta, a outra fica em `Cheia` sem telégrafo e só começa o preparo quando a 1ª entra em `Repouso`.
- **AC-LB-09 (R-LB3, R-LB6):** **GIVEN** um pulso que mata um Eco dentro do raio de outra fenda e o jogador com `cura_ao_abater`, **WHEN** a varredura roda, **THEN** o abate soma 1 no resumo, a cura não é aplicada e a outra fenda não conta.
- **AC-LB-10 (Edge):** **GIVEN** uma fenda em `Despertando`, **WHEN** a sala emite `camara_limpa`, **THEN** a fenda vai a `Apagada` no mesmo passo e ninguém é ferido.
- **AC-LB-11 (§4.2):** **GIVEN** a Sentinela executando *Pisada no Limiar* com uma fenda em `Calma` dentro do círculo, **WHEN** o golpe dispara, **THEN** a contagem da fenda sobe 1; com a fenda em `Repouso`, não sobe.
- **AC-LB-12 (§4.1, WV12):** **GIVEN** o `RegionDef limiar` de fábrica, **WHEN** a validação roda, **THEN** o trio tem custos 1,0 / 1,5 / 2,0, o guarda é exclusivo e não há erro WV12, IA9, IA10 nem CH1.
- **AC-LB-13 (§4.3):** **GIVEN** a seed fixa de teste, **WHEN** o `combate_denso` do Limiar compõe as ondas, **THEN** são 2 ondas, cada uma com custo ≤ 6,24 e ≤ 9 inimigos, só com os 3 comuns.
- **AC-LB-14 (§5):** **GIVEN** a câmara do chefe do Limiar, **WHEN** monta, **THEN** os 4 pilares de 51 px, o jogador e o Soberano ficam nas frações da `ArenaDef limiar_arena`, a Vida é 700, `limiares_fase = [0,50]` e não há fenda na arena.
- **AC-LB-15 (§5, Economia F3-A):** **GIVEN** uma run de Lâmina que abate o Soberano, **WHEN** termina o hitstop, **THEN** credita 2 Fragmentos (corrigido em 2026-11-29) e abrem 2 portais (reino 1 e reino 2); numa run de Pactos que pactua, credita 0 e abre os mesmos 2 portais.
- **AC-LB-16 (§6):** **GIVEN** o `RegionPaletteDef limiar`, **WHEN** a checagem de paleta roda (Art Bible §8.5), **THEN** nenhuma cor de ambiente é o Dourado de Rito `#E3B23C`.
- **AC-LB-17 (Visual, BLOCKING):** **GIVEN** o jogo rodando no Limiar, **WHEN** se captura cada camada da §6 no átrio e na arena, **THEN** as capturas ficam em `production/qa/evidence/` e mostram névoa só no topo e nas bordas, miolo do chão limpo e telégrafo da fenda com núcleo visível sobre o chão.
- **AC-LB-18 (Playtest):** **GIVEN** 3 jogadores sem tutorial, **WHEN** terminam o Limiar, **THEN** ≥ 2 descrevem a regra da fenda com as próprias palavras e ≥ 1 provoca um pulso de propósito.
- **AC-LB-19 (Lore Freeze):** **GIVEN** os textos do Limiar (códex, Bestiário, chaves de tradução), **WHEN** se busca "Ruptura" como evento, "Coroa", "Rei Sem Povo", "Selo do Juramento", "Primeiro Juramento" e "Halvar", **THEN** não há ocorrência fora de histórico.

## 15. Open Questions

1. **OQ-LB1 — Onde fica o encontro de pacto no Limiar?** `vinculo-e-pactos.md` V6 usa `indices_encontro = [1, 2]` da sequência linear do MVP; na árvore, o índice 2 é o **santuário** (pacífico) e V4 exige câmara de combate. `maldicoes.md` R25-A diz que o encontro é o `altar_preco`. Opções: (a) índice 1 (`emboscada`) só; (b) `altar_preco` (4) com a acuada; (c) as duas. Dono: Vínculo e pactos. ~~Recomendo (b): a Laje das Amarras ganha função, e a emboscada continua emboscada.~~ **Fechada (emenda Alpha, 2026-11-24, decisão 2):** o encontro de pacto fica numa câmara de combate comum do reino 0 (nunca o santuário). O altar fica só como barganha (Vida por bênção rara) e se chama **Altar do Preço** [PROPOSTA]; a Laje das Amarras é a sala dele. O id de modelo `altar_preco` é da Run.
2. **OQ-LB2 — Regra da zona: alternativas.** Se o usuário recusar a Fenda Calma: (A) **Eco Inacabado** — todo inimigo morto deixa por 1,2 s um eco que repete o último golpe, a menos que o jogador o atravesse; mais pressão, menos escolha; (B) a *Ficha de Ambiente* do Bestiário (queda de laje), que colide com as Escarpas. Recomendo manter a Fenda Calma.
3. **OQ-LB3 — Fendas na arena do chefe?** Duas fendas fora do eixo dariam um 2º vínculo ao chefe (os Ecos da Convergência morrendo perto delas). Chefes R13-A.5 pede 1 vínculo por chefe e o Limiar já usa os pilares. Recomendo **não** no Alpha.
4. **OQ-LB4 — Classe do Vulto Mudo.** As classes de custo dizem "atirador 1,5", mas o Vulto é corpo a corpo. Proponho ler as classes como **custo**, não como papel. Divergência à parte: `conteudo-orientado-a-dados.md` R1-A dá `custo_onda` como `int 1–6`; `camaras-e-ondas.md` usa `1,0 / 1,5 / 2,0`. Um dos dois precisa mudar.
5. **OQ-LB5 — Loot narrativo do Bestiário** (Fivela da 1ª Turma, Colar de Amarra Rompida): sair, ou virar algo anônimo? Decisão do narrative-director.
6. **OQ-LB6 — Vida do chefe:** Chefes F8-A multiplica pela `hp_mult(r)`; Run F4-A diz que chefes não multiplicam. No Limiar dá 700 nos dois casos; nos reinos 1–8 não. Resolver antes dos GDDs de A2. **Fechada (emenda Alpha, 2026-11-24, decisão 1):** `vida_chefe = vida_base × hp_mult(reino)`, com a `hp_mult` da Run F4-A como única fonte. Limiar: 700.
7. **OQ-LB7 — Contratos de RNG** de E1 e S1 (1 real fixo no fim de `ondas` e de `sala`): aceitos pelo `rng-com-seed.md`, ou usar um fluxo novo?
8. **OQ-LB8 — Orçamento de partículas e névoa:** meta de desempenho por camada **NOT ASSESSED**; pedir ao technical-artist com perfil numa máquina modesta.

---

## Modelo para os GDDs de reino 1–8

Cada `design/levels/reino-<id>.md` segue estas seções, nesta ordem: cabeçalho (Status, ordem, `d`/`t`/`a`, fontes, código lido) e linha `Pilar(es)`; 1 Summary; 2 Overview (confirmado × proposta); 3 Identidade e regra própria (regra com estados, telégrafo ≥ 0,6 s, sem RNG ou com contrato, tabela de knobs); 4 Fauna (tabela de espécies com classe de custo, padrões ≥ 2/3, matriz por orçamento com a F1-A do reino); 5 Chefe (ficha, 4 padrões, Fase 2, `ArenaDef` com ASCII, ponto fraco, desfecho, espólios); 6 Atmosfera (paleta contra o Art Bible, 8 camadas + partículas + luz, APIs sourced ou NOT SOURCEABLE); 7 Música e ambiência (tabela de momentos e ganchos); 8 Eventos e segredos (≥ 3 tipos, âncora canônica de cada um); 9 Layout e pacing (grafo, leitura por sala, gráfico de intensidade); 10 Narrativa ambiental e Lore Freeze (tabela de risco → resolução, veredito); 11 Dados (`RegionDef`, tuning da regra, fórmulas com exemplo); 12 Edge Cases; 13 Dependencies (com "precisa citar?"); 14 Acceptance Criteria (GIVEN/WHEN/THEN, com 1 visual e 1 playtest); 15 Open Questions.
