Adding a property is very similar to adding a unit of measurement. 
```
:batteryLevel a core:Property, owl:NamedIndividual ;
	core:name "battery level" ;
	core:description "state of charge of a battery"@en .
```
Again you can align it with the QU ontology if you like.
```
:carbonDioxideConcentration a qu-dim:Concentration, owl:NamedIndividual ;
	core:name "carbon dioxide concentration" ;
	core:description "carbon dioxide concentration"@en ;
	skos:inScheme qu-dim:airQualityScheme ;
	qu:propertyType qu-quantity:fraction .
```