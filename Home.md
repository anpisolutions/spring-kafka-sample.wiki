# Kafka Quickstart 

### Download Kafka 
```
wget http://mirror.stjschools.org/public/apache/kafka/1.0.0/kafka_2.11-1.0.0.tgz
```

### Untar
```
tar -xzf kafka_2.11-1.0.0.tgz
```

### Change directory
```
cd kafka_2.11-1.0.0
```

### Start zookeeper
```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

### Start Kafka in another terminal
```
bin/kafka-server-start.sh config/server.properties

```
Refrence: https://kafka.apache.org/quickstart

