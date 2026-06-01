# Roteiro Clique-a-Clique — CRM SureCred (modo fácil)

> Feito para seguir SEM pensar. Faça um passo de cada vez, na ordem.
> Onde estiver "👉 clique", é só clicar exatamente no que está escrito.
> Tempo total: ~15 minutos.

---

# PARTE 1 — Montar a planilha (Google Sheets)

**1.1** Abra o navegador e vá em **https://sheets.google.com**

**1.2** 👉 clique no botão **"+ Em branco"** (quadrado colorido com um "+").
Vai abrir uma planilha nova.

**1.3** No canto superior esquerdo, onde está escrito **"Planilha sem título"**,
👉 clique e digite: `CRM SureCred` → aperte **Enter**.

**1.4** Lá embaixo, na esquerda, tem uma aba escrita **"Página1"**.
👉 dê **dois cliques** nela e digite: `Clientes` → aperte **Enter**.

**1.5** Agora vamos importar o primeiro arquivo:
- 👉 menu **Arquivo** (em cima, à esquerda) → 👉 **Importar**.
- 👉 aba **"Fazer upload"** → 👉 **"Procurar"** (ou arraste o arquivo).
- Escolha o arquivo **`Clientes.csv`** (está na pasta `planilha/` deste projeto).
- Em **"Importar local"**, 👉 escolha **"Substituir planilha atual"**.
- Em **"Tipo de separador"**, deixe **"Detectar automaticamente"**.
- 👉 clique em **"Importar dados"**.

✅ A aba Clientes agora tem os títulos na primeira linha e 3 linhas de exemplo.

**1.6** Criar a 2ª aba:
- Lá embaixo, à esquerda da aba "Clientes", 👉 clique no **"+"** (sinal de mais).
- Vai aparecer "Página2". 👉 dê dois cliques e renomeie para `Oportunidades`.
- Com essa aba aberta, repita o **1.5**, mas escolha o arquivo **`Oportunidades.csv`**.

**1.7** Repita para criar mais duas abas:
- Aba `Atividades` → importe **`Atividades.csv`**.
- Aba `Propostas` → importe **`Propostas.csv`**.

✅ No final você tem 4 abas embaixo: **Clientes | Oportunidades | Atividades | Propostas**.
A planilha salva sozinha. Pode fechar.

---

# PARTE 2 — Criar o app no AppSheet

**2.1** Vá em **https://www.appsheet.com**

**2.2** 👉 clique em **"Sign in"** (canto superior direito) → 👉 **"Sign in with Google"**.
Use o **mesmo e-mail Google** onde você criou a planilha.

**2.3** Na tela inicial, 👉 clique no botão **"Create"** → **"App"** →
**"Start with existing data"**.

**2.4** Vai pedir um nome. Digite: `CRM SureCred`. 👉 clique em **"Choose your data"**.

**2.5** 👉 clique em **"Google Sheets"** → procure e 👉 clique na planilha
**`CRM SureCred`** → confirme.

⏳ Espere alguns segundos. O AppSheet monta um app inicial sozinho usando a
aba **Clientes**. Pronto, seu app já existe!

---

# PARTE 3 — Adicionar as outras 3 tabelas

**3.1** No menu da esquerda, 👉 clique no ícone **"Data"** (parece um cilindro/banco de dados).

**3.2** Você verá a tabela **Clientes** já lá. 👉 clique em **"+ Add Table"**
(ou "New Table").

**3.3** Aparece a lista de abas da planilha. 👉 marque **Oportunidades** →
👉 **"Add this table"**. Repita para **Atividades** e **Propostas**.

✅ Agora aparecem 4 tabelas na lista da esquerda.

---

# PARTE 4 — Ajustes mínimos (só o essencial)

> O AppSheet adivinha quase tudo certo. Vamos só confirmar 3 coisas por tabela:
> a CHAVE, o RÓTULO e os campos de ligação (Ref). Faça com calma.

### 4.1 — Conectar as tabelas (o passo mais importante)
Dentro de **Data**, 👉 clique na tabela **Oportunidades** → aba **"Columns"**.
- Ache a linha **`ID_Cliente`**. Na coluna **"Type"**, 👉 clique e escolha **"Ref"**.
- Vai abrir uma opção **"Source table"** → 👉 escolha **"Clientes"**. ✅

Repita a mesma ideia:
- Tabela **Atividades** → `ID_Cliente` = **Ref → Clientes**; `ID_Oportunidade` = **Ref → Oportunidades**.
- Tabela **Propostas** → `ID_Oportunidade` = **Ref → Oportunidades**; `ID_Cliente` = **Ref → Clientes**.

👉 Depois de cada mudança, clique em **"Save"** (canto superior direito).

### 4.2 — IDs automáticos (pra não digitar à mão)
Em cada tabela, na aba **Columns**, ache a coluna de **chave** (a que tem o ícone
de 🔑 chave: `ID_Cliente`, `ID_Oportunidade`, `ID_Atividade`, `ID_Proposta`):
- 👉 clique no **lápis** (editar) dessa linha.
- No campo **"Initial value"**, digite: `UNIQUEID()`
- 👉 **"Done"**. Assim cada novo registro ganha um ID sozinho.

👉 **Save**.

### 4.3 — Datas preenchidas sozinhas
- Tabela **Clientes** → coluna `Data_Cadastro` → lápis → **Initial value** = `TODAY()` → Done.
- Tabela **Oportunidades** → coluna `Data_Abertura` → **Initial value** = `TODAY()` → Done.
- Tabela **Propostas** → coluna `Data_Proposta` → **Initial value** = `TODAY()` → Done.

👉 **Save**.

> Pode parar por aqui e já usar o app! As próximas partes deixam ele mais bonito.

---

# PARTE 5 — Criar a tela do FUNIL (a mais útil)

**5.1** No menu da esquerda, 👉 clique no ícone **"Views"** (parece um celular/telas).

**5.2** 👉 clique em **"+ New View"**.
- **View name**: digite `Funil`.
- **For this data**: 👉 escolha **Oportunidades**.
- **View type**: 👉 escolha **"deck"** e depois mude para **"kanban"** (se aparecer)
  — o kanban é o quadro de colunas que você arrasta.

**5.3** Logo abaixo, ache **"Group by"** → 👉 escolha **`Estagio`**.

**5.4** 👉 **Save**.

✅ Abra a pré-visualização (o celular do lado direito): você verá as colunas
**Novo, Contato, Qualificação, Proposta, Negociação, Fechado-Ganho, Fechado-Perdido**.
Dá pra **arrastar** os cartões de uma coluna pra outra. Esse é o seu funil de vendas!

---

# PARTE 6 — Criar a AGENDA (follow-ups)

**6.1** Em **Views**, 👉 **"+ New View"**.
- **View name**: `Agenda`.
- **For this data**: **Atividades**.
- **View type**: **"calendar"**.
- **Start**: 👉 escolha **`Data_Hora`**.

**6.2** 👉 **Save**.

✅ Agora suas ligações/reuniões aparecem num calendário.

---

# PARTE 7 — Organizar o menu de baixo

**7.1** Em **Views**, role até **"Primary navigation"** (menu de baixo do app).

**7.2** Deixe nessa ordem (arrastando se precisar): **Funil**, **Clientes**,
**Agenda**, **Propostas**.

**7.3** 👉 **Save**.

---

# PARTE 8 — Compartilhar com o time

**8.1** No canto superior direito, 👉 clique em **"Share"** (ícone de pessoas).

**8.2** Digite o **e-mail de cada vendedor** → 👉 **"Add"**.

**8.3** 👉 **Save**. Eles vão receber um convite e podem abrir pelo navegador
ou instalando o app **"AppSheet"** no celular (Play Store / App Store).

---

# 🎉 Pronto!
Você tem um CRM funcional: cadastra cliente → cria oportunidade → arrasta no funil
→ registra follow-up na agenda → lança a proposta. Tudo salvo na sua planilha Google.

---

## Travou em algum passo?
- O botão tem um nome diferente do que está aqui? Me diga o que aparece na tela
  (ou mande um print) que eu te falo onde clicar.
- Quer apagar as 3 linhas de exemplo depois? Abra a planilha, selecione as linhas
  2, 3 e 4 de cada aba e apague. O app continua funcionando.
- Mudou algo direto na planilha (coluna nova)? No AppSheet vá em **Data → tabela →
  Regenerate Structure** para ele reconhecer.
