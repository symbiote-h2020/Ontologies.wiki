A feature of interest in symbIoTe is used as define in the [SSN ontology](https://www.w3.org/2005/Incubator/ssn/ssnx/ssn)
> A feature is an abstraction of real world phenomena (thing, person, event, etc).
It is the same as `feature` in [OGC Observations and Measurements](http://www.opengeospatial.org/standards/om).

As sensors and actuators are observing and manipulating the real world, we need a model describing the parts of the world that are relevant in the domain at hand. Therefore, a PIM should also contain classes and instances describing this 'world model'. This could be classes like building, floor, room, table, yacht, person, factory, etc. All instances of these classes should also be made instance of core:FeatureOfInterest (multiple inheritance is possible in RDF, as well as an instance belonging to multiple classes).
The easiest way to achieve this is to define all these model classes as a subclass of core:FeatureOfInterest, e.g.

```
:Building a owl:Class ;
	rdfs:subclassOf core:SymbolicLocation ;
	rdfs:subclassOf core:FeatureOfInterest .
	
:buildingX a owl:NamedIndividual ;
	a :Building ;
	core:name "name of building X" .
```