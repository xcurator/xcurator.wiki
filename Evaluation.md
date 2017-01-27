For evaluation, we need the list of entities and attributes in the ground-truth RDF/OWL files. So far, there is no general approach to finding attributes and entities in an RDF/OWL file. We provide some methods to generated these files on different datasets.

   
##Bio2RDF

Run the following SPARQL query for extracting entities and attributes from bio2rdf owl files:

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX b2r: <http://bio2rdf.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX ns4: <http://bio2rdf.org/bio2rdf_vocabulary:>

SELECT  distinct ?t ?c
WHERE { 
?s rdf:type ?c .
?s ns4:identifier ?t
} order by ?c

```

The entities are `owl:Class` elements and the attributes are `owl:DatatypeProperty` elements. 
For exploring the owl files we are using [Protege](http://protege.stanford.edu/) editor.

Copy the entities and attributes to two separate files. Each entity and attribute should be in one line. Use these files for evaluation using `-eval` switch. 
 
Example `attr.txt`:
```
toxicity
substructures
pharmaceutical
inchikey
smiles
molecular-weight
source
...
```
