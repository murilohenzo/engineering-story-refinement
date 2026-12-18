# Abrir chamado para a dupla de operação 30 dias antes do vencimento de um certificado dos gateways internos

*História fictícia do time de plataforma · Frente Operação. Origem: [teste da skill com a renovação de certificados](04-teste-da-skill-certificados.md).*

**Problema e público** — A dupla de operação em rodízio descobre tarde o vencimento dos certificados TLS dos gateways internos de APIs. No trimestre anterior, o time de Pagamentos avisou quando faltavam dois dias. O procedimento de GMUD padronizada pede cinco dias úteis de antecedência, então a troca seguiu como mudança emergencial. A troca em si leva cerca de uma hora. O atraso está na descoberta.

**Resultado e escopo** — Uma rotina diária consulta o certificado apresentado por cada um dos 14 endpoints dos gateways internos. Quando faltarem 30 dias corridos ou menos para o vencimento, ela abre um chamado na fila da dupla de operação com endpoint, data de vencimento, dias restantes e situação no cofre de segredos. Vale a data do certificado apresentado pelo endpoint, mesmo que o cofre registre outra. A dupla fecha o chamado após a renovação. Renovação automática, certificados públicos ou de parceiros e fechamento automático do chamado ficam fora deste recorte.

Com 30 dias de antecedência, a dupla consegue planejar a troca pela GMUD padronizada dentro do rodízio. Espera-se eliminar as renovações emergenciais causadas por descoberta tardia. Como sinal no uso, a referência da frente pode contar por trimestre as renovações que exigiram GMUD emergencial. Esse ganho é hipótese do piloto e não há meta acordada.

Próximas entregas sugeridas, em ordem: (1) renovação automática dos certificados que já estão no cofre, que tira a troca manual do rodízio depois que o aviso estiver confiável; (2) inclusão dos certificados públicos e de parceiros, cujo vencimento afeta clientes externos. A ordem depende de a referência da frente confirmar o valor de cada uma.

**Valor para a organização** — Um certificado vencido num gateway interno interrompe as chamadas dos sistemas que dependem dele. O relato mostra que Pagamentos usa esse gateway, pois foi quem percebeu o vencimento. A hipótese é que a entrega reduz o risco de indisponibilidade em fluxos de pagamento, além do retrabalho da dupla. Fontes: o consumo por Pagamentos vem do relato; o impacto de uma interrupção é hipótese a confirmar com Pagamentos, sem estimativa de perda. Se a entrega esperar, o próximo vencimento, em cerca de sete semanas, volta a depender de alguém perceber a tempo.

**Critérios de aceite propostos**

- **CA-01 · Antecedência.** Os dias restantes são a diferença entre a data de vencimento e a data da execução, ambas no calendário de São Paulo, sem considerar o horário. Um endpoint apresenta certificado com 30 dias restantes: a execução do dia abre um chamado de vencimento com os quatro dados. Com 31 dias restantes, nenhum chamado é aberto.
- **CA-02 · Sem duplicidade.** Já existe chamado de vencimento aberto para o mesmo endpoint. As execuções seguintes não abrem outro do mesmo tipo. Depois da renovação, com vencimento acima de 30 dias, nenhum chamado novo é aberto para esse endpoint.
- **CA-03 · Divergência com o cofre.** O cofre registra vencimento em 120 dias e o endpoint apresenta certificado que vence em 20. O chamado é aberto pela data do endpoint e indica a divergência. Um certificado instalado manualmente, fora do cofre, também é verificado e aparece como “fora do cofre”.
- **CA-04 · Falha de verificação.** O endpoint não responde à consulta. A rotina abre um chamado de “verificação falhou” para esse endpoint, sem data de vencimento. Enquanto ele estiver aberto, não abre outro de falha. Se o endpoint voltar a responder com 30 dias ou menos, a rotina abre o chamado de vencimento do CA-01. O de falha continua com a dupla.

**Pendência e próximo passo** — A estimativa do executor, 4 dias-pessoa, supera o saldo de 3 dias da reserva de operação do ciclo. A referência da frente leva ao responsável pela prioridade o impacto de esperar, o esforço, o saldo e a entrega que seria deslocada. O próximo vencimento conhecido ocorre em cerca de sete semanas. Em paralelo, Redes precisa liberar o acesso do orquestrador de jobs a 2 dos 14 endpoints. O pedido está aberto e o prazo ainda não foi informado. Enquanto isso, o time pode desenvolver e testar com os 12 endpoints liberados. Só a cobertura completa em produção fica bloqueada.

**Parecer recomendado: seguir com o recorte, sujeito à decisão de capacidade.** O recorte é pequeno, tem aceite acordado e protege um risco com data conhecida. A recomendação ao responsável pela prioridade é usar a reserva e deslocar 1 dia-pessoa de outra entrega, antes do próximo vencimento. A decisão é dele.

**Prontidão e conclusão**

DoR · Em refinamento.

- Problema, resultado e critérios claros: **atendida**. A dupla de operação acordou os quatro CAs no ensaio.
- Escopo e esforço cabem na capacidade: **a confirmar**. A estimativa excede a reserva e a decisão cabe ao responsável pela prioridade.
- Dependências para começar e aprovações: **atendida para iniciar**. O acesso aos 12 endpoints liberados permite desenvolver e testar. A liberação dos 2 restantes afeta apenas a cobertura completa em produção. A implantação do job em produção segue GMUD padronizada, necessária na entrega e não no início.
- Executor, validador e prazo: **a confirmar**. Validador proposto: referência da frente Operação. O executor depende da decisão de capacidade. Prazo: antes do próximo vencimento conhecido.

DoD · Evidência planejada. Em homologação, o executor registra uma execução com certificados de teste que vencem em 30 e 31 dias, um cofre divergente, um certificado fora do cofre e um endpoint inacessível que depois volta a responder com 20 dias restantes, junto dos chamados abertos na fila de teste (CA-01 a CA-04). Após a GMUD, a primeira execução em produção deve listar os 14 endpoints verificados ou com falha. O procedimento de renovação passa a citar o chamado como gatilho. A referência da frente Operação valida as evidências e registra o aceite no card. A execução e o aceite estão pendentes.
