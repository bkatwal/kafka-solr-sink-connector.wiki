Welcome to the kafka-solr-sink-connector wiki!

This is a java based connector for getting schema less plain JSON data out of Apache Kafka into solr. 
It is built off of the Kafka Connect framework, and therefore automatically supports pluggable encoding converters, single message transforms, and other useful features. Solr needs to be run on solr cloud mode. 

**Note:** for now only plain JSON data is supported and keep schemas.enable=false for value converter.

To use this connector, refer/Use configuration: <a href="https://github.com/bkatwal/kafka-solr-sink-connector/tree/master/config">config files</a>

**Below are the mandatory Fields:**

<pre>
<code>
topics=your toipic name
solr.collection=your solr collection name
solr.zkhosts=comma separated zookeeper hosts
  example: localhost:2181,localhost:2183,localhost:2182
 </code>
</pre>

This connector can consume only JSON type object from kafka topic. Further, can be used for both delete and insert of document. To delete pass additional field `_delete_` in values(no need to maintain this field in solr/solr schema file), this field will be removed before indexing data to solr. Based on boolean values(true/false) in `_delete_`, delete/insert operation is triggered.

**Deploy Steps:**
1. build with: mvn clean package
2. copy kafka-solr-sink-connector-1.0-SNAPSHOT.jar from target folder to you plugin path, mentioned in worker to properties.
