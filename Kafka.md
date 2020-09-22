**Installing KAFKA in Ubuntu**
***


`sudo apt-get install -y wget net-tools netcat tar openjdk-8-jdk`

`wget https://downloads.apache.org/kafka/2.6.0/kafka_2.13-2.6.0.tgz`

Refer to http://kafka.apache.org/downloads for the latest version of the Kafka

Note for Kafka, java version 8 is the pre requisite.

setting Java to point version 8,

https://serverfault.com/questions/814064/set-jdk-8-as-the-default-java-on-debian-8


***

**Start Zookeeper**
***

`~/kafka/bin/zookeeper-server-start.sh -daemon ~/kafka/config/zookeeper.properties`

command to check zookeeper is up, health check, should return imok

`echo "ruok"|nc localhost 2181; echo`
imok

If you are getting the below error

`ubuntu@ip-172-31-37-175:~/kafka/bin$ echo "ruok"|nc localhost 2181 ; echo`

`ruok is not executed because it is not in the whitelist.`

ensure set the below attribute in the zookeeper config (zookeeper.properties) file

`4lw.commands.whitelist=*`

