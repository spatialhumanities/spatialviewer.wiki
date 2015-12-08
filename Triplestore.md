## Triplestore
The triplestore holds semantic data as triples. Like a simple sentence a triple consists of subject, predicate and object:  
`[CentralAisle] [belongsTo] [ChurchOberwesel].`

In the Spatial Viewer triples can be composed and saved in the Annotate Section of the Draw and Query Tab. To create triples a context related vocabulary with classes and predicates was integrated into the triplestore when the whole project was integrated in the Spatial Viewer. This chapter describes what rules the vocabulary has to follow for full support on the Spatial Viewer and how the triplestore of the Spatial Viewer can be manipulated.  

<a name="Vocabulary"/>
### Vocabulary
The following chapters show the structures of the vocabularies in the Spatial Viewer. You can create your own vocabulary (classes and predicates that can be used for annotation) by following the described structure. The triples for classes and predicates use the following namespaces:  
`1 @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .`  
`2 @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .`  
`3 @prefix skos: <http://www.w3.org/2004/02/skos/core#> .`  
`4 @prefix ls: <http://labeling.i3mainz.hs-mainz.de/vocab#> .`   
`5 @prefix sh: <http://ibr.spatialhumanities.de/vocab#> .`  
`6 @prefix sc: <http://ibr.spatialhumanities.de/test2/rest/> .`  
`7 @prefix voc: <http://www.i3mainz.hs-mainz.de/beta/vocabular#> .`  
How you can integrate your own vocabulary or extend an existing one is described in <a href="#SesameWorkbench">Sesame Workbench</a>

#### Classes
The structure of the vocabulary for classes is guided by "SKOS Simple Knowledge Organization System" (http://www.w3.org/2004/02/skos/). Here, a vocabulary always is a `skos:ConceptScheme` (l.9) and is assigned to a spatialcontext (l.10). Each class (Class1, Class2...) is a `skos:Concept`, is assigned to the vocabulary and - as a `skos:Concept` - also has preferred label (`skos:prefLabel`) (ll.12-26). The label will be displayed in the Spatial Viewer instead of the whole URI. To create subclasses (like SubClass1) the predicates `skos:broader` and `skos:narrower` are used (ll.27-28).  
Be sure to use `skos:ConceptScheme`, `skos:Concept`, `skos:inScheme`, `skos:prefLabel`, `rdf:type` and `sh:ConceptScheme` in your own vocabulary.

[[/images/classes_generic.png|width=200px]] 

`9 voc:Vocabulary rdf:type skos:ConceptScheme .`  
`10 sc:SpatialContext sh:hasConceptScheme voc:Vocabulary.`  
`11 `  
`12 voc:Class1 rdf:type skos:Concept .`  
`13 voc:Class1 skos:inScheme voc:Vocabulary .`  
`14 voc:Class1 skos:prefLabel "Class One"@en .`  
`15 `  
`16 voc:Class2 rdf:type skos:Concept .`  
`17 voc:Class2 skos:inScheme voc:Vocabulary .`  
`18 voc:Class2 skos:prefLabel "Class Two"@en .`  
`19 `  
`20 voc:Class3 rdf:type skos:Concept .`  
`21 voc:Class3 skos:inScheme voc:Vocabulary .`  
`22 voc:Class3 skos:prefLabel "Class Three"@en .`  
`23 `  
`24 voc:SubClass1 rdf:type skos:Concept .`  
`25 voc:SubClass1 skos:inScheme voc:Vocabulary .`  
`26 voc:SubClass1 skos:prefLabel "SubClass1"@en .`  
`27 voc:SubClass1 skos:broader voc:Class3 .`  
`28 voc:Class3 skos:narrower voc:SubClass One .`  

#### Predicates
SKOS doesn't have a structure for predicates (or properties, as it's called here) but we have made up a structure that looks like the one for classes. It uses Spatial Viewer specific vocabulary instead of SKOS vocabulary for integrating own vocabulary.  
The vocabulary is defined as a `ls:PropertyScheme` and can be the same as the one for classes (l.30). It has to be assigned to the Spatialcontext (l.31). Each property has to be defined as `rdf:Property` (l.33) and has to be assigned to the vocabulary (l.34). The properties should have a label that is used in the Spatial Viewer. The label is defined with `rdfs:label`.  
It is recommended to to also include the properties `rdf:type`, `skos:prefLabel` and `skos:note` for usage in the Spatial Viewer (ll.45-52). There's no need to define it as a `rdf:Property`, because it was done before in SKOS and RDF vocabulary.  
Be sure to use `ls:PropertyScheme`, `rdf:Property`, `rdf:type`, `rdfs:label` and `ls:inPropertyScheme` with the namespaces for full support in the Spatial Viewer.   

[[/images/properties_generic.png|width=200px]]  

`30 voc:Vocabulary rdf:type ls:PropertyScheme .`  
`31 sc:Spatialcontext sh:hasPropertyScheme voc:Vocabulary .`  
`32 `  
`33 voc:property1 rdf:type rdf:Property .`  
`34 voc:property1 ls:inPropertyScheme voc:Vocabulary .`  
`35 voc:property1 rdfs:label "property one"@en .`  
`36 `  
`37 voc:property2 rdf:type rdf:Property .`  
`38 voc:property2 ls:inPropertyScheme voc:Vocabulary .`  
`39 voc:property2 rdfs:label "property two"@en .`  
`40 `  
`41 voc:property3 rdf:type rdf:Property .`  
`42 voc:property3 ls:inPropertyScheme voc:Vocabulary .`  
`43 voc:property3 rdfs:label "property three"@en .`  
`44 `  
`45 rdf:type ls:inPropertyScheme voc:Vocabulary .`  
`46 rdf:type rdfs:label "a"@en .`  
`47 `  
`48 skos:prefLabel ls:inPropertyScheme voc:Vocabulary .`  
`49 skos:prefLabel rdfs:label "prefLabel"@en .`  
`50 `  
`51 skos:note ls:inPropertyScheme voc:Vocabulary .`  
`52 skos:note rdfs:label "note"@en .`  


<a name="SesameWorkbench"/>
### Sesame Workbench
***
**Please only work on the triplestore if you are really interested how these things work! Be extremeley careful and try to not blow things up. Do not delete anything unless you know exactly what you are doing!**  
***

To store the semantic data Spatial Viewer uses the Java Framework [Sesame](http://rdf4j.org/). It offers the Workbench where the triplestores can be managed. The Workbench for the Generic Viewer can be found on http://ibr.spatialhumanities.de/openrdf-workbench/repositories/NONE/repositories. The Spatial Viewer tells on its Menu Tab what repository it uses in this specific instance. To work with this repository in the following steps, choose it from the list. This tutorial will use the repository "beta" as this was created for beta tests and tutorials.
You now have many possibilities in the menu list on the left. For example you can Query the repository and see all the triples if you use the SPARQL query `SELECT * WHERE {?subject ?predicate ?object.}`.  

#### Integrating vocabulary
To integrate new vocabulary (also to extend an older one) you will need to write the vocabulary triples as described in <a href="#Vocabulary">Vocabulary</a> and save it as a Turtle file (*.ttl) for the upload.  
After you chose the right repository on the workbench, select Add from the menu bar on the left. Click the Browse button and choose your vocabulary file. Uncheck the box for "use base URI as context identifier" and choose Turtle as Data Format. Just a click on the Upload button and your vocabulary was integrated in the triplestore.  
To check if everything worked out reload the Spatial Viewer and e.g. try to create a new annotation.  

[[/images/screenshot_addVocabulary.PNG]]

It is also possible to copy and paste the triples in the box for RDF Content on the Add page of the Workbench. But it's recommended to use files, because the file name will be saved as the Context for the triples. This helps to keep track of the uploaded vocabularies.