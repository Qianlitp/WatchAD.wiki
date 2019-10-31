# Trouble Shooting

## 1. ElasticSearch Error: no such index
We define ElasticSearch mapping, settings and aliases in the template. But when the Logstash start, it will create a empty index without template. So, if you find some errors about ElasticSearch, **confirm that the ElasticSearch template has been installed before creating Index**. 