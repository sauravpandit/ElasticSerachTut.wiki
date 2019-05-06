A one common use-case for elastic search will be creating search engine for website. Let us say we have a e-commerce website and we have product search functionality in our application. Traditionally if we use RDBMS we run search query in table columns and then join many query result to provide search operation. The main issue with this solution is it is very slow.
If we use ELK search it will search faster because of it's text search capability.  

**Node and cluster**: ELK stack is collection of node and cluster. Node is individual instance which contain data and a collection of node make cluster. Each node participate in indexing and clustering. A node can communicate with other node and accept HTTP request from external client. The master node manage other nodes. The default name of the cluster is elasticsearch.

**Indices and Document**: Each data we store in cluster is document, documents are stored in nodes. Document are stored as JSON data. Each document belong to some indices. We ca think of document as row in RDBMS and Indices as indexing we do in DB.Every document has unique Id. We add document to the Indices. Indices are recognized by name which has to be lowercase letter.

https://www.elastic.co/blog/index-vs-type

**Sharding**: Elastic use distributed architecture which means Indices containing document can be split over node. This process is called Sharding. In Sharding we divide Indices into smaller pieces so that it can operate withing the limit of hardware. We mention shard at Indices creation time the default number is 5. It index already been created we can not change the number of shard. In that we have to create new Indices  and have to move our data into new shards.

Replication : Indices can be replicated over nodes. This ensure high-availability.
What is a replication group? : A primary shard's replica and primary shard itself