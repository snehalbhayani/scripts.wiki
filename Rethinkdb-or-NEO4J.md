# Worndet to a document based or graph based data storage    
When it came to converting wordnet to persistence based solutions, there were certain parameters to be considered, out of which the most important was provisioning for more efficient retrieval of words and relationships later on through an API. The databases tried out have been RethinkDB(a document based storage) and NEO4J(a graph based storage). After a few trials, NEO4J was found to be better as its graph based processing and storage best mimics the structure of wordnet. Approximately there are 120000 words and 1400000 relationships among words. A worst case scenario would need to traverse through all of these words and relationships. Hence current implementation of wordnet conversion converts to NEO4J based graphs.    
    
There are major two kinds of graphs which can be created. If one follows the concept of wordnet's structure, there are words and then there are senses or definitions of those words. A group of words can have the same sense and a word can have multiple senses. So as a part of an experiment the conversion script can convert wordnet to two kinds of graphs, 1. A graph where nodes are words and edges are relations between words and senses are also edges that cluster words, and 2. A graph where both senses and words are nodes and edges can be relations between words or relations between senses or assignment of a word to a sense.    
    
  Syntactic dependency trees are important for sentence similarity and word sense disambiguation. Hence a graph is prepared which is actually a dependency network made up of dependency trees for each of the sentences in a specified corpus.    
    
# Issues with NEO4J installation, and usage    
    
NEO4J server is a JVM(JAVA) based engine which literally eats into system resources. And the size of the graph affects the performance and the way conversion is to be performed. As far as installation is concerned, the various APIs that would query the graph for word and relationships lookup need to query various graphs. As a single NEO4J server instance can connect to only one graph instance, there has to be a chunk of logic to enable smart switching of graph connected and restarting of NEO4J server.    
    
Editing graph(operations like adding words, sentences, relationships etc.) can be a daunting task if the size of the graph crosses a threshold or can be heavily dependent on the system resources.    
    
    
# Practical information regarding NEO4J server and NEO4J client    
    
A thin python wrapper is used to interact with the server, wherein the server configuration mostly includes endpoints for interaction, server distribution path and typically the server is hosted on a remote system.    