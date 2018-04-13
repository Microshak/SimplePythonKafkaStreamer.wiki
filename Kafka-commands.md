# Quick Start
[https://kafka.apache.org/quickstart](https://kafka.apache.org/quickstart)


## Retension
From Topic-level configuration in Kafka 0.8.1 documentation:

* Property: retention.ms
* Default: 7 days
* Server Default Property: log.retention.minutes
Description: This configuration controls the maximum time we will retain a log before we will discard old log segments to free up space if we are using the "delete" retention policy. This represents an SLA on how soon consumers must read their data.
So the correct command is

$ bin/kafka-topics.sh --zookeeper zk.yoursite.com --alter --topic as-access --config retention.ms=86400000
You can check whether the configuration is properly applied with the following command.

$ bin/kafka-topics.sh --describe --zookeeper zk.yoursite.com --topic as-access