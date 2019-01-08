Steps Necessary for basic Kafka Startup
Prerequisites: 
Java needs to be installed.

# 1. Download Kafka
Download page:
https://www.apache.org/dyn/closer.cgi?path=/kafka/2.0.0/kafka_2.11-2.0.0.tgz

after download, it is recommended that it is checked for validity by using "sha1sum KafkaFileName"
and then putting the result into the search at:
https://www.apache.org/info/verification.html

un-tar the download
>tar -xzf "kafkaFileName"

from here on make sure you are working in the directory you just un-tarred

# 2. Start Zookeeper
use the command:
> bin/zookeeper-server-start.sh config/zookeeper.properties

This terminal will now act as a log for zookeeper, and to continue another terminal needs to be opened
(Remember to go back to the kafka directory!)


# 3. Start Kafka
use the command:
> bin/kafka-server-start.sh config/server.properties

Similar to zookeeper, this terminal is now the log for kafka.
This is all you need if you now want to run programs with the kafka API.

# 4. Testing if things work
https://kafka.apache.org/quickstart
