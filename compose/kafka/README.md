# Kafka Compose

Here is a small repo to spin up a Kafka cluster with a single broker with docker compose

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed

## Getting started

1. Clone the repository
2. Navigate to the project directory
3. Start Kafka using Docker Compose:

```bash
docker compose up -d
```

4. Go inside the broker to interact with Kafka using the Kafka CLI tools:

```bash
docker exec -it kafka1 /bin/bash
```


| 📝 **Action**                    | 💻 **Command**                                                                                                                          | 🧭 **Notes**                                     |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| **List topics**                  | `kafka-topics --bootstrap-server localhost:9092 --list`                                                                                 | Shows all existing topics                         |
| **Create topic**                 | `kafka-topics --bootstrap-server localhost:9092 --create --topic my-topic --partitions 3 --replication-factor 1`                        | Adjust partitions & replication factor as needed  |
| **Describe topic**               | `kafka-topics --bootstrap-server localhost:9092 --describe --topic my-topic`                                                            | Displays partitions, leaders, replicas, ISR       |
| **Add partitions**               | `kafka-topics --bootstrap-server localhost:9092 --alter --topic my-topic --partitions 5`                                                | Increases partition count to 5                    |
| **Delete topic**                 | `kafka-topics --bootstrap-server localhost:9092 --delete --topic my-topic`                                                              | Requires delete-topic enabled on the broker       |
| **Produce messages**             | `kafka-console-producer --bootstrap-server localhost:9092 --topic my-topic`                                                             | Type messages and press `Enter`, `Ctrl+C` to exit |
| **Consume messages (live)**      | `kafka-console-consumer --bootstrap-server localhost:9092 --topic my-topic`                                                             | Reads new messages only                           |
| **Consume from beginning**       | `kafka-console-consumer --bootstrap-server localhost:9092 --topic my-topic --from-beginning`                                            | Reads all stored messages                         |

## Stop and remove the Setup

To stop and remove the Kafka broker container, run:

```bash
docker-compose down
```