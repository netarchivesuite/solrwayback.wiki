SolrWayback comes with multiple features. :
## Text Search 
SolrWayback have many possibilities for discovery. One of these is free text search in all resources (HTML pages, PDFs, metadata for different media types, URLs, etc.).


<p align="center"> 
   <img src="https://github.com/netarchivesuite/solrwayback/blob/master/doc/solrwayback_search.png?raw=true" />
</p>
<p align="center">
 Lising of search results with facets.
</p>


* Interactive link graph (ingoing/outgoing) for domains.
* Export of search results to a WARC file through streaming download, which means that there is no limit to the size of the resultset.
* CSV text export of search result with custom field selection.
* Wordcloud generation for domain.
* N-gram search visualisation.
* Visualisation of search result by domain.
* Visualisation of various domain statistics over time such as size, number of in- and outgoing links.
* Large scale export of link graphs in Gephi format. (See https://labs.statsbiblioteket.dk/linkgraph/)



## Image search
With a simple checkbox it is possible to gain access to an image search that only contains image results and show them in a way relatable to how Google Image Search presents images.

<p align="center"> 
   <img src="https://github.com/netarchivesuite/solrwayback/blob/master/doc/image_search.png?raw=true"/>
</p>
<p align="center">
  Image search, show only images as results.
</p>

* Image geo search by location on map using EXIF metadata information in images.
* Search by upload of a file. (e.g., image, PDF) to see if the resource has been harvested and find HTML pages using the image.
* View all fields indexed for a resource and show warc-header for records.
* Configure alternative playback engine to any playback engine using the playback-API such as OpenWayback or pywb.
