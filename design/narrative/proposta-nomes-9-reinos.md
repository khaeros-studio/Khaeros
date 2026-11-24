# Proposta de nomes — os 9 reinos do Alpha, seus chefes e a fauna

> **Data:** 2026-11-22 · **Autor:** creative-director (subagente) · **Status:** [PROPOSTA] — nada foi alterado no código, nos assets nem no repo Khaeros.
> **Origem:** decisão do usuário (2026-11-22): o Alpha tem **9 reinos**. Isso substitui, para regiões, chefes e fauna, a coluna "Future Lore" de `design/art/asset-specs/mapa-renomeacao-canonica.md`.
> **Canon level de todas as linhas novas:** Under Review. Quem registra no repo Khaeros é o usuário.
> **Pilar(es):** Identidade — **Evidência de conclusão:** as linhas da §5 registradas no repo Khaeros; grep dos nomes retirados (§1–§3) sem ocorrência em `src/`, `assets/data*` e `design/` fora de histórico.
> **Fontes do cânone:** `KHAEROS_COMPILADO_MESTRE_001-017.md` (World Bible §7–§10; Nº 012 Invioláveis I–VII e Ashkar; Nº 017 §2.1–2.4 As Quatro Grandes Regiões; Nº 018 §3–§7 Rasgo e eras); `GDD_Expedicoes_Beira.md` §1.1, §4.1-ter, itens 15 e 17; `GDD_CombatBible_CoreLoop_Tradicoes.md` (Espreitador da Névoa, Golem de Raízes); `LORE_Sombra_Muda_e_Cidade_da_Cratera.md` §2; `GDD_Sistemas_Campus.md` §1 (Ranks).

## 0. Princípios usados

1. **Nenhum país, Doutrina, Mestre, filosofia ou cosmologia nova** (Lore Freeze v1.0). Cada reino é um **tipo de região que o cânone já tem** — Zona de Beira, Terras Cicatrizadas, Floresta dos Sussurros —, nunca um território político.
2. **Nada sobreviveu com nome próprio** ao Rasgo (Nº 018 §3): nenhum reino antigo, rei, fundador ou cidade nomeada. Por isso os nomes são **descritivos e anônimos** e o vocabulário de realeza sai.
3. **Mudar o mínimo:** nome que não tem risco fica. Quando dá, o nome novo mantém a palavra do id do asset (`devorador`, `pesadelo`, `vigia`, `grilhoes`, `fenda`), para a arte e as pastas continuarem reconhecíveis.
4. **Usar primeiro as criaturas do cânone** antes de inventar.

---

## 1. Os 9 reinos

| Ordem | Nome atual | **Nome proposto** | Âncora canônica (1 linha) | O que muda no conceito |
|---|---|---|---|---|
| 0 | O Limiar da Beira | **Limiar da Beira** (cânone; narrativo: *A Beira Contada*) | `BEIRA_LIMIAR`, Inviolável II | Nada no nome. O texto do códex troca "Ruptura do Limiar" por **o Rasgo** (termo canônico, Nº 018 §4): não houve um evento chamado "Ruptura". |
| 1 | Colina das Raízes Profundas | **Floresta dos Sussurros** (nome canônico, sem invenção) | Nº 017 §2.4; zona jogável do Vertical Slice; Nº 018 §5: rasgo preso num estado intermediário | O tom sai de "floresta apodrecida" e passa a ser **silêncio com sussurros sobrepostos**. Os esporos viram pólen que carrega ecos. O perigo é a desorientação, não a podridão. A fauna passa a ser a do cânone (Espreitador da Névoa, Golem de Raízes). O Santuário do Sussurro do cânone pode virar a câmara de alívio deste reino. |
| 2 | Veio Instável | **Veio Instável** (cânone; narrativo: *As Profundezas*) | `BEIRA_VEIO_INSTAVEL` | Nada no nome. A fauna passa a usar o pool canônico do Veio (§3). |
| 3 | Fosso das Cinzas | **Fornalha Morta** [PROPOSTA] | Terras Cicatrizadas (Nº 017 §2.1): "poeira que paira em pontos fixos do ar", objetos que envelhecem fora do ritmo | Uma forja anônima onde um rasgo cresceu mais rápido que o Primeiro Selamento. **A cinza fica parada no ar** e o fogo envelheceu num instante. Sai a ideia de "mestres ferreiros jurados", porque "Mestre" é termo do cânone. Ficam ferreiros sem nome. |
| 4 | Costa Abissal | **Margem Alagada** [PROPOSTA] | Zonas de Beira (Nº 017 §2.3): "som que chega antes da imagem", física que hesita; *margem* = *beira* | **Não é mar.** É uma baixada interior alagada sobre um rasgo ativo. A água sobe e desce no **pulso do Fluxo**, não da lua. As mecânicas de maré e correnteza ficam. Os píeres e faróis viram passarelas e marcos de pedra de quem tentou atravessar. |
| 5 | Escarpas da Copa Quebrada | **Escarpas Suspensas** [PROPOSTA] | Zonas de Beira (Nº 017 §2.3): "gravidade que hesita por um segundo" | **Rejeito a "Cidade-Bastião caída"** (§4.1). O reino é um penhasco onde rochas e árvores petrificadas ficaram suspensas no ar. As ondas sísmicas e a beirada letal ficam, e a gravidade hesitante justifica as duas. |
| 6 | Santuário Partido | **Observatório Despedaçado** [PROPOSTA] (já é o nome do ambiente no Bestiário) | Inviolável IV (Domínio Emprestado) + Nº 018 §6: "diferentes tentativas de reforçar ou terminar a contenção, nenhuma documentada com nome" | É a ruína de **uma dessas tentativas anônimas**: alguém tentou impor um Domínio sobre uma Zona de Beira inteira, e o empréstimo venceu. Sai "Santuário", porque no cânone Santuário é o nó de alívio onde a Beira afrouxa e não pode nomear o lugar mais hostil. Sai "a ambição da Ordem": a tentativa fica sem autor. |
| 7 | Fendas Cinzentas | **Fendas Cinzentas** [PROPOSTA — nome mantido] | Terras Cicatrizadas (Nº 017 §2.1): "fendas que não erodem", paleta pálida e esmaecida | O subtítulo "Fosso-Prisão Antigo" vira **Pátio dos Monolitos**. Os monolitos foram erguidos na Era da Ruína Imediata, por sobreviventes anônimos, para segurar **uma criatura, não o Colapso**. Não há instituição carcerária: sai o "carcereiro". |
| 8 | Terras Baldias Subterrâneas | **Garganta da Beira** [PROPOSTA] | Zonas de Beira (Nº 017 §2.3) + Nº 018 §5: o ponto onde um rasgo desceu terra adentro e **nunca desacelerou** | É a Zona de Beira mais funda do Alpha. **Não é a Cidade da Cratera** nem um enclave (§4.8). Sai "Abismo dos Selos" (§4.2). Evitei "Beira Profunda" porque se confunde com *As Profundezas*, o nome narrativo do Veio. |

**Nota sobre a palavra "reino".** O cânone diz que nenhum *reino* sobreviveu ao Rasgo (Nº 018 §3), então chamar as zonas de "reinos" dentro da ficção puxa para a realeza. A recomendação é manter "reino" só como **rótulo de interface e de produção** e usar "**zona**" no texto in-world (códex, falas, gravuras). Alternativa: renomear a UI para "Árvore das Nove Zonas". **Decisão do usuário.**

**Decisão de CD registrada nesta proposta:** o item 15 do `GDD_Expedicoes_Beira.md` ("a expedição algum dia vira 3 regiões?") fica respondido para este projeto: sim, 9 zonas, todas de **tipos** de região já canônicos. O modelo de 2 regiões do repo Khaeros continua valendo para o jogo de navegador.

---

## 2. Chefes

| Reino | Chefe atual | **Nome proposto** | Nota |
|---|---|---|---|
| Limiar da Beira | Soberano do Limiar | **Soberano do Limiar** — título da **Anomalia Maior** do Limiar | ver §2.1 |
| Floresta dos Sussurros | Devorador da Coroa de Espinhos | **Devorador de Sussurros** [PROPOSTA] | Uma Anomalia que criou raízes na clareira e se alimenta do eco das vozes. Sai "Coroa". O id `devorador_*` continua. |
| Veio Instável | Guardião do Rito | **Guardião do Rito** (cânone) | O nome fica. A divergência do kit é assunto do GDD de Chefes, fora deste documento. O epíteto do Bestiário, "a Lei do Hexagrama Perpétuo", vira **"o Hexagrama que Não Cede"**, porque os Invioláveis são chamados de "Leis" no cânone. |
| Fornalha Morta | Colosso de Cinza | **Colosso de Cinza** [PROPOSTA — mantido] | Sem risco. Aparentado com o Baluarte de Cinza, já aprovado. |
| Margem Alagada | Leviatã da Maré Morta | **Serpente da Maré Errante** [PROPOSTA] | "Leviatã" é nome mitológico. O corpo modular de 32 m lê bem como serpente. "Maré Errante" porque a maré segue o pulso do Fluxo. |
| Escarpas Suspensas | Vigia da Coroa Partida | **Vigia das Escarpas** [PROPOSTA] | Sai "Coroa". O id `vigia_*` continua. Os seis olhos ficam só no visual, sem ligação declarada com as Seis Vozes. |
| Observatório Despedaçado | Arconte da Fenda | **Credor da Fenda** [PROPOSTA] | "Arconte" carrega mitologia alheia. *Credor*: a realidade cobrando o Domínio Emprestado ("todo empréstimo vence", Inviolável IV). É o que restou do empréstimo, não uma pessoa. Os golpes "Cântico da Ruptura" e "Requiém" passam a **"Cântico da Fenda"** e **"Cobrança"** (tiram o tom litúrgico e o termo "Ruptura"). |
| Fendas Cinzentas | Tirano Quebra-Grilhões | **Quebra-Grilhões** [PROPOSTA] | Sai "Tirano" (realeza/império). O nome vira um epíteto do que ele fez: partiu as correntes dos monolitos. |
| Garganta da Beira | Pesadelo das Fendas Subterrâneas | **Pesadelo da Garganta** [PROPOSTA] | Mais curto, sem "Vazio". O id `pesadelo_*` continua. |

### 2.1 Limiar: Anomalia Maior **e** Soberano do Limiar — a relação

**Proposta:** "Anomalia Maior" é **o que a criatura é** (categoria canônica). "Soberano do Limiar" é **o título** que os Portadores dão à Anomalia Maior que domina o Limiar. O precedente é canônico: o próprio *Guardião do Rito* é "função/título, não biografia" (World Bible §8).

- Encaixa na linha de cânone das Maldições já proposta ("toda Maldição já foi Anomalia"; as Primordiais consentem "depois de medir forças com o Portador e escolhê-lo"). **A luta de chefe é essa medição de forças.** Pactuada, a Anomalia Maior vira a Maldição Primordial que o projeto já chama de Soberano do Limiar.
- **O GDD de Chefes não quebra:** id `soberano_do_limiar`, HUD "Soberano do Limiar", 4 padrões, Fase 2 e a escolha pactuar/exorcizar ficam como estão. Só o **códex** ganha a linha "Anomalia Maior — chamada de Soberano do Limiar".
- **Fecha a OQ3 de `chefes.md`:** não há dois chefes sorteados no Limiar. A Anomalia Maior *é* o chefe. Isso também concorda com o cânone, que tem uma "anomalia maior" no pool do Veio: existem várias Anomalias Maiores, e só a do Limiar tem título.
- **"Soberano" sem realeza:** a soberania é sobre um limiar (eco do Inviolável III, O Limiar Provado), não sobre um povo. Para isso, saem do texto:
  - o epíteto "o Rei Sem Povo do Pórtico", que vira **"o que Guarda Sem Ser Chamado"**;
  - a passiva "Coroa da Inquebrantável", que vira **"Cristais Inquebrantáveis"**. A silhueta de cristais sobre a cabeça fica; o texto diz "cristais abertos", não "coroa";
  - a origem "guardião anterior às muralhas da Academia, durante a Ruptura", que vira "Anomalia que se fixou no Limiar desde o Rasgo". A versão antiga sugeria uma figura histórica pré-Academia, perto demais de "não criar Mestres";
  - o "anel de selos dourados rachados", que vira "anel de cristais rachados" (ver §4.2).

---

## 3. Fauna (36 espécies)

Legenda: **C** = cânone · **M** = Maldição já aprovada pelo usuário (registro pendente em `proposta-canone-maldicoes.md`) · **P** = [PROPOSTA] · ★ = guarda (elite).

| Reino | Atual | **Proposto** | Tipo | Motivo |
|---|---|---|---|---|
| Limiar | Eco Perdido | Eco Perdido | C | — |
| Limiar | Vulto Mudo | Vulto Mudo | M | — |
| Limiar | Corvo Sineiro | **Fenda Errante** | C | Inimigo canônico do Limiar, com o mesmo padrão (`eco_duplo`). Sai do Santuário e volta para o reino de origem no cânone. |
| Limiar ★ | Sentinela do Pórtico | Sentinela do Pórtico | P | Mantido. |
| Floresta | Rastejador de Espinho | **Espreitador da Névoa** | C | Encontro canônico de aquecimento da floresta. A Investida Furtiva bate com o `lunge`. |
| Floresta | Esporo Errante | Esporo Errante | P | Mantido; visual de pólen-eco. |
| Floresta | Louva-Raízes | Louva-Raízes | P | Mantido. |
| Floresta ★ | Tronco Espinhoso | **Golem de Raízes** | C | Encontro canônico intermediário da floresta. O Punho de Pedra bate com o `quake`. Pode reaproveitar a arte do Tronco. |
| Veio | Anomalia Menor | Anomalia Menor | C | A "dobradiça" canônica entre as duas regiões. |
| Veio | Espreitador da Fenda | Espreitador da Fenda | M | Ver §4.7. |
| Veio | Escaravelho Geodo | **Estilhaço Vivo** | C | Pool canônico do Veio. |
| Veio ★ | Condutor de Veio | **Anomalia do Veio** | C | Pool canônico do Veio; o leque à distância combina com a criatura. |
| Fornalha | Brasa Errante | Brasa Errante | P | Mantido. |
| Fornalha | Cinzeiro Faminto | Cinzeiro Faminto | P | Mantido. |
| Fornalha | Salamandra da Forja | Salamandra da Forja | P | Mantido; é um animal real. |
| Fornalha ★ | Baluarte de Cinza | Baluarte de Cinza | M | — |
| Margem | Afogado da Maré | **Afogado da Margem** | P | Tira o mar. |
| Margem | Medusa Abissal | **Água-Viva do Pulso** | P | "Medusa" é nome mitológico. |
| Margem | Eremita das Cracas | **Eremita de Lodo** | P | Cracas são marinhas. |
| Margem ★ | Colosso de Craca | **Casco de Lodo** | P | Tira o mar e evita um segundo "Colosso". |
| Escarpas | Gárgula de Escarpa | **Rapina de Escarpa** | P | "Gárgula" pressupõe arquitetura religiosa. |
| Escarpas | Atirador de Lasca | Atirador de Lasca | P | Mantido. |
| Escarpas | Abutre Basáltico | Abutre Basáltico | P | Mantido. |
| Escarpas ★ | Sentinela Hexagonal | **Sentinela de Basalto** | P | O hexagrama é a assinatura do Guardião do Rito. |
| Observatório | Fenda Errante | **Eco Fraturado** | P | A Fenda Errante voltou ao Limiar. Entra na família canônica dos Ecos. |
| Observatório | Acólito Fraturado | **Astrolábio Errante** | P | "Acólito" pressupõe ordem religiosa. É um instrumento do observatório que ganhou movimento. |
| Observatório | Serafim Estilhaçado | **Prisma Partido** | P | "Serafim" é figura religiosa (§4.4). |
| Observatório ★ | Coro Fraturado | Coro Fraturado | P | Nome mantido. O epíteto "o Eco das Cinco Vozes" vira **"o Eco que Não Concorda"**: "cinco vozes" sugere uma das Seis Vozes perdida, e isso mexe no Inviolável V. |
| Fendas | Flagelado de Ferro | Flagelado de Ferro | P | Mantido. |
| Fendas | Arremessador de Elo | Arremessador de Elo | P | Mantido. |
| Fendas | Mastim dos Grilhões | Mastim dos Grilhões | P | Mantido. |
| Fendas ★ | Carcereiro Acorrentado | **Carcaça Acorrentada** | P | Sai a instituição carcerária (§1, reino 7). |
| Garganta | Larva do Vazio | **Eco do Veio** | C | Criatura canônica sem uso. *Veio* também quer dizer filão subterrâneo: um Eco que desceu pelos veios até a Garganta. Sai "Vazio". |
| Garganta | Olho Escavador | Olho Escavador | P | Mantido. |
| Garganta | Verme-Lanterna | Verme-Lanterna | P | Mantido. |
| Garganta ★ | Oráculo do Abismo | **Sineiro Cego** | P | "Oráculo" implica profecia. Liga-se aos Sinos da arena. O nome "Sineiro" ficou livre com a saída do Corvo. |

**Resultado:** criaturas do cânone em uso passam de 3 para **8** (Eco Perdido, Fenda Errante, Anomalia Menor, Estilhaço Vivo, Anomalia do Veio, Espreitador da Névoa, Golem de Raízes, Eco do Veio). Isso cobre **todas** as criaturas canônicas disponíveis. O Bestiário (`design/world/bestiario-oficial.md`) terá de mover a ficha da Fenda Errante para o Limiar e tirar a frase "correntes arrastam exemplares ao Veio".

---

## 4. Riscos do Lore Freeze (§9.3) — resolução

1. **Realeza e império** (Soberano, Tirano, Coroa, "Rei Sem Povo"). Saem: Tirano, as três "Coroas" (Devorador, Vigia, Copa), "Rei Sem Povo" e "Coroa da Inquebrantável". **Fica só "Soberano"**, redefinido como soberania sobre um limiar (§2.1). "Cidade-Bastião caída" está rejeitada por três motivos: o cânone proíbe nomear uma Cidade-Bastião (o teste de Lore Freeze do repo Khaeros falha); os Bastiões existem justamente porque o Rasgo não os alcançou (Nº 018 §5), e a queda de um seria um evento macro novo; o Alpha não precisa disso.
2. **Nomes com "Selo" que resolveriam o Inviolável VII.** Regra proposta: "Selo" fica reservado ao **Selo do jogador** (círculo e Ultimate), ao **Selamento/Selo Inacabado** do cânone e ao **Selo de Enclave** (moeda). Nenhum objeto de cenário se chama Selo nem "sela" uma entidade com sucesso, porque isso sugere que a contenção pode ser terminada. Trocas: "Abismo dos Selos" sai junto com o nome do reino; "Selos Antigos" vira **Âncoras de Pedra**; "Corrente dos Selos Antigos" vira **Corrente das Âncoras**; o golpe "Ruptura dos Selos" vira **Ruptura das Âncoras**; o "anel de selos dourados" do Soberano vira anel de cristais.
3. **"Luz Sagrada".** Vira **Luz Estável**: frestas onde o Fluxo fica estável, como na Floresta (Nº 018 §5). Não há divindade no cânone. A fé popular é em "Aquele Que Segurou o Mundo", e ninguém pede que Ele *aja*.
4. **Serafim.** Sai; vira **Prisma Partido** (§3). Hierarquia angélica é cosmologia nova.
5. **"Altar Primordial" e "Vazio".** "Altar" pressupõe culto; "Primordial" colide com a **Maldição Primordial**, família da Sombra Muda e segredo do romance. O altar vira **Laje Central** (ou "câmara de quatro pilares", como no GDD de Chefes). "Vazio" sugere um plano cósmico que o cânone não tem. Trocas: "Tentáculos do Vazio" vira **Tentáculos da Fenda**; "Leque do Vazio Subterrâneo" vira **Leque da Garganta**; "Larva do Vazio" sai (§3).
6. **Mar e Leviatã.** **Não há mar no Alpha.** A Costa vira **Margem Alagada**, uma baixada interior sobre um rasgo, com maré do Fluxo. Isso evita fixar geografia macro (um litoral pressupõe mapa de continente, lacuna congelada na World Bible §7). Leviatã vira **Serpente da Maré Errante**.
7. **Espreitador da Fenda × Espreitador da Névoa.** Os dois ficam, como **família**: "Espreitador" é um tipo de Anomalia emboscadora, com DNA visual comum (aparece e some, ataca de lado). *da Névoa* vive na Floresta; *da Fenda* vive no Veio. A semelhança deixa de ser confusão e vira coerência. Assim não é preciso renomear a Maldição aprovada.
8. **Cidade da Cratera.** Nenhum dos 9 reinos é a Cratera. O cânone a põe "além de todas as regiões, fora de qualquer expedição jogável" (LORE §2), e ela **fica além da Garganta da Beira**, como Future Lore. A Garganta não tem traços lilás, cratera, enclave nem relação com a maldição primordial. Nenhum texto do Alpha cita a Cratera.
9. **Ranks D–Cataclísmico × Graus.** No cânone, "Grau" é dos **Portadores** (Exame de Grau; Calouro → Iniciado → Veterano → Candidato à Cátedra). "Grau Especial" ainda lembra uma obra de terceiros. Proposta:
   - criaturas usam só **Patamar 1–4**, que o Bestiário já usa. "Grau Especial" vira **"Patamar 4 — Chefe de Zona"**;
   - os ranks em letra (C+, A+, S, Cataclísmico) saem de texto e rótulos. A dificuldade do reino aparece como **Profundidade 1–9**, coerente com a Beira: quanto mais fundo, mais perto da beira;
   - o número de nível pode continuar nos dados.
10. **"Ruptura" como evento** (códex: "A Ruptura do Limiar", "Vestígio esvaziado pela Ruptura"). Não é ponto da §9.3, mas tem o mesmo risco: inventa um evento histórico nomeado. Vira **o Rasgo**. Como golpe ("Ruptura do Veio", "Ruptura de Pressão"), "ruptura" é só um verbo e pode ficar.

---

## 5. Linhas de cânone prontas para registro

Formato: *Nome — tipo — definição.* `Canon level: Under Review`. Todas são [PROPOSTA].

### Reinos (zonas)
- **Floresta dos Sussurros** — já canônica (Nº 017 §2.4). Acréscimo: *zona 1 da run de Iniciados; sua clareira de raízes é território do Devorador de Sussurros.* `Canon level: Under Review`
- **Fornalha Morta** — Terras Cicatrizadas — *forja sem nome onde um rasgo cresceu antes do Primeiro Selamento; a cinza paira imóvel no ar.* `Canon level: Under Review`
- **Margem Alagada** — Zona de Beira — *baixada interior alagada sobre um rasgo; a água sobe e desce no pulso do Fluxo, não da lua.* `Canon level: Under Review`
- **Escarpas Suspensas** — Zona de Beira — *penhascos onde a gravidade hesita; rochas e árvores petrificadas pairam sobre o vazio de ar.* `Canon level: Under Review`
- **Observatório Despedaçado** — Zona de Beira — *ruína de uma tentativa sem autor de impor um Domínio sobre a Beira; o empréstimo venceu.* `Canon level: Under Review`
- **Fendas Cinzentas** — Terras Cicatrizadas — *fendas que não erodem ao redor de monolitos que sobreviventes anônimos ergueram para conter uma criatura.* `Canon level: Under Review`
- **Garganta da Beira** — Zona de Beira — *ponto onde um rasgo desceu terra adentro sem desacelerar; não é a Cidade da Cratera.* `Canon level: Under Review`

### Chefes
- **Soberano do Limiar** — título — *nome que os Portadores dão à Anomalia Maior que domina o Limiar; pactuada, é Maldição Primordial.* `Canon level: Under Review`
- **Devorador de Sussurros** — Anomalia (chefe) — *Anomalia enraizada numa clareira da Floresta que se alimenta do eco das Seis Vozes.* `Canon level: Under Review`
- **Colosso de Cinza** — Anomalia (chefe) — *corpo de forja, ferro e cinza fundidos no instante em que a Fornalha Morta envelheceu.* `Canon level: Under Review`
- **Serpente da Maré Errante** — Anomalia (chefe) — *criatura segmentada que emerge e afunda no ritmo do pulso da Margem Alagada.* `Canon level: Under Review`
- **Vigia das Escarpas** — Anomalia (chefe) — *sentinela de pedra com seis olhos imóveis que domina as Escarpas Suspensas.* `Canon level: Under Review`
- **Credor da Fenda** — Anomalia (chefe) — *o que restou de um Domínio Emprestado que venceu; cobra de quem entra no Observatório.* `Canon level: Under Review`
- **Quebra-Grilhões** — Anomalia (chefe) — *criatura que partiu as correntes dos monolitos das Fendas Cinzentas e ficou.* `Canon level: Under Review`
- **Pesadelo da Garganta** — Anomalia (chefe) — *entidade escavadora do fundo da Garganta da Beira; regenera sob a areia fendida.* `Canon level: Under Review`

### Família e termos
- **Espreitador** — família de Anomalias — *emboscadores que somem e reaparecem; variantes da Névoa (Floresta) e da Fenda (Veio).* `Canon level: Under Review`
- **Patamar 1–4** — escala de ameaça das criaturas — *substitui ranks em letra e "Grau Especial"; Grau é só dos Portadores.* `Canon level: Under Review`
- **Âncoras de Pedra** — objeto de cenário — *pilares antigos que prendem uma criatura à superfície por um tempo; não são Selos.* `Canon level: Under Review`
- **Luz Estável** — fenômeno — *frestas onde o Fluxo fica estável e protege; não tem origem divina.* `Canon level: Under Review`

### Fauna nova ou mantida sem cânone (uma linha cada)
- **Sentinela do Pórtico** — guarda do Limiar; pedra animada que defende as lajes da entrada. `Canon level: Under Review`
- **Esporo Errante** — Floresta; pólen vivo que carrega fragmentos de eco. `Canon level: Under Review`
- **Louva-Raízes** — Floresta; predador de raiz que golpeia com braços dobrados. `Canon level: Under Review`
- **Brasa Errante** — Fornalha; centelha que não se apagou quando a forja envelheceu. `Canon level: Under Review`
- **Cinzeiro Faminto** — Fornalha; monte de cinza que se move e esmaga. `Canon level: Under Review`
- **Salamandra da Forja** — Fornalha; réptil que vive no calor residual. `Canon level: Under Review`
- **Afogado da Margem** — Margem; vestígio de quem tentou atravessar a baixada. `Canon level: Under Review`
- **Água-Viva do Pulso** — Margem; criatura translúcida que pulsa com o Fluxo. `Canon level: Under Review`
- **Eremita de Lodo** — Margem; carapaça de lodo endurecido que avança devagar. `Canon level: Under Review`
- **Casco de Lodo** — guarda da Margem; massa blindada de lodo e pedra. `Canon level: Under Review`
- **Rapina de Escarpa** — Escarpas; ave de pedra que mergulha da altura. `Canon level: Under Review`
- **Atirador de Lasca** — Escarpas; dispara lascas de rocha suspensa. `Canon level: Under Review`
- **Abutre Basáltico** — Escarpas; ave de basalto que ataca em rasante. `Canon level: Under Review`
- **Sentinela de Basalto** — guarda das Escarpas; atirador de pedra em posto fixo. `Canon level: Under Review`
- **Eco Fraturado** — Observatório; Eco partido pelo Domínio vencido. `Canon level: Under Review`
- **Astrolábio Errante** — Observatório; instrumento do observatório que ganhou movimento. `Canon level: Under Review`
- **Prisma Partido** — Observatório; cristal que refrata e dispara em leque. `Canon level: Under Review`
- **Coro Fraturado** — guarda do Observatório; vozes sobrepostas que nunca concordam. `Canon level: Under Review`
- **Flagelado de Ferro** — Fendas; corpo envolto em ferro partido que açoita. `Canon level: Under Review`
- **Arremessador de Elo** — Fendas; lança elos de corrente quebrada. `Canon level: Under Review`
- **Mastim dos Grilhões** — Fendas; fera presa a restos de corrente. `Canon level: Under Review`
- **Carcaça Acorrentada** — guarda das Fendas; massa envolta em correntes que avança. `Canon level: Under Review`
- **Olho Escavador** — Garganta; olho que perfura a areia e dispara. `Canon level: Under Review`
- **Verme-Lanterna** — Garganta; verme que ilumina e ilude. `Canon level: Under Review`
- **Sineiro Cego** — guarda da Garganta; ressoa como sino e dispara em anel. `Canon level: Under Review`

---

## 6. Decisões que ficam com o usuário

> **Decidido pelo usuário em 2026-11-22 (aba de Design):** (1) os 7 nomes novos aprovados, com a Floresta dos Sussurros como zona 1; (2) "reino" na interface e "zona" na ficção; (3) Soberano do Limiar é o título da Anomalia Maior; (4) Patamar e Profundidade no lugar dos ranks em letra. As linhas da §5 seguem para o usuário registrar no repo Khaeros.

1. **Aprovar as 7 zonas novas e a Floresta como zona 1** (o cânone separa a Floresta das expedições; este projeto as uniria).
2. **"Reino" só na UI e "zona" na ficção**, ou "reino" em tudo.
3. **Soberano = título da Anomalia Maior** (§2.1). Isso fecha a OQ3 de `chefes.md`.
4. **Ranks em letra saem; entram Patamar e Profundidade** (§4.9).

## 7. Impacto (para cascatear depois da aprovação)

- **narrative-director / writer:** códex (`codex_historia.gd`: Ruptura → Rasgo; textos dos chefes) e Bestiário (epítetos, Fenda Errante, Ecologia sem "Ordem").
- **game-designer / level-designer:** `novos-bosses-e-mapas.md` (fraquezas Âncoras/Luz Estável, subtítulos, ranks), os GDDs `reino-<id>.md` da §9.3.
- **art-director:** reaproveitar a arte do Tronco Espinhoso como Golem de Raízes; Margem sem píer marinho; Soberano descrito como "cristais", não "coroa".
- **programação (história à parte):** troca de nomes exibidos e ids em `bioma_fauna.gd`, `catalogo_mapas_bosses.gd`, `padroes_de_chefe.gd`, e a revisão do `mapa-renomeacao-canonica.md`, cuja coluna "Future Lore" fica superada.

**Validação — saberemos que acertamos se:** o grep dos termos retirados (Tirano, Coroa, Leviatã, Serafim, Vazio, Luz Sagrada, Selos Antigos, Grau Especial, Ruptura como evento) der zero fora de histórico; um playtester conseguir dizer a regra de cada zona só pelo nome; e o teste de Lore Freeze do repo Khaeros passar com as linhas da §5 registradas.
