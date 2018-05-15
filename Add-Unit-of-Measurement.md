To add a custom unit of measurement to your PIM you need to create an instance of `core:UnitOfMeasurement` with the properties `core:name `and `core:symbol`. Recommended but optional is to add one or more description s language string.
```
:megaMeter a core:UnitOfMeasurement, owl:NamedIndividual ;
	core:name "megaMeter" ;
	core:symbol "10^6m" ;
	core:description "mega meter"@en .
```
If you re-use the BIM, you can also align new units of measurement with the QU ontology. This could look like this (example is part of the BIM).
```
:nanogram rdf:type qu-dim:MassUnit, owl:NamedIndividual ;
	core:name "nanogram" ;
	core:description "ng"@en ;
	core:symbol "ng"^^xsd:string ;
	qu:quantityKind qu-quantity:mass ;
	qu:referenceUnit qu-unit:kilogram ;
	qu:conversionOffset "0.0"^^xsd:double ;
	qu:conversionFactor "1.0E-12"^^xsd:double .
```