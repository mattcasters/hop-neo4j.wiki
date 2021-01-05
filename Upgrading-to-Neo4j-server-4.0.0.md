# The right plugin version

Make sure to get version 5.0.0 or higher of this project

# Encryption

Neo4j server 4.0 takes security and encryption more seriously so you need to either turn encryption off in your Hop Neo4j connection or configure it properly.   See:  https://neo4j.com/docs/operations-manual/current/security/ssl-framework/

# Cypher syntax changes

Parameters are no longer specified like `{param}` but rather `$param`.  So make sure your manually entered statements are changed accordingly.  Neo4j server 4.0 will throw an error to remind you.

# Internal procedure output changes

## call db.indexes()

If you run this on 3.x using the Java drivers you would get the following kind of output in the "description" field:

`INDEX ON :LabelName(propertyName)`

On 4.x you don't get a description back anymore.  However you do get the name of the index and you can reference the index by name.
 
 