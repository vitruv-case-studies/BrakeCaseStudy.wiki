# Case Studies
1. %"Version 1": Meta-models: CAD, Brake Specification ([WikiPage](../Version-1))
2. %"Version 2": Meta-models: CAD, Brake Specification,SimuLink ([WikiPage](../Version-2))
3. %"Version 3": Meta-models: CAD, Brake Specification, SimuLink, AutoSAR ([WikiPage](../Version-3))
4. Tbd.


# Documentation

> ⚠️ **Note:** Only update the Wiki in the GitLab project

> ⚠️ **Note:** If you updated the Wiki in the GitLab, run the following [script](https://github.com/FabianEger/GitlabToGithubWikiMirroring)


## How to document Meta-models?

### Documentation Template
#### Description
 Describe the most important information about the meta model element and what it model.
#### Attributes
 Describe the attributes of the element, as well as references

#### Constraints
Further constraints not modeled in the meta-model, which are important for later consistency specification


### Where to document? 
Using these mechanisms, results in EAnnotations being generated automatically, when the metamodel source code is generated. Therefore, the documentation is consistent in metamodels AND the code.

1. Directly document the models in the XMI file.
2. Using the graphical editor Eclipse editor for meta-models
   ![documentation_ecore_graphical](/uploads/28cd52641b5e47c093122a21854045e9/documentation_ecore_graphical.png)
3. Using the Eclipse tree editor
   ![image](uploads/aaadf6bc2b45038065e70d5abef91b16/image.png)
   ![image](uploads/318133ea125d740912cb62b38c195094/image.png)

### How to generate the README for the documented ecore file.

Use the following [script](https://github.com/FabianEger/EcoreFileDocu2MarkdownDocu)

## How to document Semantic Overlap in Natural Language

| Metamodel1 Artefact + Referenz| Metamodel2 Artefact + Referenz| Description |
| ------ | ------ | ------ |
| UML.class | Java.class  | A java class represents the implementation of the UML class       |  

For reference also check [here](../Semantic-Overlaps-Brake-System-CAD)


## How to document the Reactions

TODO

## Building a new Version

TODO
