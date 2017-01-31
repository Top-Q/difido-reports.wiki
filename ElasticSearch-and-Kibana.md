# Elastic and Kibana

## Elastic

[[Elasticsearch|https://www.elastic.co/products/elasticsearch]] is an open source, distributed, search and analytics engine.

The Difido is using Elastic for keeping the metadata of all the tests. You can easily query the data to get insights of your test execution history.

You don't need to do anything for Difido to store the data. The Elasticsearch is embedded in the Difido server and the data is stored automatically. 

It may be useful to use an external Elasticserch instead of the embedded one. This is mandatory if you want to use some Elastic advanced features like *calculated fields*.

The configuration of the external Elastic is done via the [[server configuration file|Server-Configuration]]


To query the data, you can use the REST API that is exposed by the Difido server as described in the [[server api|Server-API#elastic-resource]] section. But a better way would be to use the Kibana project as described in the following section.

## Kibana

A nice way to visualize the data is to use the [[Kibana|https://www.elastic.co/products/kibana]] project. Kibana allows you to easily create different data visualizations, like pie charts and graphs and to combine them to dashboards. The server comes with predefined dashboard that you can use an example.

### Installation

Unlike the Elastic, the Kibana is not embedded in the Difido server and you will need to download it. 

**Notice:**: Difido is using an old version of Elastic, so you can not use the latest version of Kiana. The latest version that supported is [4.5.4](https://www.elastic.co/downloads/past-releases/kibana-4-5-4).

If Kibana is installed at the same machine of the Difido server, it will discover it automatically. If not, open the **[kibana root]/config/kibana.yml** and set the **elasticsearch.url** with the correct location of the server. You can now launch Kibana by executing the **[kibana root]/bin/kibana** file.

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







