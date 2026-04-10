## SolrWayback API with examples

### Overview
This documentation covers the REST API endpoints provided by the SolrWaybackResource and SolrWaybackResourceWeb classes in the dk.kb.netarchivesuite.solrwayback.service package. The classes serves as a JAX-RS resource for interacting with archived web content, search results, exports, and related functionalities in the SolrWayback system.

SolrWayback has two different webservice endpoints. (here with default local Tomcat  port 8080 installation)
`
* http://localhost:8080/solrwayback/services/
* http://localhost:8080/solrwayback/services/frontend
`

The **/services** endpoint the primary backend for playback,export data etc.

The **/services/frontend** has most of the methods used by the VUE frontend for searching and tools used in the GUI.

Methods under each endpoints will be listed in the two tables below. Clicking the method will jump to a detailed 
description with examples for that method.

### Service methods for  **/services/frontend** 

| Method        | Description    | Example URL | Payload     |
| ------------- | ------------- |------------- |------------- |
| [/warc/header/parsed](#/warc/header/parsed)  | Load the WARC-header and HTTP header for a record  | services/warc/header/?source_file_path=/warcs/test.warc.gz&offset=301937| text  |














.
.
.
.
.
.
.
.
.
.
.
.
.




## Specific service method 

# /warc/header/parsed























