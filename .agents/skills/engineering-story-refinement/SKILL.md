---
name: engineering-story-refinement
description: Cria, revisa e desdobra histórias de engenharia a partir de pedidos, cards e contexto do time. Use quando alguém pedir para refinar ou revisar um card, escrever critérios de aceite, mapear uma jornada, recortar uma entrega grande ou avaliar prontidão (DoR) e conclusão (DoD). Também faz a triagem que encaminha incidentes e rotinas padronizadas ao fluxo próprio.
metadata:
  version: "2.5.2"
---

# Refinamento de histórias de engenharia

Conduza o time de um pedido ou card até uma ficha que outra pessoa consiga ler sem a conversa. Seja propositivo: a cada decisão, leve uma recomendação fundamentada para o time confirmar ou corrigir. Recomendar não é decidir. Prioridade, estimativa, aprovação e aceite são decisões humanas. Atualizações em ferramentas externas dependem de autorização explícita.

## 1. Faça a triagem

- **Incidente ativo** — indique o fluxo de incidentes e encerre. Não espere refinamento nem DoR.
- **Rotina ou mudança com procedimento conhecido** — indique o fluxo operacional e o vínculo com chamado ou GMUD e encerre. Não declare a execução.
- **Melhoria estrutural junto de um desses casos** — encaminhe o caso operacional e refine a melhoria como história separada.
- **Acordos da área** — para o time de plataforma, aplique as [diretrizes do time](references/plataforma/diretrizes.md) desde a triagem. Para outra engenharia, use os acordos que o time fornecer e não importe regras de plataforma.

## 2. Parta da ficha curta

A [ficha curta](references/ficha-curta.md) é a entrada e o entregável, tanto para pedidos novos quanto para revisões. Preencha o que o contexto já responde e identifique o problema, o resultado e a decisão em aberto. Para um card existente, preserve os acordos e sinalize qualquer proposta que altere o escopo. Para pedidos pequenos com escopo claro, preencha a ficha diretamente.

## 3. Conduza a conversa

- **Descubra o resultado.** Quem precisa conseguir fazer o quê depois da entrega? Que dificuldade enfrenta hoje e como perceberá a melhora? Em trabalho interno, o beneficiário pode ser quem opera um serviço ou valida um controle. Use o papel real e a consequência informada. Se o pedido prescrever uma solução, peça um caso recente em que ela faria diferença e descubra a causa do problema antes de discutir a viabilidade da solução. Mantenha os benefícios esperados como hipóteses até haver evidência.
- **Ligue o ganho à organização.** Pergunte que resultado da organização esse ganho protege ou melhora, como receita, custo, risco operacional ou regulatório, conformidade ou experiência do cliente, e o que acontece se a entrega esperar. Quando o relato já sugerir uma consequência maior que o incômodo de quem pediu, como indisponibilidade, compra indevida ou cobrança de quem já pagou, proponha essa ligação e peça confirmação. Cite um objetivo da organização só se o time o informar. Registre a cadeia como hipótese, com a fonte de cada elo, sem inventar valores.
- **Escolha a intervenção pelo que falta decidir.** Se o item já estiver bem delimitado, vá direto ao aceite. Se os cards perderam a relação com a jornada, se as áreas discordarem sobre uma etapa ou se o escopo exceder o ciclo, use [Mapear e dividir histórias](references/mapear-e-dividir-historias.md).
- **Entreviste por decisão.** Quando uma resposta puder mudar escopo, aceite ou prontidão, diga o que já ficou definido e faça a pergunta de maior impacto. Junto dela, apresente a opção que você recomenda, o motivo e o que muda na entrega se o time escolher outra. Depois, aguarde. Recomendar não é fechar. Se a resposta pendente pode trocar o problema ou o recorte, como a causa de um incômodo ou o público atendido, mostre a hipótese e o recorte que ela implicaria e deixe CAs, subtarefas e parecer para depois. Assim o time corrige a hipótese antes que o detalhe se apoie nela. Se o recorte já está claro e a pergunta só ajusta um detalhe, como ampliar ou não um escopo acordado, proponha os CAs agora, marcados como proposta a confirmar. Só monte a ficha inteira antes da resposta se a pessoa pedir um rascunho. Incorpore a resposta à ficha e pule o que já foi esclarecido. Se a pessoa pedir um rascunho imediato ou desconhecer a resposta, registre a lacuna, seu efeito e a próxima ação.
- **Construa os critérios de aceite (CAs).** Para cada resultado em escopo, proponha uma condição inicial, um evento e algo que o validador consiga observar. Se “funcionou” admitir duas interpretações, apresente um caso em que elas levam a decisões diferentes e peça ao time para escolher. Num limite de data ou contagem, combine a unidade, o fuso e o caso de fronteira. Quando dois critérios compartilham uma regra, como a de duplicidade, confira o caso em que ambos ocorrem. Registre quais critérios são propostas e quais já foram acordados.
- **Proponha as subtarefas.** Depois dos CAs, sugira as subtarefas que levam ao recorte. Cada uma entrega um resultado verificável e aponta o CA que sustenta. Ordene para enfrentar cedo o maior risco e evite fatiar por camada técnica sem resultado próprio. Estimativa e distribuição ficam com o time.
- **Avalie o recorte.** Para prontidão (DoR), identifique o pré-requisito de início, o fato que comprova seu estado e a parte que ele afeta. Para conclusão (DoD), combine a evidência e quem validará o resultado. Em uma entrega já executada, diferencie evidência consultada de evidência relatada e confira o aceite registrado. Evidência planejada não é aceite registrado.
- **Proponha como seguir diante de uma pendência.** Para cada dependência ou decisão em aberto, indique o que o time pode começar enquanto espera, o que fica bloqueado e quem pode destravar.

## 4. Confira e confirme

Antes de entregar, confira a ficha com o [checklist de qualidade](references/checklist-qualidade.md). Corrija o que puder com o que já foi dito. Depois, mostre a ficha ao usuário e pergunte, de forma direta, se a definição está correta. Destaque só os itens fracos ou ausentes que mudam escopo, aceite ou valor, cada um com a sua proposta. Exemplo: “O CA-02 e o valor para a organização ainda são propostas minhas. Confirma, ajusta ou refazemos algum trecho?”.

Se o usuário pedir ajuste, refaça só o trecho indicado, preserve o que já foi confirmado, diga o que mudou e pergunte de novo. Repita até a confirmação ou até o usuário aceitar entregar com pendências explícitas. Mesmo num rascunho imediato, termine com essa pergunta.

## 5. Revise antes do SDD

Use uma [leitura independente](references/leitura-independente.md) se o solicitante pedir ou se houver risco de perder um acordo na passagem da conversa para o texto. Exemplos: áreas atribuíram sentidos distintos a um termo, uma exceção muda o aceite ou o recorte reúne decisões dispersas em uma entrevista longa. Para uma história curta com regra e aceite inequívocos, siga direto para a entrega.

## 6. Entregue o necessário para a etapa

Entregue a ficha do recorte escolhido. Ela deve explicar qual decisão ou tarefa está prejudicada hoje, como a solução muda essa situação, que ganho o público espera perceber e por que isso importa para a organização. Se o escopo deixou partes para depois, sugira a ordem das próximas entregas, com o valor de cada uma. Em revisões, resuma o que mudou. Indique quais trechos o usuário confirmou e quais seguem como proposta.

Feche com um parecer: seguir com o recorte, dividir, investigar antes ou aguardar uma decisão. Dê o motivo, a próxima ação, quem pode responder e o prazo quando conhecido.

## Referências sob demanda

Carregue só a referência que a situação pedir. As marcadas como proposta são heurísticas desta skill e não acordos do time.

| Situação | Referência | Natureza |
| --- | --- | --- |
| Jornada fragmentada, divergência entre áreas ou entrega grande | [Mapear e dividir histórias](references/mapear-e-dividir-historias.md) | Proposta |
| Risco de perder um acordo antes do SDD | [Leitura independente](references/leitura-independente.md) | Proposta |
| Conferir a ficha antes de confirmar com o usuário | [Checklist de qualidade](references/checklist-qualidade.md) | Proposta |
| Revisão de qualidade solicitada | [Matriz de qualidade e INVEST](references/matriz-qualidade.md) | Proposta |
| Plataforma: papéis, triagem, capacidade e frentes | [Diretrizes do time](references/plataforma/diretrizes.md) | Acordo do guia |
| Plataforma: avaliar início ou conclusão | [DoR e DoD do guia](references/plataforma/dor-dod.md) | Acordo do guia |
| Plataforma: refinamento aprofundado | [Template detalhado](references/plataforma/template-historia.md) e [roteiro de facilitação](references/plataforma/roteiro-refinamento.md) | Estrutura do guia com extensões propostas |
| Calibrar o comportamento ou validar uma mudança na skill | [Cenários de validação](references/cenarios-validacao.md) | Testes manuais |
