To be usable as PIM, an OWL2 ontology has to fulfill some additional requirements.

* A PIM file must contain exactly one `owl:Ontology` definition, e.g. `<http://www.example.com/ontology/examplePIM> a owl:Ontology .`
* the ontology must import CIM directly either by version IRI (highly advised to use), e.g. `<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core/2.2.0> .` or by static IRI (not advised as this model might change in the future), e.g. `<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core .`
* the ontology must not contain any definitions inside the CIM namespace, e.g. `<http://www.symbiote-h2020.eu/ontology/core/mySensor> a <http://www.symbiote-h2020.eu/ontology/core/Sensor> .` would not be allowed
* all used classes need to be explicitely defined, either in the PIM itself or in an imported ontology
* the most important point is, that cardinality restrictions of OWL2 are used with a slightly different semantic in this context as we are using it in a context with closed-world assumption. This is needed to specific cardinality of properties and relations of objects. The OWL2 cardinality restriction expressions `owl:qualifiedCardinality`, `owl:minQualifiedCardinality` and `owl:maxQualifiedCardinality` are used in the following combinations to represent the well-known cardinality types of information models
  * [n] with n > 0 = `owl:qualifiedCardinality` n
  * [n..*] with n >= 0 = `owl:minQualifiedCardinality` n
  * [n..m] = `owl:minQualifiedCardinality` n & `owl:maxQualifiedCardinality` m