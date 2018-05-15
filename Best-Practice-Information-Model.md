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