<html><head></head><body><h1>SolrWaybackResource API Documentation</h1><h2>Overview</h2><p>The <code>SolrWaybackResource</code> service exposes REST endpoints for accessing archived web content indexed by SolrWayback. The API allows researchers to retrieve archived web pages, metadata, extracted links, raw WARC records, and search results from web archives.</p><p>SolrWayback provides access to ARC/WARC web archive collections indexed in Apache Solr and enables programmatic analysis of archived web content.</p><p>All endpoints are accessible under the base service path:</p><pre><code>/solrwayback/services/
</code></pre><p>Example base URL:</p><pre><code>http://localhost:8080/solrwayback/services/
</code></pre><hr><h1>Service Class</h1><p>Java class:</p><pre><code>dk.kb.netarchivesuite.solrwayback.service.SolrWaybackResource
</code></pre><p>This resource provides REST endpoints for retrieving archived resources and metadata stored in the SolrWayback index.</p><hr><h1>1. Retrieve Archived Web Page</h1><h2>Endpoint</h2><pre><code>GET /services/web/{timestamp}/{url}
</code></pre><h2>Description</h2><p>Returns the archived version of a webpage for a specific crawl timestamp.<br>The endpoint behaves similarly to the Wayback Machine playback mechanism.</p><h2>Path Parameters</h2>
Parameter | Type | Description
-- | -- | --
timestamp | string | Crawl timestamp in format YYYYMMDDhhmmss
url | string | Original URL of the resource

<p>Example error response:</p><pre><code class="language-json">{
  "error": "Resource not found",
  "status": 404
}
</code></pre><hr><h1>Research Use Cases</h1><p>Typical uses of the SolrWayback API include:</p><ul><li><p>Digital humanities research</p></li><li><p>Historical web content analysis</p></li><li><p>Web graph reconstruction</p></li><li><p>Dataset extraction for machine learning</p></li><li><p>Studying content evolution across time</p></li></ul><hr><h1>Related Components</h1><p>SolrWayback works together with the following systems:</p><ul><li><p>Apache Solr</p></li><li><p>ARC and WARC web archive files</p></li><li><p>Web archive indexing pipelines</p></li><li><p>NetarchiveSuite components</p></li></ul><hr><h1>Version</h1><p>This documentation describes the REST API exposed by:</p><pre><code>dk.kb.netarchivesuite.solrwayback.service.SolrWaybackResource
</code></pre><p>in the SolrWayback project.</p></body></html>