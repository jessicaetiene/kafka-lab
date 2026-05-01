## Roteiro prático para criar e interagir com o cluster

### Subir o cluster

Na pasta onde está o docker-compose.yml executar o comando:

```bash
docker compose up -d
```

```bash
[+] Running 6/6
 ✔ Network kafka-lab_default     Created      0.1s 
 ✔ Container kafka-broker-1      Started      1.1s 
 ✔ Container kafka-broker-3      Started      1.1s 
 ✔ Container kafka-broker-2      Started      1.1s 
 ✔ Container schema-registry     Started      1.1s 
 ✔ Container kafka-ui            Started      1.1s 
```

### Validar containers:

```bash
docker compose ps
```

Deve aparecer algo como:

```bash
NAME              IMAGE                                   COMMAND                  SERVICE           CREATED         STATUS         PORTS
kafka-broker-1    confluentinc/cp-kafka:8.1.0             "/etc/confluent/dock…"   kafka-broker-1    5 minutes ago   Up 5 minutes   0.0.0.0:9092->9092/tcp
kafka-broker-2    confluentinc/cp-kafka:8.1.0             "/etc/confluent/dock…"   kafka-broker-2    5 minutes ago   Up 5 minutes   9092/tcp, 0.0.0.0:9094->9094/tcp
kafka-broker-3    confluentinc/cp-kafka:8.1.0             "/etc/confluent/dock…"   kafka-broker-3    5 minutes ago   Up 5 minutes   9092/tcp, 0.0.0.0:9096->9096/tcp
kafka-ui          provectuslabs/kafka-ui:latest           "/bin/sh -c 'java --…"   kafka-ui          5 minutes ago   Up 5 minutes   0.0.0.0:8080->8080/tcp
schema-registry   confluentinc/cp-schema-registry:8.1.0   "/etc/confluent/dock…"   schema-registry   5 minutes ago   Up 5 minutes   0.0.0.0:8081->8081/tcp
```

### Ver logs caso algo falhe

```bash
docker compose logs kafka-broker-1
docker compose logs schema-registry
docker compose logs kafka-ui
```

Para acompanhar em tempo real:

```bash
docker compose logs -f
```

---

### Validar Kafka UI

Abra no navegador: http://localhost:8080

![alt text](/images/kafka-ui-tela-inicial.png)

É possivel ver o cluster: **local-kafka-cluster**

---

### Validar Schema Registry

```bash
curl http://localhost:8081/subjects
```

se estiver vazio retornará : []

Significa que o Schema Registry está rodando, mas ainda não há schemas registrados.

---

### Listar tópicos Kafka

```bash
docker exec -it kafka-broker-1 kafka-topics \
  --bootstrap-server kafka-broker-1:29092 \
  --list
```

### Criar tópico pedidos

```bash
docker exec -it kafka-broker-1 kafka-topics \
  --create \
  --topic pedidos \
  --bootstrap-server kafka-broker-1:29092 \
  --partitions 3 \
  --replication-factor 3
```

output

```bash
Created topic pedidos.
```

### validar tópico pedidos

```bash
docker exec -it kafka-broker-1 kafka-topics \
  --bootstrap-server kafka-broker-1:29092 \
  --describe \
  --topic pedidos
```

output

```bash
Topic: pedidos	TopicId: sLqpcqmcQ7G7pBBLq4zg2Q	PartitionCount: 3	ReplicationFactor: 3	Configs: min.insync.replicas=1
	Topic: pedidos	Partition: 0	Leader: 3	Replicas: 3,1,2	Isr: 3,1,2	Elr: 	LastKnownElr: 
	Topic: pedidos	Partition: 1	Leader: 1	Replicas: 1,2,3	Isr: 1,2,3	Elr: 	LastKnownElr: 
	Topic: pedidos	Partition: 2	Leader: 2	Replicas: 2,3,1	Isr: 2,3,1	Elr: 	LastKnownElr: 

```

---

### Produzir mensagem simples sem Avro

```bash
docker exec -it kafka-broker-1 kafka-console-producer \
  --bootstrap-server kafka-broker-1:29092 \
  --topic pedidos
```

```json
{"id":"1","cliente":"John Doe","valor":199.90}
```

![alt text](/images/envio-msg-1.png)

---

### Consumir mensagem simples

```bash
docker exec -it kafka-broker-1 kafka-console-consumer \
  --bootstrap-server kafka-broker-1:29092 \
  --topic pedidos \
  --from-beginning
```

### Criar consumer group

```bash
docker exec -it kafka-broker-1 kafka-console-consumer \
  --bootstrap-server kafka-broker-1:29092 \
  --topic pedidos \
  --group grupo-pedidos \
  --from-beginning
```

![alt text](/images/consumer-group-pedidos.png)

### Validar grupos:

```bash
docker exec -it kafka-broker-1 kafka-consumer-groups \
  --bootstrap-server kafka-broker-1:29092 \
  --list
```

### Validar offset e lag:

```bash
docker exec -it kafka-broker-1 kafka-consumer-groups \
  --bootstrap-server kafka-broker-1:29092 \
  --describe \
  --group grupo-pedidos
```

Output:

```bash
Consumer group 'grupo-pedidos' has no active members.

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
grupo-pedidos   pedidos         2          1               1               0               -               -               -
grupo-pedidos   pedidos         0          0               0               0               -               -               -
grupo-pedidos   pedidos         1          0               0               0               -               -               -

```

---

### Registrar schema Avro

#### Definição do schema de pedidos

```json
{
  "type": "record",
  "name": "Pedido",
  "namespace": "com.exemplo",
  "fields": [
    {
      "name": "id",
      "type": "string"
    },
    {
      "name": "cliente",
      "type": "string"
    },
    {
      "name": "valor",
      "type": "double"
    },
    {
      "name": "data",
      "type": "string"
    }
  ]
}
```

Comando para registrar o schema

```bash
curl -X POST http://localhost:8081/subjects/pedidos-value/versions \
  -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  -d '{"schema":"{\"type\":\"record\",\"name\":\"Pedido\",\"namespace\":\"com.exemplo\",\"fields\":[{\"name\":\"id\",\"type\":\"string\"},{\"name\":\"cliente\",\"type\":\"string\"},{\"name\":\"valor\",\"type\":\"double\"},{\"name\":\"data\",\"type\":\"string\"}]}"}'
```

Visualização do schema no Kafka UI

![alt text](/images/schema-pedidos-value.png)

### Comanda para validar schema

```bash
curl http://localhost:8081/subjects
```

Output

```bash
["pedidos-value"]
```

### Validar a última versão schema

```bash
curl http://localhost:8081/subjects/pedidos-value/versions/latest
```

Output

```bash
{"subject":"pedidos-value","version":1,"id":1,"guid":"0619ff26-0823-8e57-d020-9863483e8603","schemaType":"AVRO","schema":"{\"type\":\"record\",\"name\":\"Pedido\",\"namespace\":\"com.exemplo\",\"fields\":[{\"name\":\"id\",\"type\":\"string\"},{\"name\":\"cliente\",\"type\":\"string\"},{\"name\":\"valor\",\"type\":\"double\"},{\"name\":\"data\",\"type\":\"string\"}]}","ts":1777664026742,"deleted":false}%

```

---

### Enviar evento Avro

```bash
docker exec -it schema-registry kafka-avro-console-producer \
  --bootstrap-server kafka-broker-1:29092 \
  --topic pedidos \
  --property schema.registry.url=http://schema-registry:8081 \
  --property value.schema='{"type":"record","name":"Pedido","fields":[{"name":"id","type":"string"},{"name":"cliente","type":"string"},{"name":"valor","type":"double"},{"name":"data","type":"string"}]}'
```

Evento:

```json
{"id":"1","cliente":"John Doe","valor":199.90,"data":"2026-05-01"}
```

Visalização do evento enviado seguindo o schema avro

![alt text](/images/envio-evento-avro.png)

### Consumir evento avro

```bash
docker exec -it schema-registry kafka-avro-console-consumer \
  --bootstrap-server kafka-broker-1:29092 \
  --topic pedidos \
  --from-beginning \
  --property schema.registry.url=http://schema-registry:8081
```

⚠️ Se ocorrer um erro no consumo com o avro valide se no topico contem mensagens enviadas anteriormente fora do formato avro, e utilizando --from-beginning o consumer irá ler todas as mensagens desde o inicio mesmo que as que foram incluídas previamente sem schema avro


### Simular falha de broker

Derrubar um brocker

```bash
docker stop kafka-broker-1
```

Visualização dos brokers 2 e 3

![alt text](/images/visao-sem-broker1.png)

Validar o tópico usando outro broker:

```bash
docker exec -it kafka-broker-2 kafka-topics \
  --bootstrap-server kafka-broker-2:29092 \
  --describe \
  --topic pedidos
```

Subir novamente o broker 1

```bash
docker start kafka-broker-1
```

---

### Parar tudo

```bash
docker compose down
```

### Parar e apagar volumes:

```bash
docker compose down -v
```