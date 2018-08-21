### configuration files

 - solr.xml—Defines properties related to administration, logging,
   sharding, and SolrCloud 
   
 - solrconfig.xml—Defines the main settings for
   a specific Solr core
  - schema.xml—Defines the structure of your index,
   including fields and field types

mainsetting- solrconfig.xml - intializes the core
/solr/solr-4.7.0/example/solr/collection1/conf

Request Handling
Requests to Solr happen over HTTP
query Solr, HTTP GET request  
index a document in Solr, HTTP POST request

In Solr, there are two main types of request handlers: search handler for query pro- cessing and update handler for indexing

page 94: search handler is comprised of the following phases

bookmark page 125:
4.2.4 Extending query processing with search components