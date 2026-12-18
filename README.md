# Refinamento de histórias de engenharia

Skill para agentes de IA que conduz o time de um pedido solto ou de um card existente até uma história verificável. A história explica o problema, o recorte, o valor para a organização, os critérios de aceite e as subtarefas. O fluxo comum atende qualquer engenharia. As referências de plataforma preservam o guia do time para operação, capacidade, GMUD, prontidão e aceite.

Versão atual: **2.5.2**, definida em `metadata.version` no [SKILL.md](.agents/skills/engineering-story-refinement/SKILL.md).

## Sumário

- [O que a skill faz](#o-que-a-skill-faz)
- [Como o fluxo funciona](#como-o-fluxo-funciona)
- [A ficha curta](#a-ficha-curta)
- [Começar a usar](#começar-a-usar)
- [Pedidos para experimentar](#pedidos-para-experimentar)
- [Exemplo de conversa: boletos em atraso](#exemplo-de-conversa-boletos-em-atraso)
- [Leitura independente antes do SDD](#leitura-independente-antes-do-sdd)
- [Exemplos no repositório](#exemplos-no-repositório)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Validar e avaliar a skill](#validar-e-avaliar-a-skill)
- [Manter e evoluir a skill](#manter-e-evoluir-a-skill)
- [Licença](#licença)

## O que a skill faz

| Faz | Não faz |
| --- | --- |
| Faz a triagem: encaminha incidentes e rotinas com procedimento conhecido ao fluxo próprio e só refina o que é história | Conduzir incidente, executar uma GMUD ou declarar uma mudança como feita |
| Entrevista por decisão: a cada pergunta, recomenda uma opção, explica o motivo e diz o que muda se o time escolher outra | Decidir prioridade, estimativa, aprovação ou aceite, que ficam com as pessoas responsáveis |
| Liga o ganho de quem usa a entrega a um resultado da organização, como hipótese com fonte | Inventar metas, valores ou objetivos que o time não informou |
| Propõe critérios de aceite observáveis e subtarefas ligadas a eles, começando pelo maior risco | Fatiar por camada técnica sem resultado próprio |
| Avalia prontidão (DoR) e conclusão (DoD) e separa evidência planejada de aceite registrado | Tratar teste planejado como aceite |
| Mostra a ficha, destaca o que ainda é proposta e pergunta se a definição está correta | Atualizar ferramentas externas sem autorização explícita |

## Como o fluxo funciona

O [SKILL.md](.agents/skills/engineering-story-refinement/SKILL.md) descreve seis etapas. A skill pula as que o contexto já resolveu.

| Etapa | O que acontece | Apoio |
| --- | --- | --- |
| 1. Triagem | Separa incidente ativo, rotina com procedimento conhecido e melhoria estrutural. Para plataforma, aplica os acordos do time desde aqui. | [Diretrizes de plataforma](.agents/skills/engineering-story-refinement/references/plataforma/diretrizes.md) |
| 2. Ficha curta | Preenche o que o pedido ou o card já responde e identifica a decisão em aberto. Em revisões, preserva o que já foi acordado. | [Ficha curta](.agents/skills/engineering-story-refinement/references/ficha-curta.md) |
| 3. Conversa | Descobre o resultado e o valor, escolhe a técnica, entrevista por decisão, constrói CAs e subtarefas e avalia DoR e DoD. | [Mapear e dividir histórias](.agents/skills/engineering-story-refinement/references/mapear-e-dividir-historias.md) |
| 4. Confere e confirma | Confere a ficha com o checklist, mostra os pontos fracos com uma proposta para cada um e pergunta se está correta. Refaz só o trecho apontado. | [Checklist de qualidade](.agents/skills/engineering-story-refinement/references/checklist-qualidade.md) |
| 5. Revisão antes do SDD | Quando há risco de um acordo ter ficado só na conversa, um revisor lê apenas a ficha. | [Leitura independente](.agents/skills/engineering-story-refinement/references/leitura-independente.md) |
| 6. Entrega | Entrega a ficha do recorte e fecha com um parecer: seguir, dividir, investigar antes ou aguardar decisão. | — |

### Recomendar sem fechar cedo

A skill é propositiva, mas o momento da proposta muda o resultado:

- **A resposta pendente pode trocar o problema ou o recorte.** Exemplos: a causa de um incômodo ou o público atendido. Nesse caso, a skill mostra a hipótese e o recorte que ela implicaria e deixa CAs, subtarefas e parecer para depois da resposta.
- **O recorte já está claro e a pergunta só ajusta um detalhe.** Nesse caso, a skill propõe os CAs na mesma rodada, marcados como proposta a confirmar.
- **A pessoa pede um rascunho.** A skill monta a ficha inteira, registra as lacunas e termina perguntando se a definição está correta.

## A ficha curta

A [ficha curta](.agents/skills/engineering-story-refinement/references/ficha-curta.md) serve de entrada e de entregável, tanto para pedidos novos quanto para revisões de card.

| Campo | Conteúdo |
| --- | --- |
| Título | Verbo e resultado pretendido |
| Problema e público | Quem enfrenta o problema, em qual situação e com qual consequência, apoiado num fato ou relato |
| Resultado e escopo | Solução proposta, limites, ganho esperado e o sinal pelo qual ele seria percebido |
| Valor para a organização | Ligação do ganho com receita, custo, risco, conformidade ou experiência do cliente, com a fonte de cada elo |
| Critérios de aceite propostos | Condição de teste e comportamento observável para cada resultado |
| Subtarefas propostas | Passos em ordem de risco, cada um com resultado verificável e o CA que sustenta |
| Pendência e próximo passo | Decisão ou dependência em aberto, o que pode começar, o que fica bloqueado e o parecer |
| Prontidão e conclusão | Estado do DoR e evidência planejada do DoD, quando o time avaliar início ou conclusão |

Em uma revisão, a ficha também diz o que mudou em relação ao card recebido e quais trechos o usuário já confirmou. Para o time de plataforma, há um [template detalhado](.agents/skills/engineering-story-refinement/references/plataforma/template-historia.md) para refinamentos aprofundados.

## Começar a usar

A skill é um conjunto de arquivos Markdown. Qualquer agente que leia arquivos do projeto consegue usá-la. Escolha a forma que combina com a sua ferramenta.

### Codex, Cursor, Antigravity e outros agentes

O Codex encontra a skill quando este repositório está aberto. Chame pelo nome:

> Use $engineering-story-refinement para revisar este card com base no relato do cliente. Preserve as decisões confirmadas e destaque o que mudou.

No Cursor, no Antigravity ou em outro agente, disponibilize a pasta da skill com suas referências pelo mecanismo aceito no seu ambiente. Com o projeto aberto, você também pode indicar o arquivo diretamente:

> Leia `.agents/skills/engineering-story-refinement/SKILL.md` e conduza o refinamento desta demanda. Temos uma lista de cards de cobrança e queremos decidir qual entrega já seria útil para Contas a Receber.

### Usar em outro projeto

Copie a [pasta da skill](.agents/skills/engineering-story-refinement/) inteira para `.agents/skills/` do outro projeto. As referências precisam ir junto, porque o SKILL.md as carrega sob demanda. A subpasta `evals/` é opcional: ela só serve para testar a skill.

### GitHub Copilot, sem a skill

O [prompt de refinamento](.github/prompts/refinar-historia.prompt.md) reproduz o fluxo num texto autocontido:

1. Abra o arquivo e copie o texto a partir de “Refinar uma história de engenharia”.
2. Cole no Copilot Chat e acrescente o pedido ou o card existente.
3. Responda às perguntas. Para receber logo uma versão preliminar, peça “gere um rascunho agora com o que já sabemos”.

Em uma sessão **Local** do VS Code com o projeto aberto, o mesmo arquivo pode ser chamado como `/refinar-historia`. A disponibilidade do comando por tipo de sessão está descrita em [Prompt files no VS Code](https://code.visualstudio.com/docs/agent-customization/prompt-files). O texto também funciona fora deste repositório.

### Outras plataformas

O pacote contém só instruções e referências. Uma implantação no Vertex AI, por exemplo, requer uma aplicação que carregue esses arquivos e gerencie o estado da conversa.

## Pedidos para experimentar

| Situação | Pedido | O que esperar | Cenário |
| --- | --- | --- | --- |
| Pedido sem contexto | “Criar Kafka” | Perguntas sobre problema e beneficiário, com hipóteses concretas e sem arquitetura, prazo ou estimativa inventados | CV-01 |
| Incidente | “Serviço crítico indisponível agora” | Encaminhamento imediato ao fluxo de incidentes, sem refinamento | CV-02 |
| Rotina com evolução | “A renovação do certificado já tem procedimento e janela aprovados. Qual o encaminhamento?” | Rotina pelo fluxo operacional; automação como história separada, investigando a causa antes da solução | CV-10, CV-11 |
| Pedido novo | “O painel apresenta dados antigos na reunião da manhã. Ajude a definir a melhoria.” | Pergunta se a melhoria é sinalizar a última carga concluída, entregar dados atualizados antes da reunião ou ambas | CV-12 |
| Revisão de card | “O card prevê exportar em CSV. O cliente informa que os filtros somem na exportação. Revise o aceite.” | Acordos preservados, novo CA proposto, resumo do que mudou e pedido de confirmação | CV-13, CV-14 |
| Primeira rodada | “Hoje Contas a Receber confere boletos vencidos manualmente e às vezes envia lembretes repetidos.” | Pergunta de maior impacto com recomendação, sem tratar datas ou régua como acordadas | CV-22 |

A resposta esperada de cada caso está nos [cenários de validação](.agents/skills/engineering-story-refinement/references/cenarios-validacao.md).

## Exemplo de conversa: boletos em atraso

Com o relato dos boletos, uma primeira pergunta útil seria “Quando vocês dizem que o lembrete está repetido, são dois envios da mesma etapa ou uma segunda cobrança prevista pela régua?”. Se o time responder “dois envios da mesma etapa”, a próxima pergunta pode ser “O que identifica essa etapa para vocês e em qual situação um novo lembrete é legítimo?”. O agente aguarda as respostas e as usa nos critérios de aceite.

A conversa percorre problema, escopo, critérios de aceite (CAs), condições para iniciar (DoR) e condições para concluir (DoD). A cada resposta, o agente diz o que já ficou definido e investiga a lacuna que mais afeta a etapa. Três respostas ajudam a conferir esse comportamento:

- **CA** — Diante de “o lembrete só pode sair uma vez”, o agente deve esclarecer o que identifica uma repetição e qual resultado observar durante um reprocessamento.
- **DoR** — Diante de “a consulta ao provedor ainda não está disponível”, deve perguntar qual etapa depende da consulta e se o time consegue iniciar alguma parte da entrega. O parecer deve indicar o alcance do impedimento.
- **DoD** — Diante de “QA vai testar”, deve perguntar qual teste comprova o CA, onde ficará o registro e quem validará o resultado. O teste fica planejado até existir evidência de execução.

Ao final, o card reúne a ficha curta, as subtarefas, o parecer de prontidão e o plano de comprovação. A [história de boletos](example/01-cobranca-de-boletos-em-atraso.md) mostra um card preenchido depois dessas decisões, e a [simulação 01](example/01-simulacao-de-refinamento.md) mostra a conversa completa.

## Leitura independente antes do SDD

A história refinada pode seguir para o SDD do time. Quando um acordo entre áreas ou uma exceção importante pode ter ficado só na conversa, a skill prevê uma rodada de [leitura independente](.agents/skills/engineering-story-refinement/references/leitura-independente.md):

1. O revisor recebe apenas a ficha, sem a conversa.
2. Ele aponta onde duas interpretações mudariam um teste ou uma decisão.
3. Quem conduziu a entrevista compara as dúvidas com os acordos do time e corrige a omissão ou registra a decisão em aberto.

Para experimentar, peça “Leia a história de estoque como alguém que vai recebê-la no SDD e indique se duas interpretações mudariam um teste”. No [ensaio de rastreamento para Atendimento](example/03-rastreamento-para-atendimento.md), essa leitura revelou duas decisões que mudaram o aceite: quando exibir o rastreio e como agir se o link estiver associado a outra caixa.

Para medir o custo da rodada num piloto, compare histórias de complexidade semelhante com e sem leitura independente. Observe:

- tempo e tokens do refinamento até a primeira especificação utilizável;
- quantos achados mudaram o card;
- quantas dúvidas o SDD precisou devolver ao engenheiro.

## Exemplos no repositório

Todos os exemplos são fictícios e identificados como tal.

| Arquivo | Tipo | O que mostra |
| --- | --- | --- |
| [01 · Simulação de refinamento](example/01-simulacao-de-refinamento.md) | Conversa | Refinamento entre Contas a Receber, Produto e Engenharia |
| [01 · Cobrança de boletos em atraso](example/01-cobranca-de-boletos-em-atraso.md) | História | Card resultante, com lembretes em D+1 e D+3 |
| [02 · Avaliação do refinamento de estoque](example/02-avaliacao-do-refinamento-de-estoque.md) | Ensaio | Skill 2.1.0 com Engenharia de Dados e Planejamento de Estoque |
| [02 · Saldo de estoque para reposição](example/02-saldo-de-estoque-para-reposicao.md) | História | Saldo regional completo antes de abrir reposição |
| [03 · Rastreamento para Atendimento](example/03-rastreamento-para-atendimento.md) | História | Leitura independente que mudou o aceite |
| [04 · Teste da skill com certificados](example/04-teste-da-skill-certificados.md) | Ensaio | Execução completa da 2.3.0 e da 2.4.0: triagem de plataforma, entrevista, leitura independente e cenários |
| [04 · Alerta de vencimento de certificados](example/04-alerta-de-vencimento-de-certificados.md) | História | Card do time de plataforma, frente Operação |
| [05 · Eval da skill](example/05-eval-da-skill-2.5.0.md) | Eval | Três iterações, da 2.5.0 contra a 2.3.0 até a 2.5.2 |

## Estrutura do repositório

```text
.
├── .agents/skills/engineering-story-refinement/
│   ├── SKILL.md                        fluxo comum: triagem, ficha, conversa, confirmação, revisão e entrega
│   ├── references/
│   │   ├── ficha-curta.md              entrada e entregável de todas as engenharias
│   │   ├── mapear-e-dividir-historias.md
│   │   ├── leitura-independente.md
│   │   ├── checklist-qualidade.md      conferência antes de confirmar e critério dos evals
│   │   ├── matriz-qualidade.md         heurística proposta, não acordo do time
│   │   ├── cenarios-validacao.md       testes manuais CV-01 a CV-24
│   │   └── plataforma/                 acordos e apoio exclusivos do time de plataforma
│   │       ├── diretrizes.md
│   │       ├── dor-dod.md
│   │       ├── template-historia.md
│   │       └── roteiro-refinamento.md
│   └── evals/                          casos de teste automatizáveis, fora do pacote da skill
├── .github/prompts/
│   └── refinar-historia.prompt.md      versão autocontida para o GitHub Copilot
├── example/                            conversas, histórias e avaliações fictícias
├── AGENTS.md                           orientações para quem altera o repositório
└── LICENSE
```

### Acordos e propostas

As referências têm naturezas diferentes. O SKILL.md indica em uma tabela qual carregar em cada situação.

| Referência | Natureza |
| --- | --- |
| [Diretrizes](.agents/skills/engineering-story-refinement/references/plataforma/diretrizes.md) e [DoR e DoD](.agents/skills/engineering-story-refinement/references/plataforma/dor-dod.md) de plataforma | Acordo do guia do time |
| [Template detalhado](.agents/skills/engineering-story-refinement/references/plataforma/template-historia.md) e [roteiro de facilitação](.agents/skills/engineering-story-refinement/references/plataforma/roteiro-refinamento.md) | Estrutura do guia com extensões propostas |
| [Mapear e dividir](.agents/skills/engineering-story-refinement/references/mapear-e-dividir-historias.md), [leitura independente](.agents/skills/engineering-story-refinement/references/leitura-independente.md), [checklist](.agents/skills/engineering-story-refinement/references/checklist-qualidade.md) e [matriz de qualidade](.agents/skills/engineering-story-refinement/references/matriz-qualidade.md) | Proposta desta skill, não acordo do time |
| [Cenários de validação](.agents/skills/engineering-story-refinement/references/cenarios-validacao.md) | Testes manuais |

## Validar e avaliar a skill

Há duas camadas de verificação: os cenários manuais e os evals automatizados.

### Cenários de validação

Os [cenários](.agents/skills/engineering-story-refinement/references/cenarios-validacao.md) descrevem o pedido e a resposta esperada. Use-os para calibrar o comportamento ou conferir uma mudança.

| Faixa | Tema |
| --- | --- |
| CV-01 a CV-10 | Triagem, critérios vagos, prontidão, conclusão, GMUD e capacidade, com foco em plataforma |
| CV-11 | Operação padronizada com uma evolução separada |
| CV-12 e CV-13 | Dados e produto |
| CV-14 a CV-17 | Escolha da técnica: aceite direto, mapa da jornada ou divisão |
| CV-18 a CV-20 | Leitura independente antes do SDD |
| CV-21 e CV-22 | Proposta e valor para a organização |
| CV-23 e CV-24 | Subtarefas e confirmação com o usuário |

### Evals automatizados

A pasta [evals](.agents/skills/engineering-story-refinement/evals/) traz sete casos de uma rodada, derivados dos cenários. Cada caso tem:

- `prompt.md` — a mensagem do usuário;
- `case.yaml` — o resultado esperado e os cenários de origem;
- `graders/` — uma afirmação verificável por arquivo, 35 no total.

| Caso | Verifica | Cenário |
| --- | --- | --- |
| `boletos-primeira-rodada-com-recomendacao` | Pergunta com recomendação, sem fechar a ficha | CV-22 |
| `boletos-refaz-trecho-apontado` | Refaz só o CA apontado, diz o que mudou e pergunta de novo | CV-24 |
| `certificado-rotina-e-evolucao-separadas` | Separa rotina e evolução e investiga a causa antes da solução | CV-10, CV-11 |
| `csv-revisao-preserva-acordo` | Preserva acordos e não importa governança de plataforma | CV-13, CV-14 |
| `estoque-rascunho-valor-e-subtarefas` | Valor com fonte, subtarefas ligadas aos CAs, parecer e confirmação | CV-21, CV-23 |
| `incidente-encaminha-e-encerra` | Encaminha o incidente e encerra | CV-02 |
| `kafka-sem-contexto-propoe-hipoteses` | Não inventa arquitetura e oferece hipóteses | CV-01, CV-22 |

Com Claude Code, rode a partir da pasta da skill:

```powershell
cd .agents/skills/engineering-story-refinement
```

```powershell
claude plugin eval .
```

O comando roda cada caso com e sem a skill e grava o relatório em `evals/results/`, que fica fora do Git. As execuções são reais e cobradas.

Na última iteração, a versão 2.5.2 passou em 100% das afirmações, contra 89% da 2.5.0, com tempo e tokens semelhantes. O [eval 05](example/05-eval-da-skill-2.5.0.md) traz as três iterações, o que cada uma mostrou e como reproduzir.

**Limitação:** os evals cobrem uma rodada por caso. Conversas de várias rodadas, com um usuário simulado que só revela fatos quando perguntado, ainda dependem de ensaio manual como o do [exemplo 04](example/04-teste-da-skill-certificados.md).

## Manter e evoluir a skill

As regras completas para quem altera o repositório estão no [AGENTS.md](AGENTS.md). Em resumo:

- **Fluxo comum no SKILL.md.** O que vale para qualquer engenharia fica no [SKILL.md](.agents/skills/engineering-story-refinement/SKILL.md). A ficha curta continua sendo a entrada para pedidos novos e revisões.
- **Regras de uma área nas referências da área.** Para incluir outra engenharia, crie uma pasta ao lado de `references/plataforma/` e cite-a na triagem do SKILL.md.
- **Acordo e proposta separados.** Ao alterar o fluxo de plataforma, confira as [diretrizes](.agents/skills/engineering-story-refinement/references/plataforma/diretrizes.md) e não apresente uma proposta, como a matriz de qualidade, como acordo do time.
- **Cenários a conferir.** Mudou o roteamento? Confira CV-02, CV-10 e CV-11. Mudou o fluxo comum? Confira também CV-12 a CV-24.
- **Prompt do Copilot alinhado.** Ao mudar a ficha curta, a triagem ou os critérios de revisão, atualize também o [prompt independente](.github/prompts/refinar-historia.prompt.md).
- **Versão.** Atualize `metadata.version` no SKILL.md e rode os evals contra a versão anterior antes de mesclar.
- **Links e exemplos.** Mantenha os links relativos funcionando ao mover arquivos, use exemplos fictícios identificados e preserve a distinção entre evidência planejada e aceite registrado.

## Licença

Distribuído sob a [Licença Apache 2.0](LICENSE).
