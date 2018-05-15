In OWL there two types of properties: `owl:DatatypeProperty` defining relations between an instance and a concrete value and `owl:ObjectProperty` defining relations between to instances.

### Data Property
This example defines a data property of type double called `variance`. Additionally, it defines that each instance of `:TemperatureSensor ` has to have this property exactly one time. 
```
:variance a owl:DatatypeProperty ;
	rdfs:range xsd:double .
	 
:TemperatureSensor rdfs:subClassOf [
	a owl:Restriction ;
	owl:onProperty :variance ;
	owl:onDataRange xsd:double ;
	owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger
] .

```

### Object Property
This example shows the definition of an additional object property `:hasTemperatureRange`. Each instance of `:TemperatureSensor` must have a property `:hasTemperatureRange` pointing to an instance of `:TemperatureRange` which itself must have two data properties of type double named `:minTemperature` and `:maxTemperature`.
```
:minTemperature a owl:DatatypeProperty ;
	rdfs:range xsd:double .
	 
:maxTemperature a owl:DatatypeProperty ;
	rdfs:range xsd:double .
	 
:hasTemperatureRange a owl:ObjectProperty ;                   
	rdfs:domain :TemperatureSensor ;
	rdfs:range :TemperatureRange .
 
:TemperatureRange a owl:Class ;              
	rdfs:subClassOf [
		a owl:Restriction ;
		owl:onProperty :minTemperature ;
		owl:onDataRange xsd:double ;
		owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger
	] ;
	rdfs:subClassOf [
		a owl:Restriction ;
		owl:onProperty :maxTemperature ;
		owl:onDataRange xsd:double ;
		owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger
	] .
 
:TemperatureSensor rdfs:subClassOf [
	a owl:Restriction ;
	owl:onProperty :hasTemperatureRange ;
	owl:onClass :TemperatureRange ;
	owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger
] .
```