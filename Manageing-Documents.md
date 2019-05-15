**Create Index** : Index is single most important thing in elasticsearch. We can create by putting simple HTTP request. Les say we want to create an index name "product". We will simply call the following HTTP request. If index alreadt exist then we will get error.

`PUT /product?pretty` 

Adding document : We can add document by simply calling the REST API. The endpoint in this case will be index name and HTTP request verb wiill be POST. The request should carry JSON payload which is our data that we want to add.

`POST /product/_doc`
`{`
  `"name": "The course logstash",`
  `"instructor": {`
    `"firstName": "Saurav",`
    `"lastName": "Pandit"`
  `}`
`}`

With the above REST call we will get the response like below. Here we are not passing the Id and that is the reason ELK i s generating one for us. But we can send id and in that case ELK will create document using the the id we have send.

`{`
  `"_index" : "product",`
  `"_type" : "_doc",`
  `"_id" : "YV1xu2oBeuAXMkTHjxk2",`
  `"_version" : 1,`
  `"result" : "created",`
  `"_shards" : {`
    `"total" : 2,`
    `"successful" : 1,`
    `"failed" : 0`
  `},`
  `"_seq_no" : 5,`
  `"_primary_term" : 5`
`}`

`POST /product/_doc/1`
`{`
  `"name": "The 1c course logstash 2",`
  `"instructor": {`
    `"firstName": "Saurav",`
    `"lastName": "Pandit"`
  `}`
`}`

With the above REST call elastic will use our provided id to create the document and if we want to update the same document we will only make changes in field values, like a new instructor name. This one will update _version field of the document which means we are replacing the existing document.

But what if we do not want to update document version. We will make use of update API.

`POST /product/_doc/1/_update`
`{`
  `"doc": { "price":15, "tags":["ELK stack"]}`
`}`

Elasticsearch support script in calling API. 
https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-scripting.html