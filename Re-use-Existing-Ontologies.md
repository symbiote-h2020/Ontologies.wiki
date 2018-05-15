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