---
tags: [refinamento]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Somos do time de produto. Revise este card:

Título: Permitir baixar o relatório de pedidos em CSV.
Escopo acordado: colunas número do pedido, data, cliente, valor e status; separador ponto e vírgula.
CA-01: ao clicar em Exportar, o arquivo é baixado com as cinco colunas.

O cliente relatou que perde os filtros ao exportar: filtra os pedidos pelo status "pendente" e o CSV vem com todos os pedidos.
