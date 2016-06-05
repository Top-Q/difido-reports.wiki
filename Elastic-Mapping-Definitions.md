# Changing Elastic Mapping Definitions

### Defintions

"Mapping is the process of defining how a document, and the fields it contains, are stored and indexed. For instance, use mappings to define:

* which string fields should be treated as full text fields.
* which fields contain numbers, dates, or geolocations.
* whether the values of all fields in the document should be indexed into the catch-all _all field.
* the format of date values.
* custom rules to control the mapping for dynamically added fields."

The Difido server comes with default mapping definitions that are suited for most cases. 

For example, if you want to create a property from type long, add the prefix **long_** to your property name. Elastic will handle the property as number and will allow you to query and filter on it accordingly. 
The supported data types are:

* **Integer** : by using the prefix *int_*
* **Double** : by using the prefix *double_*
* **Long** : by using the prefix *long_*
* **Date** : by using the prefix *date_* and the *yyyy/MM/dd HH:mm:ss* formatting 

### Creating your own mapping

You may want to change, or add, to the definitions, for example, adding support for properties from data type *float*

It's important to mention that you **can not** change the mapping once the Elastic index exists. To change the mapping you will need to **delete** the index with all the existing data or to create a new one.

As mentioned we will start by deleting the index. Stop the Difido server and go the server root folder. Delete the data folder and all the sub folders. This will **delete** all the data and it can not be recovered.

Open the **mapping.json** file that is located in the config folder. You can learn on how to configure the mapping from the dynamic templates section in the [Elastic documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/dynamic-templates.html)

But let's say that we want to add mapping for float properties, add at the **dynamic_templates** section the following definition:

~~~~json
      {
        "float_prop": {
          "match": "float_*",
          "match_mapping_type": "string",
          "mapping": {
            "type": "float",
            "index": "not_analyzed"
          }
        }
      },
~~~~






