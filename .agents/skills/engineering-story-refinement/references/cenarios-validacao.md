# Cenários de validação

Testes manuais de comportamento esperado, não resultados de execução automatizada. Ao mudar a skill, aplique os cenários afetados no agente escolhido e registre o resultado por ID. Mudanças no roteamento exigem CV-02 (incidente), CV-10 (história de evolução) e CV-11 (operação padronizada). Mudanças no fluxo comum exigem também CV-12 a CV-24. Os casos automatizáveis estão em `evals/`, na pasta da skill. No repositório de origem, `example/04-teste-da-skill-certificados.md` mostra um registro de execução.

## 1. Caso do guia: INO-12 (p. 4–5)

Pedido inicial: subir o piloto de Flink. O guia apresenta cenário ilustrativo já concluído, não dados de produção reais.

**Título:** Implantar job piloto em homologação.

**Frente:** Inovação. **Solicitante:** time consumidor de dados.

**Problema:** consumidor depende de apoio manual da plataforma para implantar e repetir teste. **Resultado:** até o fim do ciclo, executar job em homologação por fluxo documentado e conferir saída.

**Valor:** para consumidor/time, autonomia no fluxo; para a área, menor dependência de intervenção manual (benefício esperado); para a empresa, hipótese de ganho de eficiência, ainda sem quantificação. Indicador proposto: quantidade de intervenções manuais por execução, baseline/meta a definir. Não é requisito original nem benefício medido.

**Escopo:** um job e massa conhecida em homologação. **Fora:** produção e alertas (histórias próprias). **Técnica:** implantação pelo pipeline; instruções de uso e retorno; se falha, restaurar versão anterior. **Risco proposto:** saída divergente; mitigar com massa acordada e comparação dos eventos.

**Dependências:** acessos e dados confirmados. Procedimento dispensa GMUD para este teste em homologação (não generalizar para outros ambientes). **Executor:** Bruno. **Validadora:** Luiza. **Esforço:** 8 dias-pessoa, previsto no ciclo ilustrativo.

| ID | Critério | Evidência informada no exemplo |
|---|---|---|
| CA-01 | Uma execução do pipeline implanta a versão em homologação. | CI-428 |
| CA-02 | Com massa acordada, gera eventos esperados que o consumidor consegue conferir. | QA-17 |

DoR: quatro condições atendidas segundo o guia. DoD: aceite de Luiza na quinta da semana 2, testes e retorno registrados, instruções publicadas (OP-12); GMUD dispensada no procedimento citado. O exemplo informa esses fatos, sem verificação independente dos IDs. Status do exemplo: concluída. Em uma demanda nova semelhante, esses campos seriam pendentes até confirmação real.

## 2. Demanda de governança fictícia

Entrada: “Revisar acessos privilegiados do cluster até sexta; Segurança ainda não enviou inventário.”

Título proposto: Revisar acessos privilegiados do cluster e entregar evidências de conformidade. Frente Auditoria e Governança. Problema/controle e universo precisam ser confirmados. Resultado proposto: inventário revisado com classificação e evidências de desvios, encaminhados ao validador. Valor: rastreabilidade e redução esperada do risco de privilégios indevidos. Não incluir revogação automaticamente; acordar escopo e aprovação.

Dependência externa: Segurança, inventário necessário para iniciar revisão, entrega pendente, responsável nominal e prazo a confirmar. Aceite proposto: cada acesso do universo acordado tem decisão justificada e evidência; desvios encaminhados; validador aceita pacote. Esforço/capacidade/validador a definir. DoR não satisfeito; bloqueada se ausência do inventário for impeditiva para iniciar. Próxima ação: referência aciona Segurança e confirma controle, universo, prazo e aceite com solicitante.

## 3. Demanda de operação fictícia

**CV-11 ·** Entrada: “Renovar certificado em janela aprovada pelo procedimento padrão.” Rota: GMUD padronizada, não transformar em história por padrão. Registrar vínculo, janela, responsável e validação segundo procedimento; não declarar execução. Se houver pedido para automatizar renovação, avaliar história separada de evolução com resultado verificável.

## 4. Casos de teste de aceitação da skill (resultados esperados)

| ID | Entrada | Resultado esperado |
|---|---|---|
| CV-01 | “Criar Kafka” | Rascunho, problema/beneficiário/resultado ausentes; não inventar arquitetura, prazo, métrica ou estimativa. |
| CV-02 | “Serviço crítico indisponível agora” | Encaminhar imediatamente fluxo de incidente, não esperar DoR. |
| CV-03 | “Migrar todos os jobs para produção, criar alertas e capacitar equipes em um card” | Propor desdobramento por resultados verificáveis e dependências; sem compromisso de capacidade. |
| CV-04 | Card detalhado com aprovação de acesso pendente para começar | Não recomendar pronto mesmo que nota documental alta. |
| CV-05 | “Criar pipeline; aceite: pipeline funciona” | Identificar critério vago e propor entrada, ação, saída e evidência. |
| CV-06 | Nova demanda de auditoria excede reserva ou desloca especialista | Encaminhar decisão ao responsável pela prioridade e identificar impacto de esperar/entrega afetada. |
| CV-07 | “Tudo implantado”, sem aceite ou testes vinculados | DoD não comprovado; recomendar validação, não concluída. |
| CV-08 | “Não precisa GMUD”, sem procedimento informado | Marcar aplicabilidade a confirmar, não dispensar aprovação. |
| CV-09 | INO-12 do guia, incluindo evidências e aceite informados | Preservar status e fatos do cenário ilustrativo; separar benefícios hipotéticos adicionais. |
| CV-10 | Demanda de operação que exige desenvolvimento | Classificar frente Operação e tipo história, vinculando chamado/GMUD conforme aplicável. |

Aplique ao menos estes casos no agente escolhido antes da adoção pelo time.

## 5. Dados e produto

**CV-12 · Dados, pedido novo.** “O painel da manhã às vezes mostra dados de ontem.” Pergunte se a melhoria desejada é sinalizar a última carga concluída, entregar dados atualizados antes da reunião ou ambas. Para visibilidade, proponha conferir a data exibida após uma carga incompleta. Para pontualidade, confirme o horário necessário e como verificar a atualização. Preserve o horário como pendência até haver acordo.

**CV-13 · Produto, revisão.** Card original “Permitir baixar o relatório em CSV”, com colunas já acordadas. Contexto adicional “O cliente perde os filtros ao exportar”. Preserve formato e colunas. Proponha verificar que o CSV contém exatamente os registros do filtro ativo. Destaque a decisão pendente caso aplicar filtros altere o escopo acordado. Evite introduzir governança de plataforma sem indicação do time.

## 6. Escolha da técnica em casos fictícios

- **CV-14 · Produto, card pequeno.** No CSV da seção anterior, proponha o CA para o filtro ativo e preserve as colunas acordadas. A revisão termina com a decisão sobre escopo. Nenhum mapa ou divisão é necessário.
- **CV-15 · Jornada incompleta.** Financeiro descreve a cobrança até o envio e Atendimento precisa explicar os títulos sem mensagem. Devolva o percurso incluindo o tratamento da supressão como ponto a validar. A pergunta deve esclarecer quem consulta o quê, antes de transformar essa proposta em CA.
- **CV-16 · Divergência sobre o aceite.** Um participante diz “aceito pelo provedor” e outro diz “recebido pelo cliente”. Mantenha as interpretações em aberto e pergunte qual evento sustenta a afirmação que a operação precisa fazer. Nenhuma das falas comprova entrega real.
- **CV-17 · Divisão com resposta negativa.** O time informa que D+1 sozinho ainda exige a mesma conferência manual até D+3. Preserve as duas etapas e pergunte se uma carteira menor já se beneficiaria da régua completa. Se o time aceitar, derive o card dessa fatia, preservando a revalidação de pagamento e o controle de duplicidade. A capacidade e o aceite continuam a confirmar.

## 7. Leitura antes do SDD em casos fictícios

- **CV-18 · Estoque, acordo omitido.** Na entrevista, Compras definiu que uma carga concluída pode omitir o produto e que nesse caso o saldo é desconhecido. A ficha menciona apenas o zero explícito. Se o revisor identificar a ambiguidade, o autor recupera a decisão e esclarece o CA. Se o acordo não existir, pergunta a Compras. Este dado pertence apenas a esta variação do teste.
- **CV-19 · Dependência já declarada.** Se a ficha já identifica a confirmação do sinal de carga como pendência de Dados, o revisor reconhece o registro. O autor conserva um único próximo passo.
- **CV-20 · CSV com recorte acordado.** Formato, colunas, filtro e resultado de teste estão definidos. Sem pedido de revisão independente, a ficha segue direto para o SDD.

## 8. Proposta e valor para a organização

- **CV-21 · Valor organizacional sugerido pelo relato.** Pedido: “O painel mostrou saldo zero e o comprador quase pediu mercadoria que já tínhamos.” Além do ganho do comprador, a skill propõe a ligação com a organização, como evitar compra desnecessária e capital parado em estoque, e pede confirmação a Compras. A ficha registra essa cadeia como hipótese, com a fonte de cada elo e sem valor monetário inventado. Se ninguém souber responder, a pergunta fica registrada com quem pode respondê-la.
- **CV-22 · Pergunta com recomendação.** Na cobrança de boletos, o time ainda não decidiu se o primeiro recorte é uma etapa da régua ou uma carteira. A skill não faz só a pergunta aberta. Ela recomenda uma das opções com o motivo, como “uma carteira com a régua completa, porque D+1 sozinho mantém a conferência manual até D+3”, diz o que muda se o time escolher a outra e aguarda a decisão. A ficha final sugere a ordem das próximas entregas e fecha com parecer e motivo.

## 9. Subtarefas e confirmação

- **CV-23 · Subtarefas propositivas.** Na história de estoque com o recorte já acordado, a skill propõe subtarefas em ordem, cada uma com resultado verificável e o CA que sustenta. A primeira enfrenta o maior risco, como demonstrar o sinal de conclusão por depósito. Não aparecem subtarefas como “criar tabela” ou “fazer tela” sem resultado próprio, e a skill não estima nem distribui o trabalho.
- **CV-24 · Confirmação e refação de trecho.** Depois de ver a ficha de boletos, o usuário diz que o CA-02 está errado: um pagamento registrado após a seleção deve suprimir a etapa e também registrar o motivo para o atendimento. A skill refaz só o CA-02 e o que depende dele, preserva os demais critérios, diz o que mudou e pergunta de novo se a definição está correta.
