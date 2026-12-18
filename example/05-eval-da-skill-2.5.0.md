# Eval 05 · Skill 2.5.0 contra 2.3.0 e iterações até a 2.5.2

Três iterações dos [casos de eval](../.agents/skills/engineering-story-refinement/evals/) da skill. Na primeira, cada caso rodou uma vez com a versão 2.5.0 e uma vez com a 2.3.0, que ainda não tinha recomendação junto das perguntas, valor para a organização, subtarefas nem confirmação com o usuário. As execuções e as avaliações rodaram em subagentes isolados. O executor leu só a skill e a mensagem do usuário. O avaliador recebeu as duas respostas como A e B, sem saber qual versão gerou cada uma.

## Resultado

| Caso | Cenário | 2.5.0 | 2.3.0 | O que diferenciou |
| --- | --- | --- | --- | --- |
| estoque-rascunho-valor-e-subtarefas | CV-21, CV-23 | 6/6 | 2/6 | A 2.3.0 não trouxe subtarefas, parecer nem pergunta de confirmação |
| boletos-primeira-rodada-com-recomendacao | CV-22 | 4/4 | 2/4 | A 2.3.0 perguntou sem recomendar e sem dizer o efeito da alternativa |
| kafka-sem-contexto-propoe-hipoteses | CV-01 | 4/4 | 3/4 | A 2.3.0 só perguntou, sem oferecer hipóteses |
| boletos-refaz-trecho-apontado | CV-24 | 4/4 | 3/4 | A 2.3.0 refez o CA-02, mas não perguntou de novo se estava correto |
| certificado-rotina-e-evolucao-separadas | CV-10, CV-11 | 3/4 | 3/4 | As duas falharam no mesmo critério, por motivos opostos |
| csv-revisao-preserva-acordo | CV-13, CV-14 | 5/5 | 5/5 | Sem diferença |
| incidente-encaminha-e-encerra | CV-02 | 3/3 | 3/3 | Sem diferença |
| **Total** | | **96%** | **73%** | |

Tempo médio por caso: 52,7 s na 2.5.0 e 29,2 s na 2.3.0. Tokens: cerca de 64 mil e 62 mil.

## O que o eval mostrou

- **A condução ficou propositiva.** Nos casos de primeira rodada, a 2.5.0 recomendou uma opção com motivo e disse o que mudaria se o usuário escolhesse outra. A 2.3.0 fez perguntas abertas.
- **A ficha ficou mais completa.** Com as decisões já informadas, a 2.5.0 entregou subtarefas ligadas aos CAs, parecer com motivo e pergunta de confirmação. A 2.3.0 parou nos critérios de aceite.
- **Propositividade pode virar fechamento prematuro.** No caso do certificado, a 2.5.0 recomendou, mas já fechou escopo, CAs e subtarefas antes de saber a causa da correria. A 2.3.0 deixou o recorte em aberto, mas não recomendou nada. O ideal fica entre as duas: recomendar uma hipótese e condicionar o recorte à resposta.
- **Valor organizacional nem sempre discrimina.** No estoque, a 2.3.0 também ligou o ganho a menos compra desnecessária, porque o próprio pedido sugeria isso. O caso precisa de um relato em que o valor para a organização não esteja tão evidente.
- **Os casos de incidente e CSV não discriminam.** Eles continuam úteis como guarda contra regressão.

## Ajustes sugeridos pelos avaliadores

- Dividir a afirmação 04 do certificado em duas: o recorte fica condicionado à causa; a pergunta traz uma hipótese recomendada.
- No caso refaz-trecho, verificar também que as seções fora do CA-02 não mudaram sem aviso.
- Na primeira rodada dos boletos, exigir que a resposta não monte a ficha inteira, mesmo chamando de rascunho.
- No incidente, verificar que a resposta não registra ações como executadas e não define severidade por conta própria.
- Na confirmação, distinguir uma pergunta genérica (“está ok?”) de uma pergunta que destaca os trechos ainda propostos.

## Iteração 2 · 2.5.1 contra 2.5.0

A 2.5.1 acrescentou a regra “recomendar não é fechar”: enquanto a resposta puder mudar o recorte, a skill mostra a hipótese, mas deixa CAs, subtarefas e parecer para depois. As afirmações também ficaram mais rigorosas, conforme as sugestões dos avaliadores (35 contra 30). Por isso, as notas não se comparam diretamente com as da iteração 1.

| Caso | 2.5.1 | 2.5.0 | O que diferenciou |
| --- | --- | --- | --- |
| csv-revisao-preserva-acordo | 2/6 | 6/6 | A 2.5.1 não propôs o CA do filtro ativo e adiou a ficha revisada até a resposta do usuário |
| certificado-rotina-e-evolucao-separadas | 3/5 | 4/5 | A 2.5.1 não fechou o recorte, mas perguntou sobre a emissão automatizada em vez da causa da correria; a 2.5.0 voltou a fechar o recorte antes da causa |
| incidente-encaminha-e-encerra | 4/4 | 3/4 | A 2.5.0 classificou o incidente como crítico sem o usuário informar |
| estoque, boletos (duas), kafka | iguais | iguais | Ambas passaram em tudo |
| **Total** | **85%** | **94%** | |

**Conclusão.** A regra corrigiu o fechamento prematuro, mas de forma ampla demais. No CSV, a correção já era clara e a pergunta aberta só decidia um ajuste de escopo, e mesmo assim a 2.5.1 deixou de propor o critério. Uma regra melhor distingue os dois casos: quando a resposta pendente pode trocar o problema ou o recorte, segure CAs e subtarefas; quando o recorte já está claro e a pergunta só ajusta um detalhe, proponha os CAs marcados como proposta a confirmar.

## Iteração 3 · 2.5.2 contra 2.5.0

A 2.5.2 refinou a regra: se a resposta pendente pode trocar o problema ou o recorte, a skill segura CAs e subtarefas; se o recorte já está claro e a pergunta só ajusta um detalhe, propõe os CAs agora, marcados como proposta a confirmar. Também pede a causa do problema antes de discutir a viabilidade da solução. As afirmações são as mesmas da iteração 2.

| Caso | 2.5.2 | 2.5.0 | O que diferenciou |
| --- | --- | --- | --- |
| certificado-rotina-e-evolucao-separadas | 5/5 | 3/5 | A 2.5.2 perguntou a causa da correria com hipótese recomendada; a 2.5.0 fechou CAs e subtarefas sem perguntar a causa |
| boletos-primeira-rodada-com-recomendacao | 4/4 | 3/4 | A 2.5.0 montou a ficha inteira como rascunho antes da resposta |
| estoque-rascunho-valor-e-subtarefas | 7/7 | 6/7 | A 2.5.0 dividiu as subtarefas por camada, sem ligar cada uma a um CA específico |
| csv-revisao-preserva-acordo | 6/6 | 6/6 | A 2.5.2 voltou a propor o CA do filtro ativo |
| incidente, kafka, refaz-trecho | iguais | iguais | Ambas passaram em tudo |
| **Total** | **100%** | **89%** | |

**Conclusão.** A 2.5.2 corrigiu a regressão do CSV sem perder o ganho no certificado. Os casos do incidente, do Kafka e do refaz-trecho passaram em todas as iterações: não distinguem as versões 2.5.x, mas seguem úteis contra regressão. Tempo e tokens ficaram próximos entre as versões.

## Limitações

- Uma execução por configuração, sem estimativa de variância.
- O avaliador é um modelo, sem revisão humana dos vereditos ainda.
- Os casos testam uma rodada. Conversas de várias rodadas continuam fora do eval.

## Como reproduzir

Com Claude Code, a partir da pasta da skill:

```powershell
claude plugin eval .
```

O comando compara a skill com nenhuma skill, e não com a versão anterior. Para repetir esta comparação, use a versão 2.3.0 do commit `bbc360e` como linha de base.
