Welcome to the cloudml wiki!

# API & Metamodel

Before you start with CloudML, please have a look at the CloudML metamodel. It is the main API to use when interacting with CloudML. In particular, please pay a close attention to the containment relationships, which impact the way models (instances of this metamodel) are serialized.

_**TODO**: update metamodel figure with the latest version_
![Metamodel] ()

# API usages & Models

CloudML provides 3 ways of accessing its API in order to instantiate models:

1. Programatically, as a library via [the Java API] (https://github.com/SINTEF-9012/cloudml/tree/master/facade)
2. From a [JSON file] (https://github.com/SINTEF-9012/cloudml/tree/master/codecs/json)
3. From an [Ecore/XMI file] (https://github.com/SINTEF-9012/cloudml/tree/master/codecs/xmi), which you can create in an Eclipse editor

_**TODO**: Make sure all the modules we refere to in these links have a proper README.MD. Make sure we provide some examples that can be made publicly available (with no key, etc)_

# CloudML engine

The enactment of CloudML models _i.e._ the actual deployment of services in the CloudML is realized by the CloudML engine. This engine can be accessed programatically via a Facade, or via a [Shell](https://github.com/SINTEF-9012/cloudml/tree/master/ui/shell).

_**TODO**: elaborate more_