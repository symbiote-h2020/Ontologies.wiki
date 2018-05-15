This examples hows a minimal valid PIM. When using it, you show change the URI from `http://www.example.com/ontology/examplePIM` to the URI of your model which should be under your control. The properties `rdfs:label`, `owl:versionInfo` and `rdfs:comment` are optional but recommended. Furthermore, you should adjust the version number of the imported version of CIM to match the deployment you are using, i.e. the Core you are trying to register with.
```
@prefix : <http://www.example.com/ontology/examplePIM#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix core: <http://www.symbiote-h2020.eu/ontology/core#> .
 
<http://www.example.com/ontology/examplePIM> a owl:Ontology ;                                           
	owl:imports <http://www.symbiote-h2020.eu/ontology/core/2.2.0> ;
	rdfs:label "My example PIM for paltform XY"@en ;                                           
	owl:versionInfo "v1.0.0 2018/02/20 12:00:00"^^xsd:string ;                                           
	rdfs:comment "Some more detailed description of the model and/or the platform"@en .
```
Now we have an 'empty' PIM containing everything defined in the CIM (through import) but no custom concepts. In the following we present how to add custom concepts.