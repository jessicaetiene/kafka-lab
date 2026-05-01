## 🧠 1. O que realmente é uma partição?

Uma partição é um log imutável, ordenado e distribuído.

### 👉 Pense nela como:

> - Um arquivo append-only
> - Distribuído entre brokers
> - Com leitura sequencial extremamente eficiente

### As partições são essenciais para:

- Paralelismo
- Escalabilidade
- Distribuição de carga

### ⚡ Importante:
- Ordem é garantida apenas dentro da partição
- Não há ordem global no topic


### 📊 Estrutura interna de uma partição

Cada partição é composta por segmentos de log.

```mermaid
graph TD
    Partition --> Segment1[Segment.log 0-999]
    Partition --> Segment2[Segment.log 1000-1999]
    Partition --> Segment3[Segment.log 2000-2999]
```

### 📁 Segment Files

Cada segmento contém arquivos:

> - .log → mensagens
> - .index → índice de offsets
> - .timeindex → índice por timestamp

👉 Isso permite:

- Leitura rápida
- Busca eficiente por offset ou tempo

### 🔢 Offset
- Offset é sequencial por partição
- Não é global
- Não é reutilizado

```
Partition 0:
Offset 0 → A
Offset 1 → B
Offset 2 → C
```

⚠️ Importante:
Offset é controlado pelo consumer, não pelo Kafka
Kafka não “marca como lido”

### ⚙️ 2. Distribuição de Partições nos Brokers

Kafka distribui partições entre brokers.

```mermaid
graph TD
    Broker1 --> P0[Partition 0 - Leader]
    Broker2 --> P1[Partition 1 - Leader]
    Broker3 --> P2[Partition 2 - Leader]
```

👉 Isso permite:

- Escalar horizontalmente
- Balancear carga


### 🔁 Replicação e liderança

Cada partição tem:

- 1 Leader
- N Followers

```mermaid
graph LR
    Leader --> F1[Follower]
    Leader --> F2[Follower]
```

🔹 Fluxo:
1. Producer escreve no Leader
2. Leader replica para followers
3. Followers confirmam


### 🛡️ ISR (In-Sync Replicas)

ISR = replicas sincronizadas

👉 Só replicas no ISR são consideradas seguras

⚠️ Se follower atrasar:
- Sai do ISR
- Pode não ser usado em failover


### ⚡ 3. Particionamento (Partitioning Strategy)

#### 🔑 Com key
```mermaid
flowchart LR
    Producer[Producer]

    Producer -->|key=user_123| Hash1["hash(key) % 3"]
    Producer -->|key=user_456| Hash2["hash(key) % 3"]
    Producer -->|key=user_123| Hash3["hash(key) % 3"]

    Hash1 --> P0[Partition 0]
    Hash2 --> P1[Partition 1]
    Hash3 --> P0

    subgraph Topic
        P0
        P1
        P2[Partition 2]
    end
```

👉 Garante:

Ordem por entidade (ex: user_id)

#### 🔄 Sem key (round-robin)

```mermaid
graph LR
    Producer --> P0
    Producer --> P1
    Producer --> P2
```

👉 Melhor distribuição, mas:

Perde ordenação

### 🧠 Custom partitioner

Você pode implementar lógica como:

- Geolocalização
- Tipo de evento
- Prioridade

### ⚖️ 4. Paralelismo e throughput

👉 Regra fundamental:

Número de partições = nível máximo de paralelismo

```mermaid
graph TD
    Topic --> P0
    Topic --> P1
    Topic --> P2

    ConsumerGroup --> C1
    ConsumerGroup --> C2
    ConsumerGroup --> C3

    C1 --> P0
    C2 --> P1
    C3 --> P2
```

⚠️ Limitações:
- Mais consumers que partições → ociosos
- Menos consumers → gargalo

### 🔄 5. Rebalance (Rebalanceamento)

Quando acontece?

- Novo consumer entra
- Consumer sai
- Partições mudam


⚠️ Problema:
Durante rebalance → consumo pausa

💡 Solução moderna:
Cooperative Rebalance (incremental)

🧱 6. Garantia de ordenação

Kafka garante ordem:

✔ Dentro da partição

❌ Entre partições


### 🔥 7. Escolha do número de partições
🧠 Trade-offs:

Poucas	Muitas
| Poucas           | Muitas           |
| ---------------- | ---------------- |
| Menos overhead   | Mais paralelismo |
| Menos throughput | Mais escalável   |
| Mais simples     | Mais complexo    |


📌 Regra prática:
- Comece com #consumers × 2
- Ajuste conforme load

⚠️ 8. Aumentar partições (problema clássico)

Você PODE aumentar partições, mas:

👉 Isso quebra:

Ordenação por key
❗ Por quê?

```
Antes: hash(key)%2
Depois: hash(key)%4
```

👉 A key vai para outra partição


💥 9. Hot partitions (problema crítico)

Quando acontece:

Uma key domina o tráfego

```mermaid
graph TD
    Producer --> P0[🔥 HOT]
    Producer --> P1
    Producer --> P2
```

💡 Soluções:
- Melhor distribuição de keys
- Salting (ex: user_id + random)
- Custom partitioner