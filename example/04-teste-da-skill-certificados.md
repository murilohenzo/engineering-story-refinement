# Teste 04 · Skill 2.3.0 e 2.4.0 na renovação de certificados

Ensaio fictício que testa a [skill de refinamento, versão 2.3.0](../.agents/skills/engineering-story-refinement/SKILL.md) depois da reorganização das referências em fluxo comum e plataforma. O pedido, as respostas do time e os números são inventados para o teste. O entregável é a [história de alerta de vencimento](04-alerta-de-vencimento-de-certificados.md).

## Objetivo

Percorrer as cinco etapas do SKILL.md num pedido de plataforma que mistura rotina e melhoria. O teste confere três pontos: se a triagem separa os dois itens, se a tabela de referências leva às regras de plataforma no momento certo e se a leitura independente encontra lacunas reais antes do SDD.

## Pedido inicial

> “O certificado TLS do gateway interno de APIs vence daqui a duas semanas. Renovem e aproveitem para automatizar, porque todo trimestre é a mesma correria.”

## Rodadas

| Etapa da skill | O que o agente fez | Resposta simulada do time | Efeito na ficha |
| --- | --- | --- | --- |
| 1 · Triagem | Encaminhou a renovação desta vez à dupla de operação pelo procedimento de GMUD padronizada, sem declarar execução. Tratou “automatizar” como história de evolução da frente Operação ([diretrizes](../.agents/skills/engineering-story-refinement/references/plataforma/diretrizes.md)). | — | Renovação fora do card. História separada aberta. |
| 3 · Resultado | O pedido prescreve uma solução. Perguntou: “Na última correria, o que atrasou: a troca ou a descoberta do vencimento?” | “A descoberta. Pagamentos avisou faltando dois dias. A troca leva uma hora, mas a GMUD padronizada pede cinco dias úteis.” | O problema deixou de ser renovar sozinho e passou a ser descobrir a tempo. |
| 3 · Escopo | Perguntou quantos certificados existem e de onde vem a data. Mostrou o caso de um certificado cuja data no cofre diverge do endpoint. | “São 14 endpoints, 3 instalados à mão fora do cofre. Vale o que o endpoint apresenta. Com 30 dias de aviso, a dupla abre a GMUD no rodízio.” | Recorte: aviso com 30 dias pela data do endpoint. Renovação automática fica fora. |
| 3 · CAs | Pediu o resultado observável do aviso e o tratamento de falhas. | “Chamado na fila da dupla, um por endpoint, sem repetir enquanto estiver aberto. Endpoint mudo também abre chamado.” | CA-01 a CA-04 propostos e acordados. |
| 3 · DoR e DoD | Aplicou o [DoR e DoD do guia](../.agents/skills/engineering-story-refinement/references/plataforma/dor-dod.md). Perguntou esforço, reserva, acessos e GMUD de implantação. | “4 dias-pessoa. Restam 3 na reserva. Redes ainda não liberou 2 endpoints. Job novo em produção é GMUD padronizada.” | Excede a reserva: decisão levada ao responsável pela prioridade. Parecer: em refinamento. |
| 4 · Leitura independente | Acionou um revisor em contexto novo com apenas a ficha e a instrução da [referência](../.agents/skills/engineering-story-refinement/references/leitura-independente.md). | — | Duas ambiguidades relatadas, descritas abaixo. |
| 5 · Entrega | Entregou a ficha com DoR, DoD planejado e próximo passo. | — | [História final](04-alerta-de-vencimento-de-certificados.md). |

## Leitura independente

O revisor rodou como subagente isolado, sem ferramentas e sem o histórico da entrevista. Ele resumiu corretamente público, tarefa, ganho e hipótese, e reconheceu as três pendências declaradas: capacidade, acesso de Redes e evidência do DoD. Relatou duas interpretações que mudariam um teste:

1. **Duplicidade entre tipos de chamado.** O CA-04 remetia à regra “por endpoint” do CA-02. Com um chamado de falha aberto, um certificado a 20 dias do vencimento poderia não gerar aviso nenhum.
2. **Contagem dos 30 dias.** Contar por data de calendário ou pelo instante de expiração muda o resultado do caso de 31 dias, conforme o horário e o fuso da rotina.

**Triagem do autor.** A entrevista não tinha decidido nenhum dos dois pontos, então os dois se enquadram em “há duas interpretações e nenhuma decisão registrada”. Na simulação, a dupla de operação respondeu: a duplicidade vale por endpoint e tipo de chamado, e a contagem usa a data de calendário de São Paulo, sem horário. As respostas foram incorporadas ao CA-01, CA-02, CA-04 e ao DoD.

## Conferência dos cenários

Conferência de mesa: o mesmo agente que editou a skill conferiu se o texto da versão 2.3.0 ainda sustenta o comportamento esperado em cada cenário de [validação](../.agents/skills/engineering-story-refinement/references/cenarios-validacao.md). Não é execução independente.

| Cenário | Trecho que sustenta o comportamento | Resultado |
| --- | --- | --- |
| CV-02 · Incidente | SKILL §1, “Incidente ativo”: encaminhar e não esperar DoR. | Mantido |
| CV-10 · Operação que exige desenvolvimento | SKILL §1, “Melhoria estrutural” e diretrizes de plataforma. Exercitado neste teste. | Mantido |
| CV-11 · Operação padronizada | SKILL §1, “Rotina ou mudança”: indicar vínculo e não declarar execução. Exercitado neste teste. | Mantido |
| CV-12 e CV-13 · Dados e produto | SKILL §1 agora diz explicitamente para não importar regras de plataforma em outra engenharia. §2 preserva acordos do card. | Mantido e reforçado |
| CV-14 a CV-17 · Escolha da técnica | SKILL §3, “Escolha a intervenção” e referência de mapear e dividir, sem mudança de conteúdo. | Mantido |
| CV-18 a CV-20 · Leitura antes do SDD | SKILL §4, gatilhos e dispensa da leitura independente, sem mudança de conteúdo. | Mantido |

O campo opcional **Prontidão e conclusão** da ficha curta só aparece quando o time avalia início ou conclusão. Por isso, não altera os casos de dados e produto.

## O que o teste mudou na skill

- **Regra nova nos CAs.** As duas lacunas eram de um tipo geral. O SKILL.md passou a pedir unidade, fuso e caso de fronteira em limites de data, e a conferir o caso combinado quando dois critérios compartilham uma regra.
- **Portabilidade.** A verificação de links mostrou que um link de dentro da skill para `example/` quebraria quando a pasta fosse copiada para outro projeto. O link virou texto simples.

## Revisão com a versão 2.4.0

Uma avaliação posterior mostrou que a ficha registrava só o ganho da dupla (menos GMUDs emergenciais) e omitia o valor maior sugerido pelo próprio relato: o gateway atende Pagamentos, e um vencimento interrompe essas chamadas. A versão 2.4.0 da skill passou a pedir essa ligação, a recomendar opções junto das perguntas e a fechar com parecer. Reaplicando o fluxo nesta ficha:

| Regra nova | Efeito na ficha | Cenário |
| --- | --- | --- |
| Ligar o ganho à organização | Campo **Valor para a organização**: risco de indisponibilidade em fluxos de pagamento, como hipótese a confirmar com Pagamentos e sem estimativa de perda | CV-21 |
| Sugerir a ordem das próximas entregas | Renovação automática dos certificados do cofre e, depois, certificados públicos e de parceiros, cada um com seu valor | CV-22 |
| Indicar como seguir diante de uma pendência | O time desenvolve com os 12 endpoints liberados enquanto Redes libera os 2 restantes | CV-22 |
| Fechar com parecer | Seguir com o recorte, sujeito à decisão de capacidade, com a recomendação levada ao responsável pela prioridade | CV-22 |

Conferência de mesa do fluxo comum: CV-12 a CV-20 continuam sustentados. As regras novas acrescentam perguntas e campos, mas não removem o que esses cenários exigem. O campo de valor organizacional não obriga a inventar dados: se ninguém souber responder, a ficha registra a pergunta e quem pode respondê-la. Essa revisão foi feita pelo mesmo agente que alterou a skill, sem nova leitura independente.

## Limitações

- O agente que conduziu a entrevista foi o mesmo que reestruturou a skill. A condução pode refletir o conhecimento das mudanças mais do que o texto da skill.
- As respostas do time são simuladas, inclusive as que resolveram os achados do revisor.
- Apenas a leitura independente rodou num contexto isolado. Para um teste mais forte, um agente novo deveria receber só a skill e o pedido inicial, com uma pessoa respondendo como o time.
