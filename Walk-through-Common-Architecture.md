A one common use-case for elastic search will be creating search engine for website. Let us say we have a e-commerce website and we have product search functionality in our application. Traditionally if we use RDBMS we run search query in table columns and then join many query result to provide search operation. The main issue with this solution is it is very slow.
If we use ELK search it will search faster because of it's text search capability.  

**Node and cluster**: ELK stack is collection of node and cluster. Node is individual instance which contain data and a collection of node make cluster. Each node participate in indexing and clustering. A node can communicate with other node and accept HTTP request from external client. The master node manage other nodes. The default name of the cluster is elasticsearch.

**Indices and Document**: Each data we store in cluster is document, documents are stored in nodes. Document are stored as JSON data. Each document belong to some indices. We ca think of document as row in RDBMS and Indices as indexing we do in DB.Every document has unique Id. We add document to the Indices. Indices are recognized by name which has to be lowercase letter.

https://www.elastic.co/blog/index-vs-type

**Sharding**: Elastic use distributed architecture which means Indices containing document can be split over node. This process is called Sharding. In Sharding we divide Indices into smaller pieces so that it can operate withing the limit of hardware. We mention shard at Indices creation time the default number is 5. It index already been created we can not change the number of shard. In that we have to create new Indices  and have to move our data into new shards.

**Replication** : Indices can be replicated over nodes. This ensure high-availability.
**What is a replication group?** : A primary shard's replica and primary shard itself
How Elastic Sync data between primary shard and replica shard : For very CURD operation elastic first update the primary shards and then propagate the changes to replica and it will onle return success if both primary and secondary shards are updated. 
Elastic search start a query from a Node and the starting Node is call coordinating Node. The responsibility of coordinating node is to propagate the query and merge the result back before sending response.

Distributing data: Distribution of data among nodes happen bu routing. Routing is handled by ELK but if user want they can change it. We can change routing value which will change distribution of the document.

`shard = hash(routing) % total_primary_shards`

Kibana Config : https://www.elastic.co/guide/en/kibana/current/settings.html

Insert data from Kibana dev tool

`POST /product/default/_bulk`
`{ "index":{ "_id":100 } }`
`{ "price":100 }`
`{ "index":{ "_id":101 } }`
`{ "price":101 }`
`{ "index":{ "_id":102 } }`
`{ "price":102 }`

In Kibana there is a console tool where we can call REST API. Here is the basic format of REST API
Here is the basic syntax.

`<REST Verb>/<Index>/_doc/<API>`

 You can change the number of shards for an existing index using the _shrink and _split APIs, however this is not a trivial task and pre-planning for the correct number of shards is the optimal approach. **Each Elasticsearch shard is a Lucene index**
