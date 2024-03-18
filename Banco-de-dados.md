# Modelagem do banco de dados

![Modelagem do banco de dados](https://github.com/Fiap-Tech-Challenge-G27/fiap-tech-challenge-g27/blob/main/docs/Modelagem%20do%20Banco%20de%20Dados.jpeg?raw=true)

# Justificativa da escolha de banco de dados

O processo de escolha de banco de dados passa primeiro avaliar o que é importante para o sistema, e para esta análise preferimos comparar um conjunto típico de valores de sistemas de gerenciamento de banco de dados: consistência, disponibilidade e escalabilidade. Entretanto, pelos requisitos do Tech Challenge, a escalabilidade é imposta, cabendo a nós avaliar apenas entre disponibilidade e consistência. Dessa forma, a análise se tornará muito mais facilitada se inverter os sinais e avaliar qual tem menor valor: a indisponibilidade ou a inconsistência. Para isso vamos pensar em cenários típicos desses casos:

- O sistema fica totalmente indisponível por um tempo, e depois de uma intervenção rápida ele volta a funcionar.
- Se acontece alguma interrupção do sistema no meio de um pedido, ele pode ser realizado de maneira parcial:
  - O pagamento foi processado, mas foi na lista da cozinha para preparar o pedido
  - Apenas alguns produtos que foram pedidos serem adicionados ao pedido
  - O pedido foi finalizado pelo cozinheiro, mas o garçom nunca foi alertado sobre isso.
- Se acontecer alguma falha de conexão entre as máquinas que rodam o banco de dados, se ela priorizar a disponibilidade, elas vão começar a operar de maneira independente e os pedidos que foram registrados em uma não será replicado na outra, de forma que isso tem grandes possibilidades do pedido ser salvado em uma máquina e o backend tentar recuperar ele em outra máquina, causando um erro.

Avaliando esses casos, percebemos que os erros relacionados à indisponibilidade normalmente são totais e facilmente rastreáveis, e os erros relacionados à inconsistência são parciais e dificilmente rastreáveis.

Dessa maneira, podemos deduzir as consequências dos dois caminhos:

- Se priorizamos a consistência, o prejuízo causado pelas falhas de disponibilidade provavelmente serão constantes ao longo do tempo, por serem independentes e não se acumularem.
- Se priorizamos a disponibilidade, os prejuízos causados pelas falhas de consistência provavelmente apresentarão um padrão linear, por serem dependentes e se acumularem.

Dessa forma, escolhemos priorizar a consistência.

Aprofundando na parte da consistência, apesar de precisarmos de atomicidade, não precisamos de um sistema de isolamento, pois os requisitos simplesmente não abrem possibilidade de necessidade de dois serviços alterar o mesmo dado ao mesmo tempo, já que cada cliente vai ser tratado por vez em cada máquina. Acreditamos que podemos usar o nível _read uncommitted_ sem prejuízo da consistência dos dados, apesar da necessidade de testes. Adicionalmente, a não necessidade de isolamento implica que a escolha de seu nível muito provavelmente trará mudanças significativas de performance, de forma que não vale a pena mudá-la de início.

Definindo os valores, podemos passar para o próximo passo em avaliar qual instrumento se mais se alinha com eles. Basicamente a ferramenta escolhida precisa ter:

- Escalabilidade horizontal
- Tornar todos os nodos indisponíveis se for percebida a indisponibilidade de um deles
- Ter sistema de transação

Dado os requisitos, percebemos que não faz sentido abordar se adotaremos SQL e NoSQL diretamente, pois apesar de ter tendência dos bancos SQL seguirem aqueles princípios e os bancos de dados de dados NoSQL não, existem exceções e precisamos dos princípios diretamente. Entretanto, a nossa análise não vai evitar essa abordagem, apenas não iremos fazê-la diretamente: vamos listar um conjunto de bancos de dados, dos dois tipos, e eliminar eles com base nos requisitos listados.

Dentre o horizonte de possibilidade, pensamos nessas ferramentas:

- DynamoDB
- MongoDB
- MySQL
- SQL Server
- PostgreSQL
- Aurora
- Cassandra

A seguir, para cada um deles vou observar se se encaixa nos requisitos ou não.

A respeito do primeiro requisito, eliminamos o MySQL.
A respeito do segundo requisito, eliminados os DynamoDB, SQL Server e Cassandra.
A respeito do terceiro requisito, eliminados o MongoDB.

Restando apenas PostgreSQL e Aurora.

Por se tratarem de bancos de dados compatíveis, percebemos que a escolha entre o PostgreSQL e Aurora não é um problema real, por ser muito facilmente reversível. Por questão de custo optamos manter o PostgreSQL, de forma que deixamos o custo relativamente mais baixo e deixamos em aberto o uso futuro do Aurora.