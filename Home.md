**This document is currently under construction.**
***

# Semantic Interoperability and Information Models in symbIoTe

symbIoTe is a framework that allows finding and accessing IoT resources across multiple heterogeneous IoT platforms. Unlike other frameworks and systems, symbIoTe does not require the platforms to adapt to a static predefined model but gives platform owners more freedom to choose the model used for describing their resources and data. For this, symbIoTe uses an approach to semantic interoperability called Core Information Model with Extensions as defined in [this paper](https://link.springer.com/chapter/10.1007/978-3-319-56877-5_1). 

According to this approach, each platform has to provide a Platform-Specific Information Model (PIM) used to describe its advertised resources. To ensure basic interoperability between platforms out-of-the-box, each PIM must be an extension of the Core Information Model (CIM). The CIM is an abstract model defining common concepts, relations and properties in the domains sensing, actuation and services. 

In symbIoTe, information models are represented as OWL2 ontologies. However, it is to notice that besides OWL2 makes the open-world assumption, the models in symbIoTe are used in a closed-world fashion. 

# Core Information Model
![](https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/figures/Core%20Information%20Model%20v2.2.0.png)
The Core Information Model (CIM) define a basic vocabulary that is shared between all platforms. It is designed to be as abstract as possible but at the same time as detailed as needed (so that symbIoTe can understand certain data from each platform). The most important class is `Resource` and it's subclasses `Service`, `Actuator` and `Sensor` as they describe the types of resources that can be registered with the Core. Because of it's abstract nature, it is not detailed enough to be used as a PIM on its own. For example it defines the class `UnitOfMeasurement` and that each instance needs to have the properties `name` and `symbol` of type string but does not provide any instances that could be used when registering resources in the Core, e.g. degree Celsius. Therefore, to actually register a platform with symbIoTe you need a PIM. 


# Best Practice Information Model (BIM)
The BIM is a PIM covering all the domains of the symbIoTe use cases, i.e. smart yachting, smart home, smart stadium and smart mobility. Additionally, it defines a broad range of properties and units of measurement based on the [Ontology for Quantity Kinds and Units](https://www.w3.org/2005/Incubator/ssn/ssnx/qu/qu-rec20.html). It is split up into eight smaller ontologies, one per use case domain
* http://www.symbiote-h2020.eu/ontology/bim/smartmobility
* http://www.symbiote-h2020.eu/ontology/bim/smartresidence
* http://www.symbiote-h2020.eu/ontology/bim/smartstadium														* http://www.symbiote-h2020.eu/ontology/bim/smartyachting

and four addressing cross-domain issues
* http://www.symbiote-h2020.eu/ontology/bim/unit (use-case-specific units of measurement)
* http://www.symbiote-h2020.eu/ontology/bim/property (use-case-specific properties)
* http://www.symbiote-h2020.eu/ontology/bim/qu-align (alignment with QU ontology)
* http://www.symbiote-h2020.eu/ontology/bim/parametervalues (accessing latest parameter value of a service/actuator)

![](https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/figures/Best%20Practice%20Information%20Model%20v2.2.0%20-%20Overview.png)

Although the BIM will probably not be fully suited for your platform, it might be of good use. If it is close to what you want, you might decide to use it as a starting point and for your own PIM. Even if your domain is completely different than the ones used in the BIM you might find it very helpful to re-use existing properties and units of measurement. This is also highly recommended wherever possible as it provides out-of-the-box interoperability for the shared terms. 


# Creating your Platform-Specific Information Model (PIM)

If you want to register your platform with symbIoTe and the BIM does not fulfill your needs to describe your resources, you need to create a PIM. The following section describes how this is done and provides many useful examples. But first of all some short theoretical things. PIMs are, as all other information models in symbIoTe, expressed as OWL2 ontologies. If you never heard of [Resource Description Format (RDF)](https://www.w3.org/RDF/) and [Web Ontology Language (OWL)](https://www.w3.org/OWL/) you should get yourself familiar with it. I'll try to explain the most important things in just two sentences.
And ontology can be seen as a number of triples in the form of `<subject> <predicate> <object>`  where RDF and OWL are vocabularies defining well-known terms such as `a`, `owl:Class`, `owl:DatatypeProperty`, `owl:Restriction` and many more. Based on the existing vocabularies an ontology defines are more complex model which can define its own classes, data and object properties (also called predicates or relations) and individuals.
All examples in this section are written in the Turtle Syntax (which is a sorthened form of the above introduced list of triples) but any other RDF serilization format can be used, e.g. RDF/XML, N-Triples, JSON-LD, etc.
The easiest ways to create/edit OWL2 files are either with a simple text editor or to use an editor like [Protégé](https://protege.stanford.edu/).

## OWL requirements
To be usable as PIM, an OWL2 ontology has to fulfill some additional requirements.

* A PIM file must contain exactly one `owl:Ontology` definition, e.g. `<http://www.example.com/ontology/examplePIM> a owl:Ontology .`
* the ontology must import CIM directly either by version IRI (highly advised to use), e.g. `<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core/2.2.0> .` or by static IRI (not advised as this model might change in the future), e.g. `<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core .`
* the ontology must not contain any definitions inside the CIM namespace, e.g. `<http://www.symbiote-h2020.eu/ontology/core/mySensor> a <http://www.symbiote-h2020.eu/ontology/core/Sensor> .` would not be allowed
* all used classes need to be explicitely defined, either in the PIM itself or in an imported ontology
* the most important point is, that cardinality restrictions of OWL2 are used with a slightly different semantic in this context as we are using it in a context with closed-world assumption. This is needed to specific cardinality of properties and relations of objects. The OWL2 cardinality restriction expressions `owl:qualifiedCardinality`, `owl:minQualifiedCardinality` and `owl:maxQualifiedCardinality` are used in the following combinations to represent the well-known cardinality types of information models
  * [n] with n > 0 = `owl:qualifiedCardinality` n
  * [n..*] with n >= 0 = `owl:minQualifiedCardinality` n
  * [n..m] = `owl:minQualifiedCardinality` n & `owl:maxQualifiedCardinality` m

## Create custom PIM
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

## Add Sensor Subclass
Adding a custom sensor subclass is straight forward.
```
:TemperatureSensor a owl:Class ;              
	rdfs:subClassOf core:Sensor .
```

## Add Property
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

### Add Unit of Measurement	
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
### Add Property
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
### Re-use existing ontologies
The BIM already offers over 1000 properties and over 800 units of measurement which can easily be re-used. Most of them come from the [Ontology for Quantity Kinds and Units](https://www.w3.org/2005/Incubator/ssn/ssnx/qu/qu-rec20.html). There are two ways to check if the property/unit of measurement you are looking for are already defined in the BIM.

First option is to look at ontology definitions itself using a text editor. There are three ontologies to look at. http://www.symbiote-h2020.eu/ontology/bim/qu-align contains all units and properties coming from the QU ontology. Properties/Units of measurements additionally defined by symbIoTe can be found in http://www.symbiote-h2020.eu/ontology/bim/property resp. http://www.symbiote-h2020.eu/ontology/bim/unit.

Second option is to use an ontology editor like [Protégé](https://protege.stanford.edu/). Once installed and started, you can open the BIM (File -> Open from URL...-> insert https://www.symbiote-h2020.eu/ontology/bim -> OK) which may take a while since all imported ontologies are fetched recursively. Once loaded you can either browse the class hierarchy and see all instances per class or you can use the search functionality to directly find what you are looking for (Edit -> Find...).
![](https://github.com/symbiote-h2020/Ontologies/raw/master/etc/Protege_Search.PNG)

Once you found something that you want to re-use you just need to import the containing ontology/ontologies to your PIM, e.g. to import units and properties from BIM
```
<http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/bim/unit/2.2.0>,
		<http://www.symbiote-h2020.eu/ontology/bim/property/2.2.0>,
		<http://www.symbiote-h2020.eu/ontology/bim/qu-align/2.2.0> .
```

The same procedure applies when re-using other existing ontologies. Important: you can only re-use OWL ontologies. RDF/S ontology first need to be converted to OWL to be usable.  

## URLs & Versioning
All ontology files are hosted under the symbIoTe website `https://www.symbiote-h2020.eu/ontology/[ontology file]` as well as on Github. Ontologies in symbIote are versioned so that existing deployments of older versions of the software won't break when a new version of an ontology is released. This means, for each ontology there is a latest version available via the URL `https://www.symbiote-h2020.eu/ontology/[ontology file]` which will always be updated to the latest version without notification and a stable version `https://www.symbiote-h2020.eu/ontology/[ontology file]/[version number]` which will never change once online. It is highly recommended to always use the stable version hosted under the symbIoTe website whenever referencing a symbIoTe ontology. 

