# Changing Elastic Mapping Definitions

In the context of Elasticsearch, mapping is:

"Mapping is the process of defining how a document, and the fields it contains, are stored and indexed. For instance, use mappings to define:

* which string fields should be treated as full text fields.
* which fields contain numbers, dates, or geolocations.
* whether the values of all fields in the document should be indexed into the catch-all _all field.
* the format of date values.
* custom rules to control the mapping for dynamically added fields."

The Difido server comes with default mapping definitions that are suited for most cases. 

Nevertheless, you may want to change the definitions, for example, if you want to be able to create queries that are addressing some of the execution or test properties as numeric values. 

**Notice:** It's important to mention that the mapping can not be changes once a new index is created. If you want to save the data that is already stored in the Elastic, you will need to create a new index. 

More on dynamic templates can be found in the [Elastic documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/dynamic-templates.html)




