Following code in Solr-in-Action:

Chapter 2
run docker-compose up

    docker exec -ti solr /bin/bash
    cd solr/solr-4.7.0/example
    java -jar start.jar
    #start on different port
    java -Djetty.port=8080 -jar start.jar

to view solr gui:
http://localhost:8983/solr/#/ 

cntrl-c to stop running solr in container

cheat sheet tree
https://www.geeksforgeeks.org/tree-command-unixlinux/
tree -L [levels]
**-a :** All files are printed. By default, tree does not print hidden files (those beginning with a dot `.’). In no event does tree print the file system constructs `.’ (current directory) and `..’ (previous directory).  
**-d :** List directories only.  
**-f :** Prints the full path prefix for each file.

adding documents to collection
Solr_in_Action[1].pdf

    cd $SOLR_INSTALL/example/exampledocs
    java -jar post.jar *.xml

*to view documents*
http://localhost:8983/solr/#/ 

*to view in solritas*
http://localhost:8983/solr/collection1/browse

created copy of example to cvpipeline with salesorders as a collection.  
The files for this are in a shared volume \example\cvpipeline

tips: 
copy directory
`cp -R example cvpipeline` 
delete directory
`rm -rf example-DIH`
rename directory
`mv collection1 salesorders`

using shared volume to make changes to file then copy to solr\solr4.7.0 directory on container to run solr server

edited file
cvpipeline\solr\salesorder\core.properties
`name=cvpipeline`

chapter 3 notes:
Solr’s relevancy scores are based upon the Similarity class, which can be defined on a per-field basis in Solr’s schema.xml 
Term frequency
Inverse document frequency

### Boosting
Query-time boosting
  boost of 2.5 to the search phrase in the title field, while pro- viding the default boost of 1.0 to the description field
`title:(solrinaction)^2.5description:(solrinaction)` 

   penalize certain terms if a boost of less than 1.0
`title:(solrinaction)description:(solrinaction)^0.2`


`title:(solr^2in^.01action^1.5)^3OR"solrinaction"^2.5`
#### Normalization factors
field normalization factor- calculated at index time and are represented as an additional byte per field in the Solr index.


REQUIRED
`+new +house`
`new AND house`

OPTIONAL
`new house`
`new OR house`

NEGATED
new house –rental
new house NOT rental

PHRASES
"new home" OR "new house"
"3 bedrooms" AND "walk in closet" AND "granite countertops"

GROUPED EXPRESSIONS
New AND (house OR (home NOT improvement NOT depot NOT grown))
(+(buying purchasing -renting) +(home house residence –(+property -bedroom)))

FUZZY Matching
offi* Matches office, officer, official, and so on
off*r Matches offer, officer, officiator, and so on
off?r Matches offer, but not officer

created:[2012-02-01T00:00.0ZTO2012-08-02T00:00.0Z]
yearsOld:[18 TO 21] Matches 18, 19, 20, 21
yearsOld:{18TO21} Matches19and20butnot18or21
yearsOld:[18TO21} Matches18,19,20,butnot21
price:[12.99 TO 14.99] Matches 12.99, 13.000009, 14.99, etc.

FUZZY/EDIT-DISTANCE SEARCHING
administrator~ Matches: adminstrator, administrater, administratior, and so forth
administrator~1 Matcheswithinoneeditdistance.
administrator~N MatcheswithinNeditdistances.

PROXIMITY SEARCHING
"chief officer"~1
"chief officer"~N

### configuration files

solr.xml—Defines properties related to administration, logging, sharding, and SolrCloud
solrconfig.xml—Defines the main settings for a specific Solr core
schema.xml—Defines the structure of your index, including fields and field types

mainsetting- solrconfig.xml - intializes the core
/solr/solr-4.7.0/example/solr/collection1/conf

Request Handling
Requests to Solr happen over HTTP
query Solr, then you send an HTTP GET request
if you want to index a document in Solr, you use an HTTP POST request