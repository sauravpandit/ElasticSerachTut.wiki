If you are using the .zip or .tar.gz archives, the data and logs directories are sub-folders of $ES_HOME
The path.data settings can be set to multiple paths, in which case all paths will be used to store data (although the files belonging to a single shard will all be stored on the same data path)

cluster.name: A node can only join a cluster when it shares its cluster.name with all the other nodes in the cluster. The default name is elasticsearch.

node.name: Elasticsearch uses node.name as a human readable identifier for a particular instance of Elasticsearch so it is included in the response of many APIs. It defaults to the hostname that the machine has when Elasticsearch starts but can be configured explicitly in elasticsearch.yml

network.host : By default, Elasticsearch binds to loopback addresses only — e.g. 127.0.0.1 and [::1]. This is sufficient to run a single development node on a server. In order to form a cluster with nodes on other servers, your node will need to bind to a non-loopback address. As soon as you provide a custom setting for network.host, Elasticsearch assumes that you are moving from development mode to production mode.

discovery.seed_hosts: In order to join a cluster, a node needs to know the hostname or IP address of at least some of the other nodes in the cluster. This setting provides the initial list of addresses this node will try to contact. Accepts IP addresses or hostnames. If a hostname lookup resolves to multiple IP addresses then each IP address will be used for discovery

https://medium.com/@maxy_ermayank/elasticsearch-cluster-and-kibana-using-docker-compose-4f9c4d6c5470