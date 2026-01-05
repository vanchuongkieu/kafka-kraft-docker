# Kafka Kraft Docker Setup

### Kafka
- **Image**: `confluentinc/cp-kafka:latest`
- **Ports**: `9092` (external), `29092` (internal), `9093` (controller)
- **Environment Variables**:
  - `KAFKA_NODE_ID`: Unique ID for the Kafka node.
  - `KAFKA_KRAFT_MODE`: Set to `true` to enable KRaft mode.
  - `CLUSTER_ID`: Unique identifier for the Kafka cluster.
  - `KAFKA_PROCESS_ROLES`: Defines the roles of the node (e.g., broker, controller).
  - `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR`: Replication factor for the offsets topic.
  - `KAFKA_CONTROLLER_QUORUM_VOTERS`: Controller quorum voters.
  - `KAFKA_LISTENERS`: Configures the listeners for the node.
  - `KAFKA_ADVERTISED_LISTENERS`: Advertised listeners for external communication.
  - `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP`: Maps listener names to security protocols.
  - `KAFKA_INTER_BROKER_LISTENER_NAME`: Listener name for inter-broker communication.
  - `KAFKA_CONTROLLER_LISTENER_NAMES`: Listener names for the controller.
  - `KAFKA_LOG_DIRS`: Directory for Kafka logs.

### Kafka UI
- **Image**: `provectuslabs/kafka-ui:latest`
- **Ports**: `8080`
- **Environment Variables**:
  - `KAFKA_CLUSTERS_0_NAME`: Name of the Kafka cluster.
  - `KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS`: Bootstrap servers for the Kafka cluster.

## Volumes
- `kafka_kraft`: Persistent storage for Kafka data.

### Start the Services
Run the following command to start the Kafka and Kafka UI services:

```bash
docker-compose up -d
```

### Stop the Services
Run the following command to stop the services:

```bash
docker-compose down
```

### To view logs of Kafka service
```bash
docker-compose logs -f kafka
```

### To view logs of Kafka UI service
```bash
docker-compose logs -f kafka-ui
```

### Access Kafka UI
Once the services are running, you can access the Kafka UI at:

```
http://localhost:8080
```

## Notes
- Ensure Docker is installed and running on your system.
- The `CLUSTER_ID` in the `docker-compose.yml` file should be unique for your Kafka cluster.
- Modify the `KAFKA_ADVERTISED_LISTENERS` to match your network setup if running on a remote server.