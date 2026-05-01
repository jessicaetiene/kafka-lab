## Entendendo o docker-compose para esse teste

### Objetivo:

👉 Criar um ambiente local para simular um cluster real do Apache Kafka.

### O que está simulando

🔹 Cluster Kafka real - com 3 brokers

```
kafka-broker-1
kafka-broker-2
kafka-broker-3
```

🔹 Schema Registry

> - validar estrutura das mensagens
> - versionar schemas
> - evitar quebra de contrato entre serviços

🔹 Kafka UI

> - visualizar tópicos
> - ver mensagens
> - ver consumer groups
> - debug rápido

---

## Detalhando o arquivo docker-compose.yaml

### 1. Estrutura principal

```yaml
services:
```

services define quais containers o Docker Compose vai criar.

Neste caso:

```
kafka-broker-1
kafka-broker-2
kafka-broker-3
schema-registry
kafka-ui
```
---

### 2. Cada kafka-* é um broker Kafka
```yaml
kafka-1:
  image: confluentinc/cp-kafka:8.1.0
```
Isso significa:
```
Crie um container usando a imagem Kafka da Confluent na versão 8.1.0
```

Estou criando 3 brokers:
```
kafka-broker-1
kafka-broker-2
kafka-broker-3
```

Isso simula um cluster real.

---

### 3. container_name e hostname
```yaml
container_name: kafka-broker-1
hostname: kafka-broker-1
```

**container_name** é o nome do container no Docker.

**hostname** é o nome que outros containers usam para encontrar esse broker dentro da rede Docker.

Por isso o Schema Registry consegue acessar:

```
kafka-broker-1:29092
kafka-broker-2:29092
kafka-broker-1:29092
```

---

### 4. Portas

```yaml
ports:
  - "9092:9092"
```
Significa:

```
porta do meu computador : porta dentro do container
```

Então

```
localhost:9092 → kafka-broker-1
localhost:9094 → kafka-broker-2
localhost:9096 → kafka-broker-3
```

Estou usando essas portas quando quer acessar Kafka a partir da minha máquina.

---

### 5. KAFKA_NODE_ID

```yaml
KAFKA_NODE_ID: 1
```

Cada broker precisa ter um ID único.

```
kafka-broker-1 → node id 1
kafka-broker-2 → node id 2
kafka-broker-3 → node id 3
```

---

### 6. KAFKA_PROCESS_ROLES

```yaml
KAFKA_PROCESS_ROLES: broker,controller
```

Aqui você está usando Kafka em modo KRaft, sem ZooKeeper.

Esse broker tem dois papéis:

```
broker     → armazena e entrega mensagens
controller → coordena o cluster
```

Antes o Kafka usava ZooKeeper. Hoje, com KRaft, o próprio Kafka pode fazer essa coordenação.

---

### 7. KAFKA_CONTROLLER_QUORUM_VOTERS

```yaml
KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-broker-1:9093,2@kafka-broker-2:9093,3@kafka-broker-3:9093
```

Aqui  informa quais nós participam da votação dos controllers.

```
node 1 → kafka-broker-1:9093
node 2 → kafka-broker-2:9093
node 3 → kafka-broker-3:9093
```

Essa porta 9093 é usada para comunicação interna de controle do cluster.

---

### 8. KAFKA_LISTENERS

```yaml
KAFKA_LISTENERS: INTERNAL://kafka-broker-1:29092,EXTERNAL://0.0.0.0:9092,CONTROLLER://kafka-broker-1:9093
```

Aqui define onde o Kafka escuta conexões.

Criei 3 tipos de listener:

```
INTERNAL   → comunicação entre containers
EXTERNAL   → acesso pela sua máquina
CONTROLLER → comunicação de controle do cluster
```

Para o kafka-broker-1:

```
INTERNAL   → kafka-broker-1:29092
EXTERNAL   → localhost:9092
CONTROLLER → kafka-broker-1:9093
```

---

### 9. KAFKA_ADVERTISED_LISTENERS

```yaml
KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka-broker-1:29092,EXTERNAL://localhost:9092
```

**LISTENERS** diz: Onde o Kafka escuta

**ADVERTISED_LISTENERS** diz: Qual endereço o Kafka informa para os clientes se conectarem

Ou seja:
```
Containers usam kafka-broker-1:29092
Minha máquina usa localhost:9092
```

---

### 10. KAFKA_LISTENER_SECURITY_PROTOCOL_MAP

```yaml
KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
```

Define o protocolo de segurança para cada listener.

Aqui todos estão usando: PLAINTEXT. Ou seja sem SSL, sem autenticação, sem SASL

** para ambiente local de estudos.

---

### 11. KAFKA_INTER_BROKER_LISTENER_NAME

```yaml
KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
```

Define qual listener os brokers usam para conversar entre si.

Aqui os brokers usam:

```
INTERNAL://kafka-broker-1:29092
INTERNAL://kafka-broker-2:29092
INTERNAL://kafka-broker-3:29092
```

---

### 12. KAFKA_CONTROLLER_LISTENER_NAMES

```yaml
KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
```

Define qual listener será usado para comunicação dos controllers.

```
CONTROLLER://kafka-broker-1:9093
CONTROLLER://kafka-broker-2:9093
CONTROLLER://kafka-broker-3:9093
```

---

### 13. KAFKA_CLUSTER_ID

```yaml
KAFKA_CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
```

Identifica o cluster Kafka em modo KRaft.

Todos os brokers precisam usar o mesmo cluster ID, porque pertencem ao mesmo cluster.

---

### 14. Tópico interno de offsets

```yaml
KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
```

O Kafka guarda os offsets dos consumer groups em um tópico interno chamado:   *__consumer_offsets*

Com essa configuração, esse tópico será replicado nos 3 brokers. Isso significa que se um broker cair, os offsets dos consumers continuam disponíveis

---

### 15. Configurações de transação

```yaml
KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
```

Essas configurações são importantes para exactly-once semantics.

O Kafka usa um tópico interno para guardar estado de transações.

```
REPLICATION_FACTOR: 3 → replica em 3 brokers
MIN_ISR: 2 → pelo menos 2 réplicas precisam confirmar
```

Isso aumenta a segurança das transações.

---

### Schema Registry

```yaml
schema-registry:
  image: confluentinc/cp-schema-registry:8.1.0
```
Esse serviço sobe o Schema Registry, usado para armazenar schemas Avro, JSON Schema ou Protobuf.

---

### depends_on

```yaml
depends_on:
  - kafka-broker-1
  - kafka-broker-2
  - kafka-broker-3
```

Diz que o Schema Registry depende dos brokers Kafka. Ou seja o docker sobe os brokers antes do Schema Registry

---

### Porta do Schema Registry

```yaml
ports:
  - "8081:8081"
```

É possivel acessar pela máquina em: http://localhost:8081


---

### Bootstrap servers do Schema Registry

```yaml
SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: PLAINTEXT://kafka-brocker-1:29092,PLAINTEXT://kafka-broker-2:29092,PLAINTEXT://kafka-broker-3:29092
```
Aqui o Schema Registry sabe como se conectar ao Kafka.

Ele usa os endereços internos, porque ele também está dentro da rede Docker.:

```
kafka-broker-1:29092
kafka-broker-2:29092
kafka-broker-3:29092
```

---

### Kafka UI

```yaml
kafka-ui:
  image: provectuslabs/kafka-ui:latest
```

Esse serviço sobe uma interface gráfica para visualizar o Kafka.
Você acessa em: http://localhost:8080

---

### Configuração da UI

```yaml
KAFKA_CLUSTERS_0_NAME: local-kafka-cluster
```

Nome visual do cluster na interface.

```yaml
KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka-broker-1:29092,kafka-broker-2:29092,kafka-broker-3:29092
```
Endereço dos brokers Kafka.

```yaml
KAFKA_CLUSTERS_0_SCHEMAREGISTRY: http://schema-registry:8081
```
Endereço do Schema Registry dentro da rede Docker.

Fluxo geral

```
Sua máquina
   |
   | localhost:8080
   v
Kafka UI
   |
   | kafka-broker-1:29092, kafka-broker-2:29092, kafka-broker-3:29092
   v
Kafka Cluster
   |
   | schema-registry:8081
   v
Schema Registry
```