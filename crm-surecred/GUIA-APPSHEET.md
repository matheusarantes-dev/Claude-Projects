# Guia de Montagem — CRM SureCred no AppSheet

Tempo estimado: **30 a 45 minutos**. Não precisa programar.

Pré-requisitos:
- Conta Google da SureCred (Gmail ou Google Workspace).
- Acesso ao Google Sheets e ao AppSheet (https://www.appsheet.com — gratuito para começar).

---

## Etapa 1 — Criar a planilha base no Google Sheets

1. Acesse https://sheets.google.com e crie uma planilha em branco.
2. Renomeie para **`CRM SureCred`**.
3. Você terá uma aba (`Página1`). Vamos criar **4 abas**, uma para cada CSV
   desta pasta `planilha/`. Crie/renomeie as abas com **exatamente** estes nomes:
   - `Clientes`
   - `Oportunidades`
   - `Atividades`
   - `Propostas`
4. Para cada aba, importe o CSV correspondente:
   - Menu **Arquivo → Importar → Fazer upload** e escolha o arquivo (ex.: `Clientes.csv`).
   - Em "Local de importação", selecione **"Substituir a planilha atual"** (com a aba certa aberta) ou **"Inserir nova(s) planilha(s)"** e depois renomeie.
   - Em "Tipo de separador", deixe **Detectar automaticamente** (os arquivos usam vírgula).
   - Confirme. A primeira linha são os **cabeçalhos** (nomes das colunas).
5. Confira: cada aba deve ter o cabeçalho na linha 1 e as linhas de exemplo abaixo.

> As linhas de exemplo servem para o AppSheet "adivinhar" o tipo de cada coluna.
> Você pode apagá-las depois que o app estiver pronto.

---

## Etapa 2 — Criar o app no AppSheet

1. Acesse https://www.appsheet.com e clique em **Sign in** com a conta Google da SureCred.
2. Clique em **Create → App → Start with existing data**.
3. Em **Add data source**, escolha **Google Sheets** e selecione a planilha **`CRM SureCred`**.
4. O AppSheet cria o app usando a primeira aba. Dê o nome ao app: **`CRM SureCred`**.

---

## Etapa 3 — Adicionar as 4 tabelas

No menu lateral **Data**:
1. A primeira aba (provavelmente `Clientes`) já entrou. Clique em **+ New Table /
   Add Table** e adicione `Oportunidades`, `Atividades` e `Propostas`
   (todas da mesma planilha).
2. Para cada tabela, em **Are updates allowed?**, marque **Updates, Adds, Deletes**.

---

## Etapa 4 — Ajustar os tipos das colunas

Abra **Data → Columns** e ajuste por tabela conforme o `MODELO-DE-DADOS.md`.
Os pontos mais importantes:

### Tabela Clientes
- `ID_Cliente`: marque como **KEY** (ícone de chave). Type = **Text**.
  Em **Initial value**, coloque `UNIQUEID()` para gerar IDs automáticos.
- `Nome`: type **Name** e marque como **LABEL** (ícone de etiqueta).
- `Telefone`: type **Phone**. `Email`: type **Email**.
- `Origem`, `Status`: type **Enum** e preencha os "Valid values" (ver modelo).
- `Data_Cadastro`: type **Date**, Initial value `TODAY()`.
- `Observacoes`: type **LongText**.

### Tabela Oportunidades
- `ID_Oportunidade`: **KEY**, Initial value `UNIQUEID()`.
- `Titulo`: **LABEL**.
- `ID_Cliente`: type **Ref**, Source table = **Clientes**.
- `Produto`, `Estagio`, `Motivo_Perda`: type **Enum** (valores no modelo).
  - No `Estagio`, em **Display → Input mode**, escolha **Buttons** para ficar visual.
- `Valor_Credito`: type **Price**, moeda **R$ (BRL)**.
- `Probabilidade`: type **Percent**.
- `Data_Abertura`: **Date**, Initial value `TODAY()`.
- `Motivo_Perda`: em **Show?** use a fórmula `[Estagio] = "Fechado-Perdido"`
  (só aparece quando a oportunidade é perdida).

### Tabela Atividades
- `ID_Atividade`: **KEY**, Initial value `UNIQUEID()`.
- `Descricao`: **LABEL**.
- `ID_Cliente`: **Ref → Clientes**. `ID_Oportunidade`: **Ref → Oportunidades**.
- `Tipo`: **Enum**. `Concluida`: type **Enum** com valores `Sim`/`Não` (ou **Yes/No**).
- `Data_Hora`: type **DateTime**.

### Tabela Propostas
- `ID_Proposta`: **KEY**, Initial value `UNIQUEID()`.
- `ID_Oportunidade`: **Ref → Oportunidades**. `ID_Cliente`: **Ref → Clientes**.
- `Valor_Solicitado`, `Valor_Aprovado`, `Comissao`, `Valor_Parcela`: type **Price (R$)**.
- `Taxa_Juros_Mensal`: type **Decimal**.
- `Parcelas`: type **Number**.
- `Status_Proposta`, `Banco_Instituicao`: type **Enum**.

> Após criar as **Ref**, o AppSheet cria automaticamente as visões "filhas"
> (ex.: dentro de um Cliente você verá as Oportunidades, Atividades e Propostas dele).

---

## Etapa 5 — Montar as telas (Views)

No menu **App → Views (UX)**:

1. **Funil (Pipeline) — visão principal**
   - New View → Name: `Funil` → For this data: **Oportunidades** → View type: **Deck**
     ou **Kanban**.
   - Em **Kanban**, configure **Group by = Estagio**. Você arrasta os cards entre os
     estágios (Novo → Contato → ... → Fechado-Ganho). É a tela mais útil do CRM.

2. **Clientes**
   - View type **Table** ou **Deck**, ordenado por `Nome`. Search habilitado.

3. **Agenda / Follow-ups**
   - For data: **Atividades** → View type **Calendar**, Start = `Data_Hora`.
   - Crie também uma view **Table** filtrada por "minhas pendências":
     use um **Slice** (ver Etapa 6).

4. **Propostas**
   - View type **Table**, agrupada por `Status_Proposta`.

5. **Dashboard (opcional)**
   - View type **Dashboard** reunindo: Funil + gráfico de Oportunidades por Estágio
     + total de crédito ganho no mês.

Coloque `Funil`, `Clientes`, `Agenda` e `Propostas` na **barra de navegação inferior**
(em "Position: menu/bottom bar").

---

## Etapa 6 — Slices úteis (filtros salvos)

Em **Data → Slices → New Slice**:
- **Minhas atividades pendentes**: tabela Atividades, filtro
  `AND([Concluida] = "Não", [Responsavel] = USEREMAIL())` — ajuste se o
  responsável não for o e-mail.
- **Oportunidades em aberto**: tabela Oportunidades, filtro
  `NOT(IN([Estagio], LIST("Fechado-Ganho","Fechado-Perdido")))`.
- **Propostas aprovadas no mês**: filtro
  `AND([Status_Proposta]="Aprovada", MONTH([Data_Proposta])=MONTH(TODAY()))`.

---

## Etapa 7 — Automação (opcional, mas recomendado)

Em **Automation → Bots**:
- **Lembrete de follow-up**: quando uma Atividade tem `Data_Hora` chegando e
  `Concluida = "Não"`, envie e-mail/notificação ao `Responsavel`.
- **Nova oportunidade ganha**: quando `Estagio` muda para `Fechado-Ganho`,
  notifique o gestor / registre a comissão.
- **Lead novo sem contato**: se um Cliente está há X dias sem Atividade, alertar.

---

## Etapa 8 — Compartilhar com o time

1. Botão **Share** (canto superior direito).
2. Adicione os e-mails dos vendedores como **Users**.
3. Defina permissões. Para limitar o que cada um vê, use **Security → Filters**
   (ex.: cada vendedor vê só os registros onde `Responsavel = USEREMAIL()`).
4. Os vendedores instalam o app no celular pelo app **AppSheet** (iOS/Android)
   ou acessam pelo navegador.

---

## Dicas finais
- **Backup**: a planilha é o banco de dados. Ative o histórico de versões do
  Google Sheets e evite renomear colunas direto na planilha (faça pelo AppSheet
  e clique em **Regenerate Structure** quando alterar colunas na planilha).
- **Plano gratuito** do AppSheet cobre prototipagem e poucos usuários; para uso
  em produção com vários vendedores, avalie o plano pago (cobrança por usuário).
- Comece simples: Funil + Clientes + Atividades. Adicione Propostas e automações
  depois que o time pegar o ritmo.
