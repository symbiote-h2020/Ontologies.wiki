The Parameter Values Ontology is a helper ontology to describe how to fetch the latest values of a service or actuator or more concrete, its capabilities. This is useful e.g. when building an application that uses UI elements such as sliders, color pickers, etc. to manipulate actuators or invoke services.

![](https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/figures/Best%20Practice%20Information%20Model%20v2.2.0%20-%20ParameterValues.png)

# Detailed Description
A capability/service as defined in CIM can have multiple parameters. There are three ways how the latest values for this parameters can be obtained that are represented in the ontology as subclasses of `ParameterValueLookupInfo`
* via a single sensor that provides all values at once --> `SingleSensorLookupInfo`
* via multiple sensors, one for each value --> `MultiSensorLookupInfo`
* via a service providing the requested values --> `ServiceLookupInfo`

# Source Files
The latest version of the ontology is available under https://github.com/symbiote-h2020/Ontologies/raw/master/v2.2.0/bim-parametervalues-v2.2.0.ttl