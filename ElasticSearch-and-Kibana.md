# Elastic and Kibana

## Elastic

[[Elasticsearch|https://www.elastic.co/products/elasticsearch]] is an open source, distributed, search and analytics engine.

The Difido is using Elastic for keeping the metadata of all the tests. You can easily query the data to get insights of your test execution history.

While older versions of Elastic allows embedding the server in other Java applications, this is no longer possible. To connect Difido to Elastic, set the connectivity details in the [[server configuration file|Server-Configuration]]


To query the data, you can use the REST API that is exposed by the Difido server as described in the [[server api|Server-API#elastic-resource]] section. But a better way would be to use the Kibana project as described in the following section.

### Elastic version
From version 3.1.00 Difido supports Elastic version 7.x and up. If you are using older versions of Elastic and you wish to upgrade, please notice the Elastic [removed the support for mapping types](https://www.elastic.co/guide/en/elasticsearch/reference/current/removal-of-types.html) so you will need to update the mapping accordingly. 
to use version 7 please change mapping file on Difido server (`<DIFIDO-ROOT-FOLDER>/config/mapping.json`)
```
{
	"settings": {
		"index": {
			"number_of_shards": 2,
			"number_of_replicas": 1
		}
	},
	"mappings": {
		"dynamic_templates": [
			{
				"long_prop": {
					"match": "long_*",
					"match_mapping_type": "string",
					"mapping": {
						"type": "long",
						"index": false
					}
				}
			},
			{
				"int_prop": {
					"match": "int_*",
					"match_mapping_type": "string",
					"mapping": {
						"type": "integer",
						"index": false
					}
				}
			},
			{
				"double_prop": {
					"match": "double_*",
					"match_mapping_type": "string",
					"mapping": {
						"type": "double",
						"index": false
					}
				}
			},
			{
				"float_prop": {
					"match": "float_*",
					"match_mapping_type": "string",
					"mapping": {
						"type": "float",
						"index": false
					}
				}
			},
			{
				"date_prop": {
					"match": "date_*",
					"match_mapping_type": "string",
					"mapping": {
						"type": "date",
						"index": false,
						"format": "yyyy/MM/dd HH:mm:ss"
					}
				}
			},
			{
				"notanalyzed": {
					"match": "*",
					"unmatch": "^(long_|int_|double_|float_|date_)$",
					"match_mapping_type": "string",
					"mapping": {
						"type": "keyword",
						"index": true
					}
				}
			}
		],
		"properties": {
			"name": {
				"type": "keyword",
				"index": true
			},
			"uid": {
				"type": "keyword",
				"index": true
			},
			"parent": {
				"type": "keyword",
				"index": true
			},
			"status": {
				"type": "keyword",
				"index": true
			},
			"url": {
				"type": "keyword",
				"index": true
			},
			"description": {
				"type": "keyword",
				"index": true
			},
			"execution": {
				"type": "keyword",
				"index": true
			},
			"executionId": {
				"type": "long"
			},
			"executionDuration": {
				"type": "long"
			},
			"machine": {
				"type": "keyword",
				"index": true
			},
			"timestamp": {
				"type": "date",
				"format": "yyyy/MM/dd HH:mm:ss"
			},
			"executionTimestamp": {
				"type": "date",
				"format": "yyyy/MM/dd HH:mm:ss"
			},
			"duration": {
				"type": "long"
			}
		}
	}
}
```

Difido does not yet supports *xpack security*, so to avoid annoying messages in the log, you can disable the security in your nodes by adding the following line to your **elasticsearch.yml** file:

```
xpack.security.enabled: false
```

## Kibana

A nice way to visualize the data is to use the [[Kibana|https://www.elastic.co/products/kibana]] project. Kibana allows you to easily create different data visualizations, like pie charts and graphs and to combine them to dashboards. The server comes with predefined dashboard that you can use an example.

### Installation

Download Kibana with the same version as your Elasticsearch. 

If Kibana is installed at the same machine of the Difido server, it will discover it automatically. If not, open the **[kibana root]/config/kibana.yml** and set the **elasticsearch.url** with the correct location of the server. You can now launch Kibana by executing the **[kibana root]/bin/kibana** file.

Note:At least Kibana major version and Elastic major version should be identical 

### Usage

#### Connecting directly

You can connect directly to Kibana by browsing to `http://[kibana host]:5601`.

A full explanation of the Kibana is out of the scope of this documentation, but I will just go over few of the most basic and important features.

**Discover**

The default page is the discover page. In this page you can see all the tests that were executed. If you don't see anything, make sure that the time range in the top right corner is wide enough.
Each row in the discover page represents a singe test. You can open it and see it a json structure.

**Dashboard**

Click on the dashboard item in the navigation bar. To see the example dashboard, click on the **Load saved dashboards** icon and select the **Main** dashboard.

In this dashboard you will see different visualizations of you executed tests.

**Visualize**

Click on the visualize item in the navigation bar to see the various options you have to create your own, customized visualizations.

#### Connecting from Difido

You can also access the Kibana directly from the Difido server navigation bar. Since the Kibana is not embedded in the Difido server, you will need to configure the Kibana location in the Difido [[configuration file|Server-Configuration]].

Open the server configuration file and set the **kibana.url** property. Restart the server. Now the Kibana is accessible from the Difido navigation bar.

When clicking on the Kibana item, a form that allows you to select the dashboard and the time range will be displayed.

[[img/kibana_form_no_fields.PNG]]







