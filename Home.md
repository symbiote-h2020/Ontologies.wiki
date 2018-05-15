# Semantic Interoperability and Information Models in symbIoTe

symbIoTe is a framework that allows finding and accessing IoT resources across multiple heterogeneous IoT platforms. Unlike other frameworks and systems, symbIoTe does not require the platforms to adapt to a static predefined model but gives platform owners more freedom to choose the model used for describing their resources and data. For this, symbIoTe uses an approach to semantic interoperability called Core Information Model with Extensions as defined in [this paper](https://link.springer.com/chapter/10.1007/978-3-319-56877-5_1). 

According to this approach, each platform has to provide a Platform-Specific Information Model (PIM) used to describe its advertised resources. To ensure basic interoperability between platforms out-of-the-box, each PIM must be an extension of the Core Information Model (CIM). The CIM is an abstract model defining common concepts, relations and properties in the domains sensing, actuation and services. 

In symbIoTe, information models are represented as OWL2 ontologies. However, it is to notice that besides OWL2 makes the open-world assumption, the models in symbIoTe are used in a closed-world fashion. 


For details please visit the corresponding site
* [Core Information Model (CIM)](Core-Information-Model)
* [Best Practice Information Model (BIM)](Best-Practice-Information-Model)
* [Platform-Specific Information Model (PIM)](Platform-Specific-Information-Model)  
  * [Creating a PIM](Creating-a-PIM)
    * [OWL Requirements](OWL-Requirements)
    * [Add Sensor](Add-Sensor)
    * [Add Actuator](Add-Actuator)
    * [Add Property](Add-Property)
    * [Add Unit of Measurement](Add-Unit-of-Measurement)
    * [Add (physical) Property](Add-(physical)-Property)
    * [Re-use Existing Ontologies](Re-use-Existing-Ontologies)
* [Files & Versioning](Files-&-Versioning)