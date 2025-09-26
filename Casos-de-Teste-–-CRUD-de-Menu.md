# 📄 Casos de Teste – Integração CRUD de Menu

## 📌 Informações Gerais
- **Módulo**: Menu  
- **Tabela**: `menu_items`  
- **Ferramenta**: Supabase  
- **Tipo de Teste**: Integração  
- **Objetivo**: Garantir que as operações CRUD (Create, Read, Update, Delete) funcionem corretamente para os itens de menu.  

---

## 🧪 Casos de Teste

### 🔹 Caso de Teste 01 – Criar Item de Menu
- **ID**: TC-001  
- **Descrição**: Validar se é possível criar um novo item de menu com dados válidos.  
- **Pré-condições**:
  - Banco de dados disponível.
  - Categoria de teste existente (`testCategoryId`).  
- **Passos**:
  1. Executar a operação `insert` na tabela `menu_items` com os dados:
     - `name`: "Item de Teste"
     - `description`: "Descrição do item de teste"
     - `price`: 10.5
     - `category_id`: `testCategoryId`
     - `available`: true
     - `image`: "/camera-off.svg"
     - `position`: 0
  2. Selecionar o item criado.  
- **Resultado Esperado**:
  - Nenhum erro retornado.
  - O campo `name` deve ser `"Item de Teste"`.
  - O registro deve possuir um `id` válido.  

---

### 🔹 Caso de Teste 02 – Atualizar Item de Menu
- **ID**: TC-002  
- **Descrição**: Validar se é possível atualizar um item de menu existente.  
- **Pré-condições**:
  - Um item de menu já criado (do **TC-001**).  
- **Passos**:
  1. Executar a operação `update` no item criado, alterando:
     - `name`: "Item de Teste Atualizado"
     - `price`: 15  
  2. Selecionar o item atualizado.  
- **Resultado Esperado**:
  - Nenhum erro retornado.
  - O campo `name` deve ser `"Item de Teste Atualizado"`.
  - O campo `price` deve ser `15`.  

---

### 🔹 Caso de Teste 03 – Buscar Item de Menu
- **ID**: TC-003  
- **Descrição**: Validar se é possível recuperar um item de menu existente pelo `id`.  
- **Pré-condições**:
  - Um item de menu atualizado (do **TC-002**).  
- **Passos**:
  1. Executar a operação `select` na tabela `menu_items` filtrando pelo `id`.  
- **Resultado Esperado**:
  - Nenhum erro retornado.
  - O campo `id` deve corresponder ao `createdItemId`.
  - O campo `name` deve ser `"Item de Teste Atualizado"`.  

---

### 🔹 Caso de Teste 04 – Deletar Item de Menu
- **ID**: TC-004  
- **Descrição**: Validar se é possível excluir um item de menu existente.  
- **Pré-condições**:
  - Um item de menu existente (do **TC-003**).  
- **Passos**:
  1. Executar a operação `delete` na tabela `menu_items` filtrando pelo `id`.  
  2. Tentar buscar o item novamente.  
- **Resultado Esperado**:
  - Nenhum erro retornado na exclusão.
  - A busca deve falhar (`fetchError` diferente de `null`).
  - Nenhum dado deve ser retornado (`data` deve ser `null`).  

---

## 📊 Resumo de Cobertura
- **Create** ✅  
- **Read** ✅  
- **Update** ✅  
- **Delete** ✅  
