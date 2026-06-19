# kafka-order-pipeline

A minimal Kafka demo using Python & Docker. Includes a producer that publishes order events to a Kafka topic and a consumer that tracks them in real time. Runs on a single-node KRaft broker (no ZooKeeper). Great for learning the basics of event streaming with Apache Kafka.

## Architecture

```
producer.py  →  [Kafka: orders topic]  →  tracker.py
```

- **producer.py** — creates a sample order (JSON) with a UUID and publishes it to the `orders` topic
- **tracker.py** — a long-running consumer that subscribes to `orders` and prints each order as it arrives
- **docker-compose.yaml** — spins up a single-node Kafka broker in KRaft mode (no ZooKeeper)

## Prerequisites

- Docker & Docker Compose
- Python 3.8+

## Setup

**1. Install the Python dependency**
```bash
pip install confluent-kafka
```

**2. Start the Kafka broker**
```bash
docker compose up -d
```

## Usage

**Start the consumer** (in one terminal)
```bash
python tracker.py
```

**Send an order** (in another terminal)
```bash
python producer.py
```

The consumer will print the received order:
```
📦 Received order: 10 x frozen yogurt from lara
```

## Useful Commands

List all topics:
```bash
docker exec -it kafka kafka-topics --list --bootstrap-server localhost:9092
```

Describe a topic and its partitions:
```bash
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --describe --topic orders
```

View all events in a topic from the beginning:
```bash
docker exec -it kafka kafka-console-consumer --bootstrap-server localhost:9092 --topic orders --from-beginning
```

Stop the broker:
```bash
docker compose down
```
