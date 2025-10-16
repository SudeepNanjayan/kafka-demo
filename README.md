# kafka-demo
This repository contains scripts and instructions to set up Apache Kafka and Zookeeper locally on a Windows machine. It includes sample scripts to start Zookeeper and Kafka, create topics, and run a basic producer and consumer. This project is ideal for learning and testing Kafka functionalities in a local environment.


# Kafka Setup with Zookeeper on Windows

This repository contains the necessary files to run **Apache Kafka** with **Zookeeper** on Windows.

---

## Prerequisites

- **Java JDK 11** installed and added to `PATH`
- Windows OS
- Kafka 3.9.1 (already included in this repo)
- Zookeeper (bundled with Kafka)

---

## Files in this Repository

- `zookeeper-server-start.bat` – Start Zookeeper server
- `kafka-server-start.bat` – Start Kafka broker
- `config/zookeeper.properties` – Zookeeper configuration
- `config/server.properties` – Kafka broker configuration

---

## How to Run

### 1. Start Zookeeper
Open a **Command Prompt** in the `bin\windows` folder and run:

```bat
zookeeper-server-start.bat ..\..\config\zookeeper.properties
You should see logs showing Zookeeper starting successfully.

2. Start Kafka
Open another Command Prompt in the same folder and run:

bat
Copy code
kafka-server-start.bat ..\..\config\server.properties
Kafka broker will start and connect to Zookeeper.

3. Testing Kafka
Create a topic:

bat
Copy code
kafka-topics.bat --create --topic test-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
Send a message:

bat
Copy code
kafka-console-producer.bat --topic test-topic --bootstrap-server localhost:9092
Consume messages:

bat
Copy code
kafka-console-consumer.bat --topic test-topic --from-beginning --bootstrap-server localhost:9092
Notes
Ensure your Java version matches the required version (JDK 11 recommended).

Keep zookeeper.properties and server.properties relative paths intact.

Do not terminate the command prompt while Kafka or Zookeeper is running.
