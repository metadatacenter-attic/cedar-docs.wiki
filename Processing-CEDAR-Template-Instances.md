Since CEDAR templates are defined using JSON Schema we can use code-generation tools to produce readers and writers for those instances.
This approach can obviate the need to directly process CEDAR metadata instances at the JSON level.

[jsonschema2pojo](https://github.com/joelittlejohn/jsonschema2pojo/wiki) is one of most popular JSON Schema-based code generation tools for Java. It produces Java classes from JSON Schema documents that can be used to read and write instances conforming to that schema. 

### Reading CEDAR Instances

An example project that shows how this library can be used to read CEDAR template instances can be found [here](https://github.com/metadatacenter/cedar-archetype-instance-reader).

### Writing CEDAR Instances

 A project that shows the analogous process for writing CEDAR templates instances can be found [here](https://github.com/metadatacenter/cedar-archetype-instance-writer). 

Equivalent code generation tools can be used in languages other than Java.