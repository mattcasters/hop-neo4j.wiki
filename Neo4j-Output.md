# Description

This transform allows you to do high performance updates in one node, two nodes or two nodes and a relationship.
The transform generates the required Cypher statements with accompanying parameters.

# Usage
You can update one node or two nodes and a relationship.
Nodes and relationships can have properties and the appropriate MERGE statements will be generated based on the information you provided.
Make use of the "Get fields" buttons on the right hand side of the dialog to prevent you from having to type too much.

# Labels

You can get one node labels from a list of fields or you can use static values (with optionally variables). If you specify both the static value will be used if the field value is null.  A label will not be used for the node if the label is null or empty.     

# Notable options: 

- Batch size : for better performance the transform will group records together in a single transaction
- Use CREATE in stead of MERGE : this bypasses any lookup and is faster.  It will also generate an UNWIND statement to group records together for even better performance.  No transactions are used in this case, just an implicit one (auto-commit).  Batch size is used for the number of records in one UNWIND statement.
- Create indexes: creates unique field constraints for all Primary properties in the nodes to make sure performance stays good when dealing with merges and lookup of nodes for relationships.  Feel free to drop indexes when doing big loads using CREATE.  You can then re-create the index or constraint after merge.  
 
# Screen shot

The following image describes a pipeline reading and loading data in parallel (configurable through parameter COPIES) using the Neo4j Output transform:

![image](https://user-images.githubusercontent.com/1724620/103621296-45edb780-4f35-11eb-8283-5ec5be0b5e66.png)
