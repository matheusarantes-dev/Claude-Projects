# CRM SureCred — AppSheet + Google Sheets

## Objetivo
CRM simples para a SureCred (mercado de crédito), no-code via Google AppSheet,
usando Google Sheets como banco de dados.

## Escopo (confirmado com o usuário)
- [x] Leads / Clientes
- [x] Funil / Pipeline (Oportunidades)
- [x] Atividades / Follow-ups
- [x] Propostas / Valores

## Plano
- [x] Definir modelo de dados (4 tabelas + valores de listas)
- [x] Gerar templates CSV prontos para importar no Google Sheets
- [x] Escrever dicionário de dados (colunas, tipos AppSheet, relações)
- [x] Escrever guia passo-a-passo de montagem no AppSheet
- [x] README com visão geral e início rápido
- [x] Commit + push na branch claude/epic-brown-0vHgJ

## Entregáveis
- `crm-surecred/README.md`
- `crm-surecred/GUIA-APPSHEET.md`
- `crm-surecred/MODELO-DE-DADOS.md`
- `crm-surecred/planilha/Clientes.csv`
- `crm-surecred/planilha/Oportunidades.csv`
- `crm-surecred/planilha/Atividades.csv`
- `crm-surecred/planilha/Propostas.csv`

## Review
- Modelo pensado para crédito: produtos (consignado, FGTS, pessoal...),
  valor de crédito, taxa, parcelas, comissão.
- Chaves com prefixo (CLI-, OPT-, ATV-, PRP-) para leitura humana e refs.
- Relações: Oportunidade -> Cliente; Atividade -> Cliente/Oportunidade;
  Proposta -> Oportunidade/Cliente.
- Não é possível criar a conta/app AppSheet por aqui (precisa do login Google
  da empresa); por isso entrego templates + guia para o time executar em minutos.
