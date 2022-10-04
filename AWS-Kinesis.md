# What is AWS Kinesis Data Streams?

AWS Kinesis Data Streams is a fully managed serverless streaming data service. Using the AWS Kinesis Data Streams, we can ingest and process a high volume of data using the benefits of asynchronous communication between different applications.

## Concepts

![AWS Kinesis High-Level Architecture](https://docs.aws.amazon.com/streams/latest/dev/images/architecture.png)

### Data Stream
A data stream is a set of one or more shards. The Data Stream concept is very similar to Topics in Apache Kafka. Multiple devices are able to produce records to the same Data Stream and multiple devices are able to consume records from the same Data Stream.

### Shard
A shard is a sequence of data records in a stream. A stream is composed of one or more shards, each of which provides a fixed unit of capacity. The total capacity of the stream is the sum of the capacities of its shards.

### Partition Key
A partition key is used to group data by shard within a stream. Kinesis Data Streams segregates the data records belonging to a stream into multiple shards. It uses the partition key that is associated with each data record to determine which shard a given data record belongs to. Partition keys are Unicode strings, with a maximum length limit of 256 characters for each key. An MD5 hash function is used to map partition keys to 128-bit integer values and to map associated data records to shards using the hash key ranges of the shards. When an application puts data into a stream, it must specify a partition key.

### Retention Period
The retention period is the amount of time that a record is stored in the Data Stream. The default retention period is 24 hours, in this way the records will be deleted 24 hours after their creation. The retention time can be set up to 1 year (365 days), but this will incur additional costs.

### Sequence Number
Each data record has a sequence number that is unique per partition key within its shard. Kinesis Data Streams assigns the sequence number after you write to the stream. Sequence numbers for the same partition key generally increase over time. The longer the time period between write requests, the larger the sequence numbers become.

### Producer
Producers put records into Amazon Kinesis Data Streams. For example, a web server sending log data to a stream is a producer.

### Consumer
Consumers get records from Amazon Kinesis Data Streams and process them.

## Limits
* Each shard can support up to 5 transactions per second for reads, up to 2 MB per second.
* Each shard can support up to 1000 transactions per second for writes, up to 1 MB per second.