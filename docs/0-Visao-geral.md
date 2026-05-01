## Laboratório Kafka

Test e estudos realizados para treinar e aprender sobre Kafka

### O que é Kafka?

O Apache Kafka é uma plataforma de streaming de eventos distribuída, de código aberto e altamente escalável. Originalmente desenvolvido pelo LinkedIn e posteriormente doado para a Apache Software Foundation, ele foi projetado para lidar com altos volumes de dados em tempo real.

Em termos simples, o Kafka atua como uma "espinha dorsal" (ou backbone) de dados, permitindo que diferentes sistemas publiquem, armazenem, processem e assinem fluxos de dados de forma assíncrona e tolerante a falhas.

### Principais Conceitos

Para compreender o funcionamento do Kafka, é importante conhecer sua arquitetura e seus componentes fundamentais:

**Evento (Record / Message)**: O registro de um fato ocorrido no sistema (por exemplo, "Usuário fez login" ou "Preço da criptomoeda atualizado").

**Tópico (Topic):** Uma categoria ou nome de feed para o qual os registros são publicados. Funciona de forma análoga a uma tabela em um banco de dados ou a uma pasta em um sistema de arquivos.

**Partição (Partition):** Os tópicos são divididos em partições, que ficam armazenadas nos servidores. As partições permitem a escalabilidade horizontal, pois podem ser distribuídas entre múltiplos nós.

**Produtores (Producers):** Aplicações ou serviços que enviam (publicam) eventos para os tópicos do Kafka.

**Consumidores (Consumers):** Aplicações ou serviços que leem os eventos dos tópicos, podendo se organizar em grupos (Consumer Groups) para dividir o volume de processamento.

**Brokers:** Servidores que compõem o cluster do Kafka. Eles armazenam os dados, recebem as escritas e atendem às leituras.

![alt text](/images/visao-geral-kafka.png)

### Por que utilizar o Kafka?
**Desacoplamento:** Permite que sistemas se comuniquem sem saber quem está do outro lado, facilitando a alteração ou a substituição de serviços independentemente.

**Alta Performance (Throughput):** Projetado para processar milhões de mensagens por segundo com latência extremamente baixa.

**Tolerância a Falhas e Persistência:** As mensagens são gravadas em disco, o que significa que podem ser retidas pelo tempo necessário e não se perdem em caso de falhas.

**Escalabilidade:** É possível adicionar novos nós ao cluster sem tempo de inatividade.

### Casos de Uso Comuns
Arquitetura Orientada a Eventos: Comunicação ágil e assíncrona entre microsserviços.

**Processamento de Streams:** Integração com motores de processamento (como Apache Flink ou Spark Streaming) para análise de dados em tempo real.

**Centralização de Logs:** Coleta de logs de diferentes servidores e aplicações para um armazenamento central.

**Event Sourcing:** Armazenamento de todas as alterações de estado como uma sequência de eventos.