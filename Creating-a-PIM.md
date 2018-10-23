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

# OWL Requirements
To be usable as PIM, an OWL2 ontology has to fulfill some additional requirements.

* A PIM file must contain exactly one `owl:Ontology` definition, e.g. `<http://www.example.com/ontology/examplePIM> a owl:Ontology .`
* the ontology must import CIM directly either by version IRI (highly advised to use), e.g. `<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core/2.2.0> .` or by static IRI (not advised as this model might change in the future), e.g. `<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core .`
* the ontology must not contain any definitions inside the CIM namespace, e.g. `<http://www.symbiote-h2020.eu/ontology/core/mySensor> a <http://www.symbiote-h2020.eu/ontology/core/Sensor> .` would not be allowed
* all used classes need to be explicitely defined, either in the PIM itself or in an imported ontology
* a PIM most not have circular/recursive relations, i.e. X -> some_predicate -> X is not allowed inside a PIM as well as x -> some_predicate -> Y, Y -> some_other_predicate -> X
* the most important point is, that cardinality restrictions of OWL2 are used with a slightly different semantic in this context as we are using it in a context with closed-world assumption. This is needed to specific cardinality of properties and relations of objects. The OWL2 cardinality restriction expressions `owl:qualifiedCardinality`, `owl:minQualifiedCardinality` and `owl:maxQualifiedCardinality` are used in the following combinations to represent the well-known cardinality types of information models
  * [n] with n > 0 = `owl:qualifiedCardinality` n
  * [n..*] with n >= 0 = `owl:minQualifiedCardinality` n
  * [n..m] = `owl:minQualifiedCardinality` n & `owl:maxQualifiedCardinality` m