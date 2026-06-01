# CRM SureCred

CRM simples e no-code para a SureCred, construído sobre **Google Sheets**
(banco de dados) + **Google AppSheet** (interface web e mobile). Pensado para o
mercado de **crédito**: leads, funil de negociação, follow-ups e propostas
enviadas a bancos.

## O que tem aqui

| Arquivo | Para que serve |
|---------|----------------|
| `ROTEIRO-CLIQUE-A-CLIQUE.md` | **Comece por aqui.** Cada clique explicado, modo fácil (~15 min) |
| `GUIA-APPSHEET.md` | Versão mais técnica/completa do passo a passo (views, slices, automações) |
| `MODELO-DE-DADOS.md` | Todas as tabelas, colunas, tipos e relações |
| `planilha/*.csv` | Templates prontos para importar no Google Sheets |

## Estrutura do CRM

```
Clientes (leads)  →  Oportunidades (funil)  →  Propostas (valores/bancos)
                          ↑
                     Atividades (follow-ups / agenda)
```

- **Clientes** — cadastro de leads e clientes (contato, origem, responsável).
- **Oportunidades** — o funil de vendas: produto de crédito, estágio, valor.
- **Atividades** — ligações, WhatsApp, reuniões e tarefas com data/lembrete.
- **Propostas** — proposta enviada ao banco, valor aprovado, taxa, parcelas, comissão.

## Início rápido

1. Importe os 4 CSVs de `planilha/` para uma planilha Google chamada `CRM SureCred`
   (uma aba por arquivo: `Clientes`, `Oportunidades`, `Atividades`, `Propostas`).
2. Em https://www.appsheet.com → **Create app → Start with existing data** →
   selecione a planilha.
3. Siga o `GUIA-APPSHEET.md` para ajustar tipos, criar o **Funil (Kanban)**,
   a **Agenda** e compartilhar com o time.

> Detalhe importante: o app do AppSheet é montado no site da AppSheet com a conta
> Google da empresa — por isso o que está versionado aqui é a **estrutura de dados
> + o guia**. Em poucos minutos o time tem o CRM rodando no celular e no navegador.

## Próximos passos sugeridos
- Trocar `Responsavel` (texto) por um campo de e-mail e aplicar **Security Filters**
  para cada vendedor ver só os seus registros.
- Criar um **Dashboard** com crédito ganho no mês e oportunidades por estágio.
- Configurar **Bots de automação** para lembretes de follow-up.
