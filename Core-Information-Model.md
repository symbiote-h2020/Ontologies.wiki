![](https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/figures/Core%20Information%20Model%20v2.2.0.png)

The Core Information Model (CIM) define a basic vocabulary that is shared between all platforms. It is designed to be as abstract as possible but at the same time as detailed as needed (so that symbIoTe can understand certain data from each platform). 

The most important class is `Resource` and it's subclasses `Service`, `Actuator` and `Sensor` as they describe the types of resources that can be registered with the Core. Because of it's abstract nature, it is not detailed enough to be used as a PIM on its own. For example it defines the class `UnitOfMeasurement` and that each instance needs to have the properties `name` and `symbol` of type string but does not provide any instances that could be used when registering resources in the Core, e.g. degree Celsius. 

Therefore, to actually register a platform with symbIoTe it is highly advised to use a PIM. Nevertheless, it is possible to use symbIoTe only with the CIM but with the price of having only minimal semantic interoperability.