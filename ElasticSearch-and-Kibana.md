# Elastic and Kibana

## Elastic

[[Elasticsearch|https://www.elastic.co/products/elasticsearch]] is an open source, distributed, search and analytics engine.

The Difido is using Elastic for keeping the metadata of all the tests. You can easily query the data to get insights of your test execution history.

You don't need to do anything for Difido to store the data. The Elasticsearch is embedded in the Difido server and the data is stored automatically. 

It may be useful to use an external Elasticserch instead of the embedded one. This is mandatory if you want to use some Elastic advanced features like *calculated fields*.

The configuration of the external Elastic is done via the [[server configuration file|Server-Configuration]]


To query the data, you can use the REST API that is exposed by the Difido server as described in the [[server api|Server-API]] section. But a better way would be to use the Kibana project as described in the following section.

## Kibana

A nice way to visualize the data is to use the [[Kibana|https://www.elastic.co/products/kibana]] project. Kibana allows you to easily create different data visualizations, like pie charts and graphs and to combine them to dashboards. The server comes with predefined dashboard that you can use an example.

### Usage
Unlike the Elastic, the Kibana is not embedded in the Difido server and you will need to download it. 

**Notice:**: Difido is using an old version of Elastic, so you can not use the latest version of Kiana.



