Kafka is why I do tech.

# Kafka

Kafka is not a queue! Well it kind of is, but not like most.

[Official introduction to Kafka](https://kafka.apache.org/intro)

# A simplistic way of thinking about it
A way that I think about it is imagine Kafka as a large central file that you can append to. Any `producer` can write lines to the end of it. Any number of `consumers` can read from the file from a given line number. The top of the file disappears as the file reaches its maximum size. The top of the file also disappears if the lines are older than the TTL. The file is called a `topic`. Each `topic` has `partitions`. The line number is called the `offset`.

# Where does it fit in our infra?
Kafka sits between the front end event service and Clickhouse. When we receive and event we `produce` the event to a kafka `topic` where it waits to be read later by a `consumer`. In our case our consumer is Clickhouse directly. We wrap our topics with tables in Clickhouse. As these table consumers read from the kafka topic they bump the `offset` for the topic in kafka (really it's zookeeper). This means that once a row is read from the kafka table it is gone as far as the table is concerned.

>Note: If you really need to rewind a table in clickhouse that is backed by kafka you can reset the offset for the consumer group to an earlier offset


![Jay Kreps](https://i0.wp.com/photos2.meetupstatic.com/photos/event/7/0/7/600_433981799.jpeg?w=50)
