# Modelo de Dados — CRM SureCred

O CRM usa **4 tabelas** (abas no Google Sheets). Cada tabela vira uma "Table"
no AppSheet. As relações são feitas por colunas de referência (`Ref`).

```
Clientes (1) ──< Oportunidades (1) ──< Propostas
   │                    │
   └──< Atividades >─────┘   (Atividade pode apontar p/ Cliente e Oportunidade)
```

---

## 1. Clientes  (Leads / Clientes)
Cadastro central de pessoas e empresas.

| Coluna           | Tipo AppSheet | Chave? | Observação |
|------------------|---------------|--------|------------|
| ID_Cliente       | Text          | ✅ KEY | Único. Formato `CLI-0001`. Pode ser gerado com `UNIQUEID()` |
| Nome             | Name          |        | Coluna de rótulo (LABEL) da tabela |
| Telefone         | Phone         |        | Habilita botão de ligar/WhatsApp |
| Email            | Email         |        | Habilita botão de e-mail |
| CPF_CNPJ         | Text          |        | |
| Empresa          | Text          |        | |
| Origem           | Enum          |        | Indicação, Site, Instagram, Google, WhatsApp, Outro |
| Responsavel      | Text / Enum   |        | Vendedor responsável |
| Status           | Enum          |        | Ativo, Inativo |
| Data_Cadastro    | Date          |        | `Initial value = TODAY()` |
| Observacoes      | LongText      |        | |

## 2. Oportunidades  (Funil / Pipeline)
Cada negociação de crédito. É o coração do funil.

| Coluna                    | Tipo AppSheet | Chave? | Observação |
|---------------------------|---------------|--------|------------|
| ID_Oportunidade           | Text          | ✅ KEY | Formato `OPT-0001` |
| ID_Cliente                | Ref → Clientes|        | Liga ao cliente |
| Titulo                    | Text          |        | LABEL da tabela |
| Produto                   | Enum          |        | Consignado, FGTS, Crédito Pessoal, Empréstimo Empresarial, Refinanciamento, Outro |
| Estagio                   | Enum          |        | Novo, Contato, Qualificação, Proposta, Negociação, Fechado-Ganho, Fechado-Perdido |
| Valor_Credito             | Price (R$)    |        | Valor pretendido |
| Probabilidade             | Percent       |        | 0 a 100 |
| Responsavel               | Text / Enum   |        | |
| Data_Abertura             | Date          |        | `Initial value = TODAY()` |
| Data_Prevista_Fechamento  | Date          |        | |
| Motivo_Perda              | Enum          |        | Preço/Taxa, Sem margem, Desistiu, Concorrente, Sem retorno (mostrar só se Estagio = Fechado-Perdido) |
| Observacoes               | LongText      |        | |

## 3. Atividades  (Follow-ups / Tarefas)
Histórico e tarefas futuras (ligações, mensagens, reuniões).

| Coluna           | Tipo AppSheet      | Chave? | Observação |
|------------------|--------------------|--------|------------|
| ID_Atividade     | Text               | ✅ KEY | Formato `ATV-0001` |
| ID_Cliente       | Ref → Clientes     |        | |
| ID_Oportunidade  | Ref → Oportunidades|        | Opcional |
| Tipo             | Enum               |        | Ligação, WhatsApp, Email, Reunião, Tarefa |
| Descricao        | Text               |        | LABEL |
| Data_Hora        | DateTime           |        | Quando deve/ocorreu |
| Concluida        | Enum (Yes/No)      |        | Sim / Não |
| Responsavel      | Text / Enum        |        | |

## 4. Propostas  (Propostas / Valores)
Propostas enviadas a bancos/instituições e seu desfecho.

| Coluna             | Tipo AppSheet      | Chave? | Observação |
|--------------------|--------------------|--------|------------|
| ID_Proposta        | Text               | ✅ KEY | Formato `PRP-0001` |
| ID_Oportunidade    | Ref → Oportunidades|        | |
| ID_Cliente         | Ref → Clientes     |        | |
| Banco_Instituicao  | Enum / Text        |        | Banco Pan, BV, Daycoval, etc. |
| Valor_Solicitado   | Price (R$)         |        | |
| Valor_Aprovado     | Price (R$)         |        | |
| Taxa_Juros_Mensal  | Decimal            |        | Ex.: 1.80 (% a.m.) |
| Parcelas           | Number             |        | |
| Valor_Parcela      | Price (R$)         |        | Pode virar coluna virtual |
| Status_Proposta    | Enum               |        | Em análise, Aprovada, Reprovada, Pago |
| Comissao           | Price (R$)         |        | |
| Data_Proposta      | Date               |        | `Initial value = TODAY()` |

---

## Colunas virtuais úteis (opcionais, criadas no AppSheet)
- **Clientes._Total_Credito_Ganho** = `SUM(Oportunidades[Valor_Credito])` filtrando `Estagio = "Fechado-Ganho"`.
- **Oportunidades._Dias_em_aberto** = `TODAY() - [Data_Abertura]`.
- **Propostas._Valor_Parcela** = `([Valor_Aprovado] * ([Taxa_Juros_Mensal]/100)) / (1 - (1+[Taxa_Juros_Mensal]/100)^(-[Parcelas]))` (Tabela Price/Decimal).

> Dica: deixe as colunas de chave (`ID_*`) preenchidas para os dados de exemplo,
> mas configure `Initial value = UNIQUEID()` ou uma fórmula de sequência para
> novos registros, para não precisar digitar à mão.
