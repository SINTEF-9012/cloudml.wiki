Welcome to the cloudml wiki!

# API & Metamodel

Before you start with CloudML, please have a look at the CloudML metamodel. It is the main API to use when interacting with CloudML. In particular, please pay a close attention to the containment relationships, which impact the way models (instances of this metamodel) are serialized.

_**TODO**: update metamodel figure with the latest version_
![Metamodel] ()

# API usages & Models

CloudML provides 3 ways of accessing its API in order to instantiate models:

1. Programatically, via [the Java API] (https://github.com/SINTEF-9012/cloudml/tree/master/model/src/main/java/org/cloudml/core)
2. From a [JSON file] (https://github.com/SINTEF-9012/cloudml/wiki/JSON-example)
3. From an [Ecore/XMI file] (https://github.com/SINTEF-9012/cloudml/blob/master/codecs/xmi/src/test/resources/SimpleDome.json.xmi), in an [Eclipse editor] (https://raw.github.com/SINTEF-9012/cloudml/master/ui/eclipse/editor.png)

_**TODO**: links are not working (refering the the private repository. Make sure we provide some examples that can be made publicly available (with no key, etc)_

# CloudML engine

The enactment of CloudML models _i.e._ the actual deployment of services in the CloudML is realized by the CloudML engine. This engine can be accessed programatically via a Facade, or via a [Shell](https://github.com/SINTEF-9012/cloudml/wiki/Cloudml-shell).

_**TODO**: elaborate more_