Before making changes to the source code please read [|Building Intake24]] and [[setting_up_eclipse|Setting up the Eclipse IDE for Intake24]] for instructions on how to build Intake24 from source code and how to set up an IDE to edit and test source code changes.


# Source code overview


Intake24 uses the following technologies that you need to be familiar with in order to understand and modify the source code:

==Java language==

Most of the Intake24 code is written in Java. This includes both the server-side code running in a Java Servlet container, and client-side code that is compiled to JavaScript using GWT. Good understanding of Java is required to modify Intake24.

==Java Servlets==

Intake24 is deployed as a standard Java web application running inside a [[http://en.wikipedia.org/wiki/Web_container|Servlet container]].

[[http://www.gwtproject.org/|Google Web Toolkit]]

The core of GWT is a Java-to-JavaScript compiler. GWT is used for all Intake24 client-side code that runs in the browser, and to handle most of the communication between client and server via [[http://www.gwtproject.org/doc/latest/tutorial/RPC.html|GWT RPC]].

[[http://scala-lang.org|Scala language]]

Scala is a modern OOP/functional hybrid language. Some of the back-end code in Intake24 is written in Scala. Unless you need to make changes to the way Intake24 handles food search requests you won't need to work with Scala code.

===== Source code directory structure =====

==AdminScripts==
  
Database initialisation and maintenance scripts for MongoDB. (JavaScript)

==DataStore==

Abstract interface definition for communication between Intake24 and a database, and the default MongoDB implementation. Alternative database back-ends can be added by implementing the DataStore interface. (Java, GWT)

==FoodDBTool==

GUI tool for editing the food database. (Scala)

==ImageChooser==

GWT widget that implements the [[as_served|"As served"]] user interface element. (Java, GWT)

==InfiAuto==

Data structures for approximate string matching. See [[http://www.infiauto.com/|infiauto.com]]. (Java)

==Webapp==

Main Intake24 web application. Contains both the client-side UI code and the server-side code. (Java)

==DataStoreTools==

Auxiliary database management scripts. (Java)

==FoodDefinition==

Food database data structures and related parsers. (Scala)

==ImageCompiler==

[[image_compiler|Image compiler tool]]. (Java)

==PhraseSearch==

Data structures and algorithms for indexing and searching short phrases, such as food descriptions. See [[food_lookup|Food lookup system]]. (Scala)

==gwt-slider-bar==

GWT widget used for [[sliding_scale|"Sliding scale"]]. (Java, GWT)

==ClientShared==

Data structures used in client-side code. (Java, GWT)

==FoodLookupService==

Implementation of food search service based on FoodDef and PhraseSearch (Scala)

==ImageMap==

GWT widget used for [[guide_image|"Guide image" portion size estimation method]].

==SlidingScale==

GWT widget used for [[sliding_scale|"Sliding scale" portion size estimation method]].