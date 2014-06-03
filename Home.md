Welcome to the cloudml wiki!

Before you start with CloudML, please have a look at the CloudML metamodel. It is the main API to use when interacting with CloudML.

# Metamodel 

CloudML allows developers to model the provisioning and deployment of a multi-cloud application at two levels of abstraction: (i) the Cloud Provider-Independent Model (CPIM), which specifies the provisioning and deployment of a multi-cloud application in a cloud provider-agnostic way ; (ii) the Cloud Provider-Specific Model (CPSM), which refines the CPIM and specifies the provisioning and deployment of a multi-cloud application in a cloud provider-specific way. This two-level approach is agnostic to any development paradigm and technology, meaning that the application developers can design and implement their applications based on their preferred paradigms and technologies.

CloudML is also inspired by component-based approaches in order to facilitate separation of concerns and reusability. In this respect, deployment models can be regarded as assemblies of components exposing ports, and bindings between these ports. To this end, CloudML implements the type-instance pattern. The figure below presents the main concepts of the type part of the metamodel. The POJO implementation of this metamodel is available [here](https://github.com/SINTEF-9012/cloudml/tree/master/model).

![Excerpt of the type part of the CloudML Metamodel](https://raw.githubusercontent.com/SINTEF-9012/cloudml/master/docs/images/cloudml_mm_types.png)

In the following, we provide a description of the most important classes and corresponding properties in the metamodel.

A _CloudMLModel_ consists of _CloudMLElements_ (these classes have been omitted from the previous Figure to increase the readability). A _CloudMLElement_ can be associated to _Property_ and _Resources_. A _Resource_ represents an artefact (e.g., scripts, binaries, configuration files, etc.) adopted to manage the deployment life-cycle (e.g., download, configure, install, start, and stop). The three main types of _CloudMLElements_ are _Component_, _Relationship_, and _ExecutionBinding_.

A _Component_ represents a reusable type of component. A _Component_ can be an _ExternalComponent_ managed and provided as a service by a _Provider_ (e.g., a Beanstalk container), or an _InternalComponent_ managed and deployed by CloudML (e.g., a Servlet container). 

A _VM_ is a type of _ExternalComponent_ and represents a reusable type of virtual machine (e.g., a virtual machine running Linux)

A _Port_ represents an interface of a component. A _Port_ can be a _ProvidedPort_, meaning that it supplies a feature provided by the component (e.g., the servlet provides a REST interface), or a _RequiredPort_, meaning that it consumes a feature (e.g., a servlet requires another servlet offering a REST interface). Only internal components can have a _RequiredPort_ since this requires to be fully managed by CloudML. The property _isMandatory_ represents that the internal component depends on this feature. The property _isLocal_ represents that the component requesting the feature and the component providing the feature have to be deployed on the same external component.

An _ExecutionPlatform_ port represents another type of interface of a component. An _ExecutionPlatform_ can be a _ProvidedExecutionPlatform_, meaning that a component supplies an execution environment (e.g., the servlet container has to be executed on a VM running Linux), or a _RequiredExecutionPlatform_, meaning that an internal component requires an execution platform in order to be executed.

A _Relationship_ represents a reusable type of relationship between ports of two internal components. A relationship can be associated to resources specifying how to configure the components in order to communicate with each other.

An _ExecutionBinding_ represents a reusable type of binding between a required and a provided execution platform port. Resources can be associated to Execution Binding specifying how to configure the execution platform and the component to be deployed on it. 

# API usages & Models

CloudML provides 3 ways of accessing its API in order to instantiate models:

1. Programatically, as a library via [the Java API] (https://github.com/SINTEF-9012/cloudml/tree/master/facade). This API is not yet fully implemented and we envision to provide [the following commands] (https://github.com/SINTEF-9012/cloudml/wiki/API).
2. From a JSON file via [the JSON codec] (https://github.com/SINTEF-9012/cloudml/tree/master/codecs/json).
3. From an Ecore/XMI file via [the XMI codec](https://github.com/SINTEF-9012/cloudml/tree/master/codecs/xmi), which you can create in an Eclipse editor.

In addition, CloudML offers a [DOT codecs](https://github.com/SINTEF-9012/cloudml/tree/master/codecs/dot), which generates a DOT file that can be used to visualize the topology of a deployment model. The list of codecs is available [here](https://github.com/SINTEF-9012/cloudml/tree/master/codecs)

_**TODO**: Make sure all the modules we refere to in these links have a proper README.MD. Make sure we provide some examples that can be made publicly available (with no key, etc)_

# CloudML engine

The enactment of CloudML models _i.e._ the actual deployment of services in the CloudML is realized by the CloudML engine. This engine can be accessed programatically via a [Facade](https://github.com/SINTEF-9012/cloudml/tree/master/facade), or via a [Shell](https://github.com/SINTEF-9012/cloudml/tree/master/ui/shell).

_**TODO**: elaborate more_