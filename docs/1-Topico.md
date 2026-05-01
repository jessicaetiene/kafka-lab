## 🧠 O que é um Tópico no Kafka?

Um tópico é uma categoria ou canal onde mensagens são publicadas e consumidas.

- Funciona como um stream de eventos
- Producers escrevem dados nele
- Consumers leem dados dele

👉 Pense como:

- Uma fila (mas com diferenças importantes)
- Um log distribuído e imutável

## 🏗️ Estrutura de um Topic

Um topic é dividido em partições (partitions).

🔹 Características:
- Cada partição é um log ordenado
- Dados são armazenados de forma append-only
- Cada mensagem tem um offset único


```mermaid
  graph TD
    Topic[Topic: orders]
    P1[Partition 0]
    P2[Partition 1]
    P3[Partition 2]

    Topic --> P1
    Topic --> P2
    Topic --> P3

    P1 --> O1[Offset 0]
    P1 --> O2[Offset 1]
    P1 --> O3[Offset 2]
```

