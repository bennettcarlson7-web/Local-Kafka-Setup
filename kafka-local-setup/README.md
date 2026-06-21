# Kafka Local Setup

## Install Docker Desktop

Install Docker Desktop on Windows 11 and keep the WSL 2 engine enabled.

Verify:

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

## Start Kafka

```powershell
mkdir kafka-producer-consumer
cd kafka-producer-consumer
docker compose up -d
```

## Verify Kafka

```powershell
docker compose ps
docker exec kafka-local /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

Expected topic:

```text
orders
```

## Screenshot Deliverable

Run `docker compose ps` and capture a screenshot showing:

- `kafka-local`
- Status `Up`
- Health status `healthy`
- Port `9092`

The `kafka-init` container may show `Exited (0)` after creating the topic. That is expected.

## Stop Kafka

```powershell
docker compose stop
```

## Restart Kafka

```powershell
docker compose start
```

Or:

```powershell
docker compose restart
```

## Remove Kafka

Keep the data:

```powershell
docker compose down
```

Remove the data too:

```powershell
docker compose down -v
```
