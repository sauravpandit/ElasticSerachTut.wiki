Elasticsearch is an open source analytics and full-text search engine.
It's not search It can be used as data collection framework, because of his high capability of searching we can use it APM (Application Performance Management) tool also.
Data stored in Elasticsearch as JSON document
Public Demo : https://demo.elastic.co

# Kibana: Analytics and visualization platform. Kibana also maintain Authentication and Authorization. It is the machine learning part of ELK stack. It can detect Anomaly in data and we can set up alert.

Log-stash: Log-stash is data processing pipeline for ELK stack. Initially it was used for collecting logs from system and send it back to Elastcsearch. Log-stash use plugin for collecting data. It has three part Input, filter and output. Input could be file console data anything. Logstash collect data simple string. The filter inside logstash process the the raw data and make it actual useful data. Logstash can read from CSV, excel, json

X-Pac: This is multipurpose plugin for proving various functionality like Authentication and Authorization.
A monitor for check vitality of ELK stack, like available disk space, cpu usage..

Elastic docker Image : https://github.com/elastic/dockerfiles/tree/7.0