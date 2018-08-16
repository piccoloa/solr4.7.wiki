Following code in Solr-in-Action:

Chapter 2
run docker-compose up

    docker exec -ti solr /bin/bash
    cd solr-4.7.0/example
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

 ****** these are commands to follow along end of chapter 2 .. stuck on #4  2.4 page 72
32  cp -R example cvpipeline
34  cd cvpipeline/
36  rm -rf example-DIH
37  rm -rf multicore
39  cd ..
40  cd cvpipeline/
41  ls
42  cd solr
43  ls
44  mv collection1 salesorders
45  ls
46  vi core.properties
47  ls
48  cd ..
49  ls
50  cd ..
52  cd cvpipeline/
54  cd solr
56  cd salesorders/
57  ls
58  vim core.properties
59  cat core.properties

