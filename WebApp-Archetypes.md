This repository was created to help resolve difficulties identified at [http://stackoverflow.com/questions/18122336/cannot-change-version-of-project-facet-dynamic-web-module-to-3-0](http://stackoverflow.com/questions/18122336/cannot-change-version-of-project-facet-dynamic-web-module-to-3-0)

The [maven-archetype-webapp] archetype does not specify a java version and provides a web.xml file for Servlet 2.3.  It is difficult to get both the java version and the web.xml version to newer levels within Eclipse.

***

The two projects in this repository should simplify the creation of new webapp projects in Eclipse.
* Use jee7-archetype-webapp when creating a JEE7 project on Servlet 3.1.
* Use jee8-archetype-webapp when creating a JEE8 project on Servlet 3.1.

An Eclipse error will still exist because no JEE dependency is specified.  The Eclipse error can be resolved in one of two ways:  
1. Within Properties...Targeted Runtimes, add a server which provides the necessary JEE libraries.  
2. Add an additional dependency to the pom.xml as shown below (for JEE7).  

`<dependency>`  
      `<groupId>javax</groupId>`  
      `<artifactId>javaee-api</artifactId>`  
      `<version>7.0</version>`  
`</dependency>`  

***
Usage:

* Add the desired archetype (jee7 or jee8) into your Eclipse workspace.
* Run maven install to create the archetype in the maven repository under ddeibert.maven-archetypes.
* The newly installed archetype can then be used when creating a new maven webapp project.
