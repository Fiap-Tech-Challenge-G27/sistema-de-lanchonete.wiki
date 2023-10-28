# 1. Domain Storytelling

1. Realização do pedido e pagamento

![](https://github.com/hiagofss/fiap-tech-challenge-01/blob/main/docs/Pedido%20e%20Pagamento_2023-10-28.png?raw=true)

2. Preparação e entrega do pedido

![Preparação e entrega](https://github.com/hiagofss/fiap-tech-challenge-01/blob/main/docs/Prepara%C3%A7%C3%A3o%20e%20Entrega_2023-10-28.png?raw=true)

# 2. Linguagem Ubíqua e Glossário da Linguagem

![Shape1](RackMultipart20231027-1-geuuet_html_3250f920c94fe518.gif)
Para o sistema de controle de pedidos da lanchonete, a seguinte linguagem ubíqua será usada:

**Pedido** : Um pedido feito por um cliente que inclui um ou mais produtos selecionados.

**Produto** : Um elemento do menu que pode ser adicionado a um pedido, como por exemplo hambúrguer, batatas fritas ou bebida.

**Cliente** : Uma pessoa que faz pedidos e tem informações pessoais armazenadas no sistema.

**Cozinheiro:** Um funcionário que recebe os pedidos, identifica os itens que fazem parte deles e os prepara conforme as informações recebidas, verificando se há customizações em cada produto.

**Preparação do Pedido** : O processo de montar os itens selecionados de um pedido e garantir que sejam preparados corretamente antes da entrega ao cliente.

**Pagamento** : A ação de transferir fundos em troca dos itens pedidos no pedido. Isso pode incluir diferentes métodos de pagamento, como cartão de crédito, débito ou pagamento em dinheiro.

**Entrega** : O processo de levar os itens pedidos pelo cliente até um local específico, de acordo com as informações de endereço fornecidas.

# 3. Classificação do Domínio e Subdomínios
![Shape2](RackMultipart20231027-1-geuuet_html_3250f920c94fe518.gif)
## Domínio

**Lanchonete** : Gerenciamento das operações de comercialização de alimentos e bebidas, como receber pedidos, preparar alimentos e entregar pedidos.

## Subdomínios Principais

**Gestão de Pedidos** : Lidar com a criação, modificação e acompanhamento de pedidos, incluindo a coordenação entre itens, clientes e pagamentos.

## Subdomínios Genéricos

**Gestão de Clientes** : Tratar informações de clientes, como nome, endereço e histórico de pedidos.

**Gestão de Pagamentos** : Lidar com as operações de pagamento, incluindo métodos de pagamento e transações financeiras.

**Gestão de Entregas** : Gerenciar o processo de entrega de pedidos, incluindo informações de endereço e status de entrega.

## Subdomínios de Suporte

**Gestão de Categorias** : Organizar produtos em categorias para facilitar a seleção e visualização.

**Gestão de Produtos** : Selecionar e gerenciar produtos que serão comercializados pela lanchonete.

# 4. Mapa de Contexto
![Shape3](RackMultipart20231027-1-geuuet_html_3250f920c94fe518.gif)

![](https://github.com/hiagofss/fiap-tech-challenge-01/blob/main/docs/Event%20Storming-Context%20Map.drawio.png?raw=true)

Como mencionado anteriormente, o sistema de controle de pedidos interage diretamente com os seguintes subdomínios:

**Gestão de Pedidos** : O subsistema de controle de pedidos é o núcleo da lanchonete e se comunica diretamente com os serviços de gestão de clientes, pagamentos e entregas.

**Gestão de Clientes** : O sistema precisa obter informações dos clientes para associá-los aos pedidos e gerenciar o histórico.

**Gestão de Pagamentos** : Para concluir os pedidos, o sistema se comunica com o subsistema de gestão de pagamentos.

**Gestão de Preparação** : Para concluir os pedidos, o sistema se comunica com o subsistema de gestão de pagamentos.

**Gestão de Entregas** : O subsistema de controle de pedidos coordena a entrega de pedidos e obtém informações de entrega daqui.

# 5. Dicionário do Event Storming

![Shape4](RackMultipart20231027-1-geuuet_html_3250f920c94fe518.gif)

Como parte do Event Storming, aqui estão alguns eventos relevantes que podem ser modelados no sistema de controle de pedidos da lanchonete:

**Pedido Criado** : Um evento que ocorre quando um cliente cria um novo pedido no sistema.

**Pedido Modificado** : Indica que houve uma modificação no status ou conteúdo de um pedido (por exemplo, adição de um produto adicional).

**Pagamento Solicitado** : Este evento sinaliza que um pagamento foi solicitado e o sistema fica aguardando interação do cliente.

**Pagamento Realizado** : Este evento sinaliza que um pagamento foi concluído com sucesso e o pedido pode prosseguir.

**Entrega Agendada** : Indica que uma entrega está agendada e pronta para ser processada, comunicando-se com o serviço de entrega.

**Produto Adicionado** : Um evento que ocorre quando um produto é adicionado a um pedido, com informações sobre o produto e a quantidade.

**Produto Customizado** : Um evento que ocorre quando um produto adicionado a um pedido é customizado com as escolhas específicas do cliente.

# 6. Processo de construção do Event Storming
![Shape5](RackMultipart20231027-1-geuuet_html_3250f920c94fe518.gif)

![](https://github.com/hiagofss/fiap-tech-challenge-01/blob/main/docs/Event%20Storming-Desenvolvimento.drawio.png?raw=true)

# 7. Event Storming com Agregados
 ![Shape6](RackMultipart20231027-1-geuuet_html_3250f920c94fe518.gif)

![](https://github.com/hiagofss/fiap-tech-challenge-01/blob/main/docs/Event%20Storming-Final.drawio.png?raw=true)