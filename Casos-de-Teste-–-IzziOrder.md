# 📄 Casos de Teste - IzziOrder

<p align="center">
  <img src="https://github.com/user-attachments/assets/14c39c0c-e29a-496a-aade-8c45bd1491f0" alt="Logo IzziOrder" width="500"/>
</p>

## 🧠 Objetivo
Validar a integração entre o sistema **IzziOrder** e o **Supabase**, garantindo que as operações de **CRUD** (Create, Read, Update, Delete) funcionem corretamente nas tabelas principais do sistema:
- **Tables (Mesas)**
- **Menu Items (Itens do Cardápio)**
- **Orders (Pedidos)**

---

## ⚙️ Ambiente de Teste

- **Banco:** Supabase  
- **Tabela principal:** `tables`, `menu_items`, `orders`  
- **Ferramenta:** Jest (com suporte a `async/await`)  
- **Client:** `supabaseClient` localizado em `@/lib/supabase/supabaseClient`  
- **Estabelecimento de Teste:**  

---

## 🔌 Conexão com o Supabase

### 🎯 Objetivo
Garantir que a conexão com o Supabase esteja ativa e acessível em ambiente de teste.

### 🧪 Casos de Teste

| ID | Descrição | Passos | Resultado Esperado |
|----|------------|--------|--------------------|
| C001 | Verificar conexão bem-sucedida | 1. Importar `supabase` <br>2. Realizar `select()` em tabela conhecida | Retornar `data` válido e `error = null` |
| C002 | Testar conexão com tabela inexistente | 1. Tentar `select()` em tabela inexistente | Retornar `error` não nulo |

---


## 🍽️ Casos de Teste - Menu Item

### 🎯 Objetivo
Verificar as operações CRUD na tabela `menu_items`, que armazena os produtos do cardápio do estabelecimento.

### 🧪 Casos

#### ✅ Casos Válidos

| ID | Descrição | Dados de Entrada | Resultado Esperado |
|----|------------|------------------|--------------------|
| MI-1001 | Criar item válido | `{ name: "Coca-Cola", price: 5.00, category: "Bebidas", establishment_id: testEstablishmentId }` | Item criado com sucesso e ID retornado |
| MI-1002 | Atualizar preço de item existente | `price: 6.00` | Retorna `data` atualizado e `error = null` |
| MI-1003 | Buscar todos os itens do estabelecimento | `eq("establishment_id", testEstablishmentId)` | Retorna array com todos os itens |
| MI-1004 | Deletar item existente | `id` do item criado | Retorna confirmação da deleção |

#### ❌ Casos Inválidos

| ID | Descrição | Dados Inválidos | Resultado Esperado |
|----|------------|-----------------|--------------------|
| MI-2001 | Criar item sem nome | `{ price: 5.00 }` | Erro retornado pelo Supabase |
| MI-2002 | Inserir preço negativo | `{ name: "Suco", price: -3 }` | Inserção rejeitada |
| MI-2003 | Buscar itens de `establishment_id` inexistente | UUID inválido | Array vazio retornado |

---


## 🍴 Casos de Teste - Tables (Mesas)

### 🎯 Objetivo
Testar todas as operações CRUD na tabela `tables`, garantindo que apenas dados válidos sejam aceitos.

### 🧩 Estrutura de Teste
- CREATE → Criação de novas mesas  
- READ → Listagem das mesas  
- UPDATE → Atualização do número da mesa  
- DELETE → Exclusão de mesas

### ✅ Casos Válidos

| ID | Descrição | Dados de Entrada | Resultado Esperado |
|----|------------|------------------|--------------------|
| TB-1001 | Criar mesa válida (nº 1) | `{ table_number: 1, establishment_id: testEstablishmentId }` | Inserção bem-sucedida |
| TB-1002 | Criar mesa válida (nº 2) | `{ table_number: 2, establishment_id: testEstablishmentId }` | Inserção bem-sucedida |
| TB-1003 | Buscar mesas de um estabelecimento | `.eq("establishment_id", testEstablishmentId)` | Retornar array de mesas válidas |
| TB-1004 | Atualizar número da mesa | `table_number: 2 → 3` | Atualização confirmada |
| TB-1005 | Deletar mesa existente | `id` da mesa criada | Retornar sucesso e mesa removida |

### ❌ Casos Inválidos

| ID | Descrição | Dados Inválidos | Resultado Esperado |
|----|------------|-----------------|--------------------|
| TB-2001 | Inserir `table_number` negativo | `{ table_number: -1 }` | Erro retornado |
| TB-2002 | Inserir mesa sem `table_number` | `{ establishment_id }` | Inserção rejeitada |
| TB-2003 | Inserir mesa sem `establishment_id` | `{ table_number: 3 }` | Inserção rejeitada |
| TB-2004 | Atualizar mesa inexistente | `id` inválido | Nenhum dado retornado |
| TB-2005 | Duplicar número de mesa | `{ table_number: 1 }` já existente | Violação de unicidade |

---


## 🧾 Casos de Teste - Orders (Pedidos)

### 🎯 Objetivo
Verificar se o sistema cria, atualiza, lista e exclui pedidos corretamente, com integridade entre mesa e item.

### 🧪 Casos

#### ✅ Casos Válidos

| ID | Descrição | Dados de Entrada | Resultado Esperado |
|----|------------|------------------|--------------------|
| OR-1001 | Criar pedido válido | `{ table_id, menu_item_id, quantity: 2, status: "pending" }` | Pedido criado com sucesso |
| OR-1002 | Atualizar status do pedido | `status: "completed"` | Pedido atualizado com sucesso |
| OR-1003 | Buscar pedidos da mesa | `.eq("table_id", validTableId)` | Retorna lista de pedidos |
| OR-1004 | Deletar pedido | `id` do pedido criado | Pedido excluído corretamente |

#### ❌ Casos Inválidos

| ID | Descrição | Dados Inválidos | Resultado Esperado |
|----|------------|-----------------|--------------------|
| OR-2001 | Criar pedido sem `table_id` | `{ menu_item_id, quantity: 2 }` | Inserção rejeitada |
| OR-2002 | Criar pedido com `quantity` negativa | `{ quantity: -1 }` | Erro retornado |
| OR-2003 | Atualizar pedido inexistente | `id` inválido | Nenhum dado atualizado |
| OR-2004 | Criar pedido com `menu_item_id` inexistente | UUID inválido | Erro de integridade |

---


## 🧹 Pós-Condições
Após a execução dos testes:
- Todas as entidades criadas são **deletadas** do Supabase (`afterAll()`).
- O ambiente retorna ao estado limpo para evitar interferência entre execuções.

---


