# Sistema de Pedidos - Documentação de Histórias de Usuário e Requisitos

## 2.1 Histórias de Usuário (HU) - Com Requisitos (RF e RNF)

### 2.1.1 Histórias do Atendente

#### HU01 – Conectar com impressora e imprimir comanda
**Como** Atendente  
**Quero** conectar com a impressora via Bluetooth e imprimir a comanda  
**Para que** a cozinha possa se organizar de forma eficiente.

**Descrição:**  
O atendente deve poder emparelhar o sistema com uma impressora Bluetooth e enviar comandas automaticamente a partir de pedidos.

**Critérios de Aceitação:**
- O sistema permite buscar e conectar as impressoras disponíveis via Bluetooth.  
- É possível selecionar a impressora padrão para envio de comandas.  
- O atendente consegue imprimir a comanda diretamente de um pedido ou de múltiplos pedidos em fila.  
- O sistema confirma o sucesso da impressão ou exibe erro se não for possível conectar.

**Requisitos Relacionados:**  
- RF01 – O sistema deve permitir a conexão via Bluetooth com impressoras.  
- RF02 – O sistema deve permitir a impressão de comandas.

---

#### HU02 – Escolher quantidade de cópias da comanda
**Como** Atendente  
**Quero** escolher a quantidade de cópias da comanda  
**Para que** a cozinha e o cliente recebam a quantidade correta.

**Descrição:**  
O atendente poderá definir quantas cópias devem ser impressas para cada pedido.

**Critérios de Aceitação:**
- O sistema permite selecionar de 1 até um número definido de cópias.  
- O número de cópias selecionado é respeitado na impressão.  
- Alterações no número de cópias podem ser feitas antes de enviar para impressão.

**Requisito Relacionado:**  
- RF03 – O sistema deve permitir selecionar a quantidade de cópias da comanda.

---

#### HU03 – Registrar todos os pedidos digitalmente
**Como** Atendente  
**Quero** registrar todos os pedidos digitalmente  
**Para que** substituir o papel e evitar erros de anotação.

**Descrição:**  
O sistema oferece uma interface para registrar pedidos, armazenando todas as informações digitalmente, incluindo itens, adicionais e observações.

**Critérios de Aceitação:**
- Todos os pedidos são salvos digitalmente no sistema.  
- É possível consultar pedidos anteriores sem necessidade de papel.  
- Os dados do pedido ficam disponíveis para impressão e histórico de vendas.

**Requisito Relacionado:**  
- RF04 – O sistema deve registrar pedidos digitalmente.

---

#### HU04 – Registrar pedidos feitos no balcão
**Como** Atendente  
**Quero** registrar pedidos feitos no balcão  
**Para que** atender clientes que pedem diretamente no local.

**Descrição:**  
O sistema deve permitir o registro rápido de pedidos do balcão, incluindo itens adicionais e forma de pagamento.

**Critérios de Aceitação:**
- O atendente consegue iniciar pedidos do balcão rapidamente.  
- O sistema associa automaticamente o tipo de pedido “balcão”.  
- Pedidos do balcão são incluídos na listagem de pedidos ativos para a cozinha.

**Requisito Relacionado:**  
- RF05 – O sistema deve permitir registrar pedidos do tipo balcão.

---

#### HU05 – Registrar pedidos para retirada no local
**Como** Atendente  
**Quero** registrar pedidos para retirada no local  
**Para que** o cliente possa buscar o pedido sem problemas.

**Descrição:**  
O sistema permite registrar pedidos específicos para retirada, com identificação de horário e responsável.

**Critérios de Aceitação:**
- É possível registrar pedidos com a opção “retirada no local”.  
- O sistema permite adicionar horário previsto de retirada.  
- O pedido é identificado para fácil localização na retirada.

**Requisito Relacionado:**  
- RF06 – O sistema deve permitir registrar pedidos para retirada no local.

---

#### HU06 – Registrar pedidos de delivery com endereço e dados de entrega
**Como** Atendente  
**Quero** registrar pedidos de delivery com endereço e dados de entrega  
**Para que** o pedido chegue corretamente ao cliente.

**Descrição:**  
O sistema permite registrar todos os dados necessários para pedidos delivery, incluindo endereço completo, telefone e observações do cliente.

**Critérios de Aceitação:**
- O atendente consegue inserir endereço completo e telefone do cliente.  
- É possível adicionar observações específicas para entrega (ex.: interfone, ponto de referência).  
- O pedido de delivery é identificado e separado dos demais pedidos internos.  
- O sistema confirma que os dados do cliente foram salvos corretamente.

**Requisito Relacionado:**  
- RF07 – O sistema deve permitir registrar pedidos de delivery com endereço e dados de entrega.

---

#### HU07 – Ser notificado quando o cliente finalizar o pedido
**Como** Atendente  
**Quero** ser notificado quando o cliente finalizar o pedido  
**Para que** possa confirmar se seu pedido será feito ou não.

**Descrição:**  
O sistema envia notificações em tempo real ao atendente quando o cliente conclui o pedido no aplicativo ou via site.

**Critérios de Aceitação:**
- O atendente recebe uma notificação imediata ao cliente finalizar o pedido.  
- O sistema permite visualizar o resumo do pedido antes de aprovar.  
- Notificações incluem número do pedido e identificação do cliente.

**Requisito Relacionado:**  
- RF08 – O sistema deve notificar o atendente quando o cliente finalizar o pedido.

---

#### HU08 – Aprovar pedidos antes de enviar à cozinha
**Como** Atendente  
**Quero** aprovar pedidos antes de enviá-los à cozinha  
**Para que** reduzir erros e garantir que o pedido esteja correto.

**Descrição:**  
O atendente deve revisar todos os itens, adicionais e observações antes de confirmar o pedido para a cozinha.

**Critérios de Aceitação:**
- O sistema apresenta todos os itens do pedido para conferência.  
- O atendente pode aprovar ou corrigir o pedido antes de enviá-lo.  
- O pedido só é enviado à cozinha após aprovação.  
- É possível cancelar a aprovação caso haja erro detectado.

**Requisito Relacionado:**  
- RF09 – O sistema deve permitir aprovar pedidos antes de enviá-los à cozinha.

---

#### HU09 – Criar, visualizar, atualizar e excluir pedidos
**Como** Atendente  
**Quero** criar, visualizar, atualizar e excluir pedidos  
**Para que** gerenciar cada pedido de cliente de forma eficiente e sem erros.

**Descrição:**  
O sistema deve permitir total controle sobre os pedidos, oferecendo funcionalidades completas de CRUD (Create, Read, Update, Delete).

**Critérios de Aceitação:**
- É possível criar novos pedidos rapidamente.  
- O atendente consegue consultar todos os pedidos ativos e históricos.  
- Pedidos podem ser alterados, incluindo itens, quantidade e adicionais.  
- Pedidos podem ser excluídos com confirmação de segurança para evitar erros.

**Requisitos Relacionados:**  
- RF10 – O sistema deve permitir criar pedidos.  
- RF11 – O sistema deve permitir visualizar pedidos.  
- RF12 – O sistema deve permitir atualizar pedidos.  
- RF13 – O sistema deve permitir excluir pedidos.

---

#### HU10 – Editar adicionais de cada item do pedido
**Como** Atendente  
**Quero** editar adicionais de cada item do pedido  
**Para que** personalizar os pedidos de acordo com a preferência do cliente.

**Descrição:**  
O sistema permite adicionar, remover ou alterar complementos de cada item de forma rápida e intuitiva.

**Critérios de Aceitação:**
- O atendente consegue adicionar ou remover adicionais antes de enviar o pedido à cozinha.  
- Alterações são refletidas automaticamente no valor total do pedido.  
- É possível salvar observações específicas sobre cada item.

**Requisito Relacionado:**  
- RF14 – O sistema deve permitir editar adicionais dos itens do pedido.

---

#### HU11 – Alterar pedidos em andamento
**Como** Atendente  
**Quero** poder alterar pedidos caso o cliente mude de decisão  
**Para que** adicionar, modificar ou cancelar itens do pedido.

**Descrição:**  
O sistema permite alterações em pedidos já iniciados, mantendo rastreabilidade e consistência.

**Critérios de Aceitação:**
- O atendente pode adicionar itens adicionais a pedidos existentes.  
- É possível modificar quantidade ou adicionais de itens.  
- O sistema atualiza automaticamente o valor total após qualquer alteração.  
- O pedido permanece vinculado à mesa ou tipo de pedido correspondente.

**Requisito Relacionado:**  
- RF15 – O sistema deve permitir alterar pedidos em andamento (adicionar, modificar ou cancelar itens).

---

#### HU12 – Dividir conta entre várias pessoas
**Como** Atendente  
**Quero** poder dividir a conta entre várias pessoas de um grupo  
**Para que** facilitar o pagamento de forma justa e rápida.

**Descrição:**  
O sistema permite dividir o valor total do pedido entre múltiplos clientes, podendo atribuir itens específicos a cada pessoa.

**Critérios de Aceitação:**
- É possível dividir a conta em partes iguais ou atribuir itens específicos a cada pessoa.  
- O sistema calcula automaticamente o valor de cada parte, incluindo taxas e adicionais.  
- O atendente pode gerar contas separadas ou um resumo consolidado para pagamento.

**Requisito Relacionado:**  
- RF16 – O sistema deve permitir dividir a conta entre várias pessoas.

---

#### HU13 – Usar o sistema em qualquer dispositivo
**Como** Atendente  
**Quero** usar o sistema em qualquer dispositivo  
**Para que** atender clientes de forma flexível, sem depender de um único equipamento.

**Descrição:**  
O sistema deve ser compatível com celulares, tablets e computadores, mantendo todas as funcionalidades.

**Critérios de Aceitação:**
- O sistema funciona em diferentes tamanhos de tela e resoluções.  
- Todas as funcionalidades de registro, edição e aprovação de pedidos estão disponíveis em qualquer dispositivo.  
- Dados são sincronizados corretamente entre dispositivos em tempo real.

**Requisito Relacionado:**  
- RNF01 – O sistema deve rodar em celulares, tablets e computadores.

---

#### HU14 – Realizar pedidos diretamente pelo mapa de mesas
**Como** Atendente  
**Quero** realizar pedidos diretamente pelo mapa de mesas  
**Para que** facilitar o atendimento e organizar os pedidos por mesa.

**Descrição:**  
Na tela de mesas, o atendente poderá clicar em uma mesa disponível e iniciar um pedido associado a ela, adicionando itens do cardápio e acompanhando o valor total.

**Critérios de Aceitação:**
- O atendente consegue abrir um pedido ao selecionar uma mesa.  
- Cada pedido fica vinculado à mesa correspondente.  
- O sistema calcula automaticamente o valor total do pedido.  
- Mesas ocupadas exibem status e valor atualizado do pedido.

**Requisito Relacionado:**  
- RF36 – Os pedidos criados pelo atendente deverão ser identificados pelo número da mesa.

---

### 2.1.2 Histórias do Gerente

#### HU15 – Emitir nota fiscal
**Como** Gerente  
**Quero** emitir nota fiscal  
**Para que** registrar as vendas de acordo com as exigências fiscais.

**Descrição:**  
O sistema deve permitir que o gerente gere notas fiscais de todos os pedidos, garantindo conformidade com a legislação vigente.

**Critérios de Aceitação:**
- O gerente consegue selecionar um pedido e emitir nota fiscal oficial (PDF ou XML).  
- O sistema valida automaticamente os dados fiscais do cliente antes da emissão.  
- O sistema registra a emissão no histórico de vendas para auditoria.  
- É possível enviar a nota para o cliente por e-mail ou imprimir.

**Requisito Relacionado:**  
- RF17 – O sistema deve permitir a emissão de nota fiscal.

---

#### HU16 – Visualizar relatórios de consumo de ingredientes
**Como** Gerente  
**Quero** visualizar relatórios de consumo de ingredientes em tempo real  
**Para que** identificar desperdícios e planejar compras de forma eficiente.

**Descrição:**  
O sistema deve fornecer relatórios detalhados sobre a utilização de cada ingrediente, permitindo análise rápida do estoque e consumo.

**Critérios de Aceitação:**
- Relatórios atualizam automaticamente conforme os pedidos são processados.  
- É possível filtrar por período (diário, semanal, mensal).  
- O relatório detalha quantidade utilizada, estoque atual e alertas de baixo estoque.  
- O gerente pode exportar o relatório em PDF ou Excel.

**Requisito Relacionado:**  
- RF18 – O sistema deve gerar relatórios de consumo de ingredientes em tempo real.

---

#### HU17 – Acesso à soma de vendas diária, semanal e mensal
**Como** Gerente  
**Quero** ter acesso à soma de vendas diária, semanal e mensal  
**Para que** monitorar o desempenho financeiro do estabelecimento.

**Descrição:**  
O sistema deve consolidar vendas por período e apresentar gráficos e valores totais para acompanhamento gerencial.

**Critérios de Aceitação:**
- Relatórios de vendas podem ser visualizados em tempo real.  
- É possível selecionar o período desejado (diário, semanal, mensal).  
- Valores incluem subtotal, impostos e descontos aplicados.  
- O gerente pode exportar ou imprimir o relatório.

**Requisito Relacionado:**  
- RF19 – O sistema deve fornecer relatórios de vendas diária, semanal e mensal.

---

#### HU18 – Relatórios sobre itens mais vendidos e horários de pico
**Como** Gerente  
**Quero** relatórios sobre itens mais vendidos e horários de pico  
**Para que** planejar estoque, equipe e promoções.

**Descrição:**  
O sistema deve gerar relatórios que identifiquem os produtos mais populares e os horários de maior movimento.

**Critérios de Aceitação:**
- Relatórios mostram ranking de itens mais vendidos em determinado período.  
- Relatórios indicam horários de maior demanda por dia ou semana.  
- É possível filtrar por categorias de produtos ou períodos específicos.  
- Os relatórios podem ser exportados para análise ou compartilhamento.

**Requisitos Relacionados:**  
- RF20 – O sistema deve fornecer relatórios de itens mais vendidos.  
- RF21 – O sistema deve fornecer relatórios de horários de pico.

---

#### HU19 – Controlar login de funcionários
**Como** Gerente  
**Quero** poder controlar o login de cada funcionário  
**Para que** garantir que apenas pessoas autorizadas acessem o sistema.

**Descrição:**  
O sistema deve permitir ao gerente criar, bloquear e monitorar logins, garantindo segurança e rastreabilidade.

**Critérios de Aceitação:**
- O gerente pode criar novos usuários e definir credenciais.  
- É possível bloquear ou desativar logins temporariamente.  
- O sistema registra data e hora de login e logout de cada funcionário.

**Requisito Relacionado:**  
- RF22 – O sistema deve permitir controlar o login de cada funcionário.

---

#### HU20 – Definir ações restritas por perfil de funcionário
**Como** Gerente  
**Quero** definir ações restritas a determinados funcionários  
**Para que** aumentar a segurança do sistema.

**Descrição:**  
O sistema deve permitir criar perfis de acesso distintos (admin, atendente) e atribuir permissões específicas.

**Critérios de Aceitação:**
- O gerente pode criar, editar ou remover perfis de acesso.  
- Cada perfil possui permissões específicas.  
- O sistema impede que usuários executem ações não autorizadas.  
- Alterações nos perfis são registradas para auditoria.

**Requisitos Relacionados:**  
- RF23 – O sistema deve permitir definir ações restritas por perfil de funcionário.  
- RNF02 – O sistema deve possuir diferentes perfis de acesso (admin, atendente).

---

#### HU21 – Visualizar relatórios de desempenho individual
**Como** Gerente  
**Quero** visualizar relatórios de desempenho individual  
**Para que** identificar quais funcionários estão gerando mais vendas ou apresentando mais erros.

**Descrição:**  
O sistema deve gerar relatórios detalhados por funcionário, mostrando métricas de vendas, cancelamentos e pedidos processados.

**Critérios de Aceitação:**
- É possível filtrar relatórios por período e funcionário.  
- Relatórios exibem número de vendas, valor total, cancelamentos de pedidos em atraso.  
- O gerente pode exportar os relatórios para análise ou reuniões de equipe.

**Requisito Relacionado:**  
- RF24 – O sistema deve fornecer relatórios de desempenho individual de funcionários.

---

#### HU22 – Registrar rendimento ou comissão de funcionários
**Como** Gerente  
**Quero** registrar rendimento ou comissão de funcionários  
**Para que** controlar pagamentos e incentivos corretamente.

**Descrição:**  
O sistema deve calcular automaticamente comissões ou permitir o registro manual de rendimentos individuais.

**Critérios de Aceitação:**
- O gerente consegue atribuir um percentual de comissão a cada funcionário.  
- É possível visualizar total de comissão acumulada por período.  
- O sistema atualiza automaticamente os valores de acordo com vendas realizadas.

**Requisito Relacionado:**  
- RF25 – O sistema deve registrar rendimento ou comissão de funcionários.

---

#### HU23 – Adicionar novos itens no menu
**Como** Gerente  
**Quero** poder adicionar novos itens no menu  
**Para que** manter o cardápio atualizado e flexível.

**Descrição:**  
O sistema permite cadastrar novos produtos, incluindo nome, descrição, preço, categoria e adicionais.

**Critérios de Aceitação:**
- O gerente consegue inserir todos os detalhes do item.  
- É possível associar categorias e definir disponibilidade.  
- O item é automaticamente disponibilizado para atendentes e clientes online.

**Requisito Relacionado:**  
- RF42 – O sistema deve permitir criar itens.

---

#### HU24 – Editar itens do menu
**Como** Gerente  
**Quero** poder editar itens no menu  
**Para que** atualizar informações, preços ou disponibilidade.

**Descrição:**  
O sistema permite modificar qualquer atributo do item cadastrado, garantindo que o cardápio esteja sempre correto.

**Critérios de Aceitação:**
- É possível alterar nome, descrição, preço e categoria do item.  
- Alterações são refletidas imediatamente no sistema para atendentes e clientes.  
- Histórico de alterações é registrado para auditoria.

**Requisito Relacionado:**  
- RF44 – O sistema deve permitir atualizar itens.

---

#### HU25 – Excluir itens do menu
**Como** Gerente  
**Quero** poder excluir itens do menu  
**Para que** remover produtos descontinuados ou indisponíveis.

**Descrição:**  
O sistema deve permitir remover itens do cardápio, garantindo que não fiquem disponíveis para pedidos futuros.

**Critérios de Aceitação:**
- O gerente deve confirmar a exclusão antes de remover o item.  
- O item excluído não pode ser adicionado a novos pedidos.  
- Histórico de exclusão é registrado para auditoria.

**Requisito Relacionado:**  
- RF45 – O sistema deve permitir excluir itens.

---

#### HU26 – Cadastrar e gerenciar mesas
**Como** Gerente  
**Quero** cadastrar e gerenciar a quantidade de mesas  
**Para que** o sistema represente corretamente a capacidade do estabelecimento.

**Descrição:**  
O gerente pode adicionar, editar ou remover mesas no sistema, garantindo que o mapa de mesas esteja sempre atualizado.

**Critérios de Aceitação:**
- O gerente consegue cadastrar novas mesas com identificador único.  
- As mesas existentes podem ser editadas ou removidas conforme necessidade.  
- O mapa de mesas é atualizado automaticamente após alterações.  
- O sistema permite adicionar mesas sem limite fixo, possibilitando expansão futura.

**Requisito Relacionado:**  
- RF46 – O sistema deve permitir que o gerente cadastre novas mesas com identificador único.

---

### 2.1.3 Histórias do Cliente

#### HU27 – Acessar cardápio online
**Como** Cliente  
**Quero** acessar o cardápio online por meio de um link  
**Para que** realizar meu pedido de casa.

**Descrição:**  
O sistema deve disponibilizar o cardápio em uma interface web acessível via link, permitindo ao cliente visualizar todos os itens.

**Critérios de Aceitação:**
- O cliente consegue abrir o cardápio pelo link em qualquer dispositivo.  
- O cardápio apresenta todos os itens do menu com preço, descrição e imagens (quando disponíveis).  
- É possível adicionar produtos ao pedido diretamente pelo cardápio online.  
- O sistema atualiza o cardápio automaticamente quando itens são adicionados, editados ou removidos pelo gerente.

**Requisito Relacionado:**  
- RF26 – O sistema deve disponibilizar o cardápio online acessível por link.

---

#### HU28 – Escolher forma de pagamento
**Como** Cliente  
**Quero** escolher a forma de pagamento do meu pedido  
**Para que** pagar sem complicação e de acordo com minha preferência.

**Descrição:**  
O sistema deve permitir que o cliente selecione entre diferentes métodos de pagamento disponíveis antes de finalizar o pedido.

**Critérios de Aceitação:**
- O cliente visualiza todas as formas de pagamento disponíveis (cartão, pix, dinheiro, etc.).  
- É possível alterar a forma de pagamento antes de concluir o pedido.  
- O método selecionado é registrado corretamente no pedido para conferência do atendente.

**Requisito Relacionado:**  
- RF27 – O sistema deve permitir escolher a forma de pagamento do pedido.

---

#### HU29 – Pagar pedido online no término
**Como** Cliente  
**Quero** pagar meu pedido no término do pedido online  
**Para que** concluir a compra de forma segura e prática.

**Descrição:**  
O sistema deve permitir que o cliente realize o pagamento online quando finalizar o pedido.

**Critérios de Aceitação:**
- O cliente consegue acessar a tela de pagamento ao finalizar o pedido.  
- O pagamento é processado de forma segura e registrado automaticamente no sistema.  
- O cliente recebe a confirmação do pagamento e do pedido.  
- Caso ocorra falha no pagamento, o cliente é informado e pode tentar novamente.

**Requisito Relacionado:**  
- RF28 – O sistema deve permitir pagamento online no término do pedido.

---

#### HU30 – Alterar pedido após iniciado
**Como** Cliente  
**Quero** poder alterar meu pedido  
**Para que** adicionar, modificar ou cancelar itens caso mude de ideia.

**Descrição:**  
O sistema deve permitir alterações no pedido já iniciado, mantendo o registro de mudanças para atualização do pedido em tempo real.

**Critérios de Aceitação:**
- É possível adicionar novos itens ao pedido após iniciado.  
- O cliente pode alterar quantidade, adicionais ou remover itens.  
- Todas as alterações atualizam automaticamente o valor total do pedido.  
- O sistema notifica o atendente sobre as mudanças realizadas pelo cliente.

**Requisito Relacionado:**  
- RF29 – O sistema deve permitir ao cliente alterar seu pedido após iniciado.

---

#### HU31 – Registrar observações especiais por item
**Como** Cliente  
**Quero** registrar observações especiais por item  
**Para que** alertar a cozinha sobre alergias ou restrições alimentares.

**Descrição:**  
O sistema deve permitir que o cliente adicione observações específicas para cada item.

**Critérios de Aceitação:**
- Cada item possui campo para observações ou instruções especiais.  
- Observações são visíveis ao atendente e à cozinha no momento do preparo.  
- O sistema salva todas as observações para histórico do pedido.  
- Observações podem incluir alergias, restrições ou preferências de preparo.

**Requisito Relacionado:**  
- RF30 – O sistema deve permitir registrar observações por item (ex.: alergias, restrições).

---

#### HU32 – Acompanhar status do pedido
**Como** Cliente  
**Quero** poder acompanhar o status do meu pedido  
**Para que** saber se ele está em análise, em preparação, em entrega ou entregue.

**Descrição:**  
O sistema deve apresentar o status em tempo real do pedido.

**Critérios de Aceitação:**
- O cliente visualiza o status atual do pedido em tempo real.  
- Status possíveis: “Em análise”, “Em preparação”, “Em entrega”, “Entregue”.  
- Alterações de status são atualizadas automaticamente sem necessidade de atualizar a página.  
- O cliente é notificado quando o pedido muda de status.

**Requisito Relacionado:**  
- RF31 – O sistema deve permitir acompanhar o status do pedido (em análise, em preparação, em entrega, entregue).

---

#### HU33 – Pagar no fechamento da conta
**Como** Cliente  
**Quero** ter a opção de pagar no fechamento da conta  
**Para que** ter maior flexibilidade no pagamento.

**Descrição:**  
O sistema deve permitir que o cliente escolha pagar no fechamento da conta em pedidos presenciais ou no local.

**Critérios de Aceitação:**
- O cliente pode selecionar a opção de pagamento no fechamento antes de finalizar o pedido.  
- O sistema bloqueia envio de pedido à cozinha até que a escolha de pagamento seja confirmada.  
- O valor total é registrado e atualizado para conferência do atendente no momento do pagamento.  
- É possível alternar entre pagamento online e no fechamento caso o cliente mude de decisão.

**Requisito Relacionado:**  
- RF32 – O sistema deve permitir pagar no fechamento da conta.

---

## 2.2 Requisitos (RF e RNF)

### 2.2.1 Requisitos Funcionais
- RF34 – O pedido do cliente deverá ser confirmado pelo atendente.  
- RF35 – Após o aceite do pedido, o atendente poderá optar por imprimir a comanda do pedido.  
- RF37 – O pedido deverá ser salvo após a sua confirmação pelo atendente.  
- RF38 – Os pedidos feitos pelo atendente terão confirmação automática.  
- RF39 – O pedido deve conter o valor total.  
- RF40 – O sistema deve possuir um sistema de fidelidade com o cliente.  
- RF41 – O sistema deve armazenar os dados dos clientes (local de entrega, nome, número, email).

### 2.2.2 Requisitos Não Funcionais
- RNF03 – O sistema deve funcionar offline quando não houver internet.  
- RNF04 – O sistema deve ter armazenamento local.
