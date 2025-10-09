# IzziOrder - Sistema de Gerenciamento de Pedidos

<p align="center">
  <img src="https://github.com/user-attachments/assets/14c39c0c-e29a-496a-aade-8c45bd1491f0" alt="Logo IzziOrder" width="500"/>
</p>


## 1. Descrição do Projeto
O **IzziOrder** é um software de gerenciamento de pedidos desenvolvido para restaurantes, lanchonetes e estabelecimentos do setor alimentício, proporcionando agilidade, organização e eficiência no atendimento. O sistema permite que garçons e atendentes registrem pedidos de forma rápida, enviando-os automaticamente para a cozinha. Também oferece gestão de mesas, controle de comandas, relatórios de vendas e integração com pagamentos digitais, otimizando o tempo e reduzindo erros.

---

## 2. Levantamento de Requisitos

### 2.1 Fontes dos Requisitos
- Entrevista com Maria Karina (Dom Burguer)  
- Formulário Google Forms aplicado a:  
  - Maria Karina de Freitas Lima (Dom Burguer)  
  - Edvaldo (Conveniência GUT GUT)

### 2.2 Perguntas do Formulário
1. Porte do estabelecimento  
2. Quantidade de atendentes, garçons e cozinheiros  
3. Atendimento presencial, delivery ou retirada  
4. Integração com aplicativos de entrega  
5. Gestão atual dos pedidos  
6. Modalidade de pedidos (balcão, mesa, app)  
7. Necessidade de cardápio digital  
8. Personalização de pedidos  
9. Observações especiais por pedido  
10. Envio automático para cozinha  
11. Formas de pagamento aceitas  
12. Pagamento no ato ou fechamento da conta  
13. Divisão de conta  
14. Emissão de nota fiscal integrada  
15. Controle de estoque  
16. Relatórios de vendas  
17. Relatórios de itens mais vendidos e horários de pico  
18. Perfis de acesso  
19. Controle de login individual  
20. Registro de comissão/desempenho  
21. Dispositivos suportados  
22. Funcionamento offline  
23. Sistema local ou online  
24. Integração com impressoras/tablets  
25. Programa de fidelidade  
26. Armazenamento de dados de clientes  
27. Acompanhamento de status do pedido  

Link com respostas detalhadas: [Entrevista IzzyOrder](https://docs.google.com/spreadsheets/d/1l2GXbLj3CA8v6P-Y-8ZJ5eeZE6FH7vCspIPJgvWF-E4/edit?usp=sharing)

---

## 3. Histórias de Usuário e Requisitos

### 3.1 Histórias do Atendente
| HU | Descrição | Requisitos |
|----|-----------|------------|
| HU01 | Conectar com impressora via Bluetooth e imprimir comandas | RF01, RF02 |
| HU02 | Escolher quantidade de cópias da comanda | RF03 |
| HU03 | Registrar pedidos digitalmente | RF04 |
| HU04 | Registrar pedidos do balcão | RF05 |
| HU05 | Registrar pedidos para retirada | RF06 |
| HU06 | Registrar pedidos de delivery com endereço | RF07 |
| HU07 | Ser notificado quando o cliente finalizar pedido | RF08 |
| HU08 | Aprovar pedidos antes de enviar à cozinha | RF09 |
| HU09 | CRUD de pedidos | RF10, RF11, RF12, RF13 |
| HU10 | Editar adicionais dos itens | RF14 |
| HU11 | Alterar pedidos em andamento | RF15 |
| HU12 | Dividir a conta entre várias pessoas | RF16 |
| HU13 | Usar o sistema em qualquer dispositivo | RNF01 |

### 3.2 Histórias do Gerente
| HU | Descrição | Requisitos |
|----|-----------|------------|
| HU14 | Emitir nota fiscal | RF17 |
| HU15 | Relatórios de consumo de ingredientes | RF18 |
| HU16 | Relatórios de vendas (diário, semanal, mensal) | RF19 |
| HU17 | Relatórios de itens mais vendidos e horários de pico | RF20, RF21 |
| HU18 | Controlar login de funcionários | RF22 |
| HU19 | Definir ações restritas por perfil | RF23, RNF02 |
| HU20 | Relatórios de desempenho individual | RF24 |
| HU21 | Registrar rendimento/comissão | RF25 |
| HU22 | Adicionar itens no menu | RF42 |
| HU23 | Editar itens no menu | RF44 |
| HU24 | Excluir itens no menu | RF45 |

### 3.3 Histórias do Cliente
| HU | Descrição | Requisitos |
|----|-----------|------------|
| HU25 | Acessar cardápio online | RF26 |
| HU26 | Escolher forma de pagamento | RF27 |
| HU27 | Pagar online ao término do pedido | RF28 |
| HU28 | Alterar pedido após iniciado | RF29 |
| HU29 | Registrar observações especiais | RF30 |
| HU30 | Acompanhar status do pedido | RF31 |
| HU31 | Pagar no fechamento da conta | RF32 |

---

## 4. Requisitos Adicionais

### 4.1 Requisitos Funcionais
- RF34: Confirmação do pedido pelo atendente  
- RF35: Impressão opcional da comanda  
- RF36: Pedidos identificados pelo número da mesa  
- RF37: Pedido salvo após confirmação  
- RF38: Confirmação automática de pedidos  
- RF39: Pedido com valor total  
- RF40: Sistema de fidelidade  
- RF41: Armazenamento de dados do cliente

### 4.2 Requisitos Não-Funcionais
- RNF03: Funcionamento offline  
- RNF04: Armazenamento local  

---

## 5. Plano de Atividades

### 5.1 Estrutura do Projeto
- **2025.2:** Construção do MVP  
  - React/Tailwind CSS (Frontend)  
  - Firebase (Backend)  
- **2026.1:** Produto completo  
  - API em Java com Docker  
  - Frontend aprimorado  

### 5.2 Sprints Planejadas

#### Sprint 01 (15/08/2025 - 29/08/2025)
- Criação do projeto  
- Debate sobre ferramentas  
- Repositório inicial  
- Coleta de requisitos  
- Modelagem de HU  
- Levantamento de requisitos  
- Criação da logo  

#### Sprint 02 (29/08/2025 - 12/09/2025)
- Implementar HU29  
- Frontend (React)  
- Backend (Firebase)  
- Adicionais de pedidos  

#### Sprint 03 (12/09/2025 - 26/09/2025)
- Registro de pedidos via atendente  
- Criar perfis de usuários  
- CRUD de pedidos  

#### Sprint 04 (26/09/2025 - 10/10/2025)
- Telas de login e recuperação de senha  
- Responsividade  
- Conexão com Firebase  
- Testes de autenticação e responsividade  
- Notificações de erro  

#### Sprint 05 (10/10/2025 - 24/10/2025)
- MVP 1.0 completo  
- Segunda entrevista com clientes  
- Ajustes de interface e novos requisitos  
- CRUD de funcionários  
- Testes e correções  

#### Sprint 06 (24/10/2025 - 07/11/2025)
- Pivotação de requisitos  
- Emissão de comanda e nota fiscal  
- Conexão Bluetooth/Wi-Fi  
- Testes  

#### Sprint 07 (07/11/2025 - 21/11/2025)
- Melhoria de requisitos e interfaces  
- Testes adicionais  

#### Sprint 08 (21/11/2025 - 02/12/2025)
- Revisão completa da interface e funcionalidades  
- Entrega do IzziOrder 2.0  
- Relatórios de uso do Firebase  

---

## 6. Referências
- [Entrevista IzzyOrder](https://docs.google.com/spreadsheets/d/1l2GXbLj3CA8v6P-Y-8ZJ5eeZE6FH7vCspIPJgvWF-E4/edit?usp=sharing)  

