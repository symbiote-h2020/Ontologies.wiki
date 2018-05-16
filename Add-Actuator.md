Adding a custom actuator is the same as adding a custom sensor, e.g.
```
:Light a owl:Class ;              
	rdfs:subClassOf core:Actuator .
```

However, it is recommended to also add custom capabilities to be used with this type of actuator. This requires to also have some properties defined in your PIM as explained [here](https://github.com/symbiote-h2020/Ontologies/wiki/Add-Property). 

Here is an example from the Smart Residence use case of on/off capability for a light.
```
:OnOffCapability a owl:Class ;                      
	rdfs:subClassOf core:Capability ;
	rdfs:subClassOf	[ 
		a owl:Restriction ;
		owl:onProperty core:hasEffect ;
		owl:onClass :OnOffEffect ;
		owl:minQualifiedCardinality "1"^^xsd:nonNegativeInteger
	] ;
	rdfs:subClassOf	[ 
		a owl:Restriction ;
		owl:onProperty core:hasParameter ;
		owl:hasValue [ 
			a core:Parameter ;
			core:name "on"^^xsd:string ;
			core:mandatory "true"^^xsd:boolean ;
			core:hasDatatype core:boolean
	]] .

:OnOffEffect a owl:Class ;
	rdfs:subClassOf core:Effect ;
	rdfs:subClassOf [ 
		a owl:Restriction ;
		owl:onProperty core:affects ;
		owl:hasValue :onOffState
	] .
	
:onOffState a owl:NamedIndividual ;
	a core:Property ;
	core:name "onOffState"^^xsd:string .
```

For registering an instance of `Light` to the symbIoTe Core, you can use the following code (where pim: is defined as the prefix to your PIM and pim:locationX is the location of lightX defined in the PIM)
```
lightX a owl:NamedIndividual ;
    a pim:Light ;
    a core:FeatureOfInterest ;
	core:name "name of light X" ;
	core:locatedAt pim:locationX ;
    core:hasCapability [ 
		a pim:OnOffCapability ;
		core:hasEffect [ 
			a pim:OnOffEffect ;
			core:affectsFeature :lightX
	]].
```

Most of the time it is also needed to describe the changes an actuator has on its environment (called the effect in symbIoTe). This requires that the PIM contains a model of the environment, e.g. classes like building, floor, room and instances of them linked to each other, that can be used as target feature of interest of an effect. How to create these is described [here](https://github.com/symbiote-h2020/Ontologies/wiki/Add-Feature-Of-Interest).

To do so, we would add the following to the above PIM definition
```
:Room a owl:Class ;	
	a rdfs:subclassOf core:SymbolicLocation ;
	a core:FeatureOfInterest .
	
:roomX a owl:NamedIndividual ;
	a :Room ;
	core:name "name of room X" .
```

and change to registration with Core to the following (changes highlighted in bold)
<pre>
:lightX a owl:NamedIndividual ;
    a pim:Light ;
    a core:FeatureOfInterest ;
	core:name "name of light X" ;
	core:locatedAt <b>:roomX</b> ;
    core:hasCapability [ 
		a pim:OnOffCapability ;
		core:hasEffect [ 
			a pim:OnOffEffect ;
			core:affectsFeature :lightX
		] ;
		<b>core:hasEffect [
			a Effect ;
			core:affectsProperty qu-quantity:illuminance ;
			core:affectsFeature :roomX
	]</b>].
</pre>