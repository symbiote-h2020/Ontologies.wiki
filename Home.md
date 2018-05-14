**This document is currently under construction.**

***


This Wiki provides a detailed information about semantic interoperability and information models in symbIoTe.

symbIoTe is a framework that allows finding IoT resources across multiple heterogeneous IoT platforms and accessing them. Unlike other frameworks and systems, symbIoTe does not require the platforms to adapt to a static predefined model but gives platform owners more freedom to choose the model used describing their resources and data. For this, symbIoTe uses an approach to semantic interoperability called Core Information Model with Extensions as defined in [this paper](https://link.springer.com/chapter/10.1007/978-3-319-56877-5_1). 

According to this approach, each platform has to provide a Platform-Specific Information Model (PIM) used to describe its advertised resources. To ensure basic interoperability between platforms out-of-the-box, each PIM must be an extension of the Core Information Model (CIM). The CIM is an rather model defining common concepts, relations and properties in the domains sensing, actuation and services. 

In symbIoTe, information models are represented as OWL2 ontologies. However, it is to notice that besides OWL2 makes the open-world assumption, the models in symbIoTe are used in a closed-world fashion. More details about symbIoTe-specific usage of ontologies is provided in .......

# Core Information Model
![](https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/figures/Core%20Information%20Model%20v2.2.0.png)
The Core Information Model (CIM) define a basic vocabulary that is shared between all platforms. It is designed to be as abstract as possible but at the same time as detailed as needed (so that symbIoTe can understand certain data from each platform). The most important class is Resource and it's subclasses Service, Actuator and Sensor as they describe the types of resources that can be registered with the Core. Because of it's abstract nature, it is not detailed enough to be used as a PIM on its own. For example it defines the class UnitOfMeasurement and that each instance needs to have the properties name and symbol of type string but does not provide any instances that could be used when registering resources in the Core, e.g. degree Celsius. Therefore, to actually register a platform with symbIoTe you need a PIM. 


# Best Practice Information Model (BIM)
The BIM is a PIM covering all the domains of the symbIoTe use cases, i.e. smart yachting, smart home, smart stadium and smart mobility. Additionally, it defines a broad range of properties and units of measurement based on the Ontology for Quantity Kinds and Units https://www.w3.org/2005/Incubator/ssn/ssnx/qu/qu-rec20.html. It is split up into four smaller ontologies each covering on of the domains units of measurement, properties, parameter values, alignment with QU ontology and four each covering one of the use case domains. 
![](https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/figures/Best%20Practice%20Information%20Model%20v2.2.0%20-%20Overview.png)

Although the BIM will probably not be fully suited for your platform, it might be of good use. If it is close to what you want, you might decide to use it as a starting point and for your own PIM. Even if your domain is completely different than the uses used in the BIM you might find it very helpful to re-use existing properties and units of measurement. This is also highly recommended wherever possible as it provides out-of-the-box interoperability for the shared terms. 


# Creating your Platform-Specific Information Model (PIM)

If you want to register your platform with symbIoTe and the BIM does not fulfill your needs to describe your resources, you need to create a PIM. The following section describes how this is done and provides many useful examples. But first of all some short theoretical things. PIMs are, as all other information models in symbIoTe, expressed as OWL2 ontologies. If you never heard of Resource Description Format (RDF) and Web Ontology Language (OWL/OWL2) you should get yourself familiar with it. I'll try to explain the most important things in just two sentences.
And ontology can be seen as a number of triples in the form of '<subject, predicate, object> .' where RDF, OWL and OWL2 are vocabularies defining well-known terms such as X <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> Y or short X rdf:type Y (using namespace, so-called prefixes; rdf:type is also often refered to be 'a' as in "is a"), owl:Class and many more. Based on the existing vocabularies an ontology defines are more complex model which can define its own classes, data and object properties (also called predicates or relations) and individuals.
All examples in this section are written in the Turtle Syntax (which is a sorthened form of the above introduced list of triples) but any other RDF serilization format can be used, e.g. RDF/XML, N-Triples, JSON-LD, etc.
The easiest ways to create/edit OWL2 files are either with a simple text editor or to use an editor like Protégé (https://protege.stanford.edu/).

## OWL requirements
To be usable as PIM, an OWL2 ontology has to fulfill some additional requirements.

* A PIM file must contain exactly one owl:Ontology definition, e.g. <http://www.example.com/ontology/examplePIM> rdf:type owl:Ontology .
* the ontology must import CIM directly either by version IRI (highly advised to use), e.g. <http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core/2.2.0> . or by static IRI (not advised as this model might change in the future), e.g. <http://www.example.com/ontology/examplePIM> owl:imports <http://www.symbiote-h2020.eu/ontology/core .
* the ontology must not contain any definitions inside the CIM namespace, e.g. <http://www.symbiote-h2020.eu/ontology/core/mySensor> a <http://www.symbiote-h2020.eu/ontology/core/Sensor> . would not be allowed
* all used classes need to be explicitely defined, either in the PIM itself or in an imported ontology
* the most important point is, that cardinality restrictions of OWL2 are used with a slightly different semantic in this context as we are using it in a context with closed-world assumption. This is needed to specific cardinality of properties and relations of objects. The OWL2 cardinality restriction expressions owl:qualifiedCardinality, owl:minQualifiedCardinality and owl:maxQualifiedCardinality are used in the following combinations to represent the well-known cardinality types of information models
  * [n] with n > 0 = owl:qualifiedCardinality n
  * [n..*] with n >= 0 = owl:minQualifiedCardinality n
  * [n..m] = owl:minQualifiedCardinality n & owl:maxQualifiedCardinality m

## Create custom PIM
<details>

```
@prefix : <http://www.example.com/ontology/examplePIM#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix core: <http://www.symbiote-h2020.eu/ontology/core#> .
 
<http://www.example.com/ontology/examplePIM> rdf:type owl:Ontology ;                                           
	owl:imports <http://www.symbiote-h2020.eu/ontology/core/2.2.0> ;
	rdfs:label "My example PIM for paltform XY"@en ;                                           
	owl:versionInfo "v1.0.0 2018/02/20 12:00:00"^^xsd:string ;                                           
	rdfs:comment "Some more detailed description of the model and/or the platform"@en .
```
</details>

## Add sensor subclass
<details>

```
:TemperatureSensor rdf:type owl:Class ;              
	rdfs:subClassOf core:Sensor .
```
</details>

## Add property

### data property
<details>

```
:variance rdf:type owl:DatatypeProperty ;
	rdfs:range xsd:double .
	 
:TemperatureSensor rdfs:subClassOf [
	rdf:type owl:Restriction ;
	owl:onProperty :variance ;
	owl:onDataRange xsd:double ;
	owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger
] .

```
</details>

### object property
<details>

```
:minTemperature rdf:type owl:DatatypeProperty ;
	rdfs:range xsd:double .
	 
:maxTemperature rdf:type owl:DatatypeProperty ;
	rdfs:range xsd:double .
	 
:hasTemperatureRange rdf:type owl:ObjectProperty ;                   
	rdfs:domain :TemperatureSensor ;
	rdfs:range :TemperatureRange .
 
:TemperatureRange rdf:type owl:Class ;              
	rdfs:subClassOf [
		rdf:type owl:Restriction ;
		owl:onProperty :minTemperature ;
		owl:onDataRange xsd:double ;
		owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger
	] ;
	rdfs:subClassOf [
		rdf:type owl:Restriction ;
		owl:onProperty :maxTemperature ;
		owl:onDataRange xsd:double ;
		owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger
	] .
 
:TemperatureSensor rdfs:subClassOf [
	rdf:type owl:Restriction ;
	owl:onProperty :hasTemperatureRange ;
	owl:onClass :TemperatureRange ;
	owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger
] .

```
</details>

### Add unit of measurement	

### Add property

### Re-use existing ontologies (e.g. BIM)
Finding existing entities



## URLs & Versioning
All ontology files are hosted under the symbIoTe website https://www.symbiote-h2020.eu/ontology/[ontology file] as well as on Github. Ontologies in symbIote are versioned so that existing deployments of older versions of the software won't break when a new version of an ontology is released. This means, for each ontology there is a latest version available via the URL https://www.symbiote-h2020.eu/ontology/[ontology file] which will always be updated to the latest version without notification and a stable version https://www.symbiote-h2020.eu/ontology/[ontology file]/[version number] which will never change once online. It is highly recommended to always use the stable version hosted under the symbIoTe websitre whenever referencing a symbIoTe ontology. 

