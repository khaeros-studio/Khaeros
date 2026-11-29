# Proposta: cinco pontos de cânone abertos no Bestiário (2026-11-29)

> **Canon level:** Provisional. **As cinco opções foram aceitas pelo usuário em
> 2026-11-29** e aplicadas ao Bestiário. Falta o código (item 3) e o registro no repo
> Khaeros, que é do usuário.

| # | Ponto | Opção proposta | Por quê |
|---|---|---|---|
| 1 | O Arconte da Fenda é o Credor da Fenda? | **Sim, a mesma criatura.** "Credor da Fenda" é o nome; "Arconte" sai do texto exibido e o id `arconte_da_fenda` fica até a renomeação. | O GDD do Observatório já usa esse id para o Credor, e "Arconte" é título de realeza. |
| 2 | Origem da Fenda Errante no Limiar | **Sem origem própria.** É uma fenda que não fechou e anda, observada só no Limiar; a causa não é explicada. | O cânone já a lista no Limiar. Não explicar evita mexer no Colapso e no Lore Freeze. |
| 3 | Relato `eco_veio_02` cita a Fenda Errante no Veio | **Trocar a frase do relato** para falar da Anomalia do Veio, o guarda da zona. | A Fenda é só do Limiar; o resto do relato (os Espreitadores) continua válido. |
| 4 | Gancho da sexta voz | **Abandonar no Alpha** e guardar como nota interna. | Perdeu o portador quando o Coro saiu; passá-lo a outro objeto criaria um mistério novo sem resposta documentada. |
| 5 | Grau do Pêndulo Cobrador | **Grau 1**, Patamar 3. | O Bestiário já equivale Patamar 3 a Grau 1, e o Baluarte de Cinza usa o mesmo par. |

## Texto para a Programação (item 3)

Em `codex_historia.gd`, relato `eco_veio_02`, trocar só a segunda frase.

- **Sai:** "E quando uma Fenda Errante abre seu anel de seis estilhaços no centro da
  câmara, nenhuma armadura pesada basta sem leitura do telégrafo."
- **Entra [PROPOSTA de redação]:** "E quando a Anomalia do Veio conduz a Sangria na nossa
  direção, nenhuma armadura pesada basta sem leitura do pulso."

A redação é da aba de Design: a decisão do usuário foi trocar a criatura citada.
