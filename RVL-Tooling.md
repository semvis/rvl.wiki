## Projects Overview ##

* **org.purl.rvl.tooling.codegen.rdfreactor** (REQUIRED)
  * Code generator for creating RVL Java POJOs as wrappers for the RVL (RDFS/OWL classes)
* **org.purl.rvl.tooling.rvl-interpreter** (REQUIRED)
  * RVL interpreter 
* **org.purl.rvl.tooling.d3vis** (REQUIRED)
  * RVL generator for D3.js conform data
  * Examples and Tests for the basic RVL features
* **org.purl.rvl.vocabulary** (REQUIRED)
  * The RVL vocabulary itself as an RDFS/OWL ontology
  * The RVL schema in SPIN for constraint checking
* **org.purl.rvl.example**
  * Additional example files (data and mappings) based on real-life ontologies
* **org.purl.rvl.server** (Experimental)
  * Allows for sending RDFS/OWL data + RVL mappings and retrieve JSON data for D3. 
  * [API](API)
* **org.purl.rvl.tutorial** (OUTDATED)
  * A tutorial on RVL

_Additionally, you need to have VISO from ***https://github.com/viso-ontology/viso-ontology*** in the same folder as the projects above._


## Installation (WIP) ## (OUTDATED)

* check out (or fork and checkout) this repository ("rvl").
* check out the [VISO repository (version for RVL)](https://github.com/viso-ontology/viso-ontology)
* generate JAVA classes from RVL and VISO by running 
 * VISOapiGenerator and
 * RVLapiGenerator
* Maybe refresh your IDE to show the generated code
* On errors (e.g. _Collection instead of List parameter generated in RVL code_ )
 * make sure to update your maven repository in order to have the correct RDF-Generator (5.0.1 is out now on maven central, but use 4.8.3 for now, 5.0.1 creates slightly different code)
 * if this doesn't help remove "org/semweb4j" from your local maven repository (USER_HOME/".m2" directory) and try deleting the generated RVL code at "org.purl.rvl.java.gen.rvl" in the reactor-project.
 * make sure you are NOT using the Oracle Java 1.8 JDK, the velocity templating used by RDF-Generator seems to have trouble with this (concurrent modification exception). Use the JDK for 1.7 instead (http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html). Make sure maven is using the correct JAVA (JAVA_HOME needs to be set correctly for all maven calls, the best is to define it in $HOME/.mavenrc (not .m2/...!)
* Using JDK 1.6 errors like unsupported major minor version may occur --> make sure the run-configuration is using JDK 1.7. Maven-update-projects will set the project settings to the settings from the POM! JDK 1.6 may also generate the wrong list class (Imac, lion), though this seems to happen as well for JDK 1.7 sometimes. Manually fixing (see next step and regenerating the RVL code helps somehow)
* The generated code needs to be fixed manually at the moment (seems to be solved in latest version):
 * The generated class org.purl.rvl.java.gen.rvl.PropertyMapping must extend org.purl.rvl.java.gen.rvl.Mapping
* Save a "semvis.properties" file to the root of your file system (/semvis.properties) by copying "semvis.properties.template" from the "commons" projects and make it readable. The file may be empty.
* install the viso-ontology to your maven repository (run "mvn install" in the viso-ontology folder)
* Try running tests for generating visualisations from the example data
 * run all tests in the package org.purl.rvl.example.basic ("rvl-interpreter" project)
 * run additional tests in the package org.purl.rvl.example ("example" project)
<!--* The (last) generated graphic can be found in the "d3vis" project:
 * Open /gen/html/index.html (via a local webserver, see requirements below)-->
* Open the d3.js frontend via a webserver and open "web/example-html/single-page/index-rest.html"
  * for this you may simply add the "org.purl.rvl.tooling.d3vis/src/main/resources" folder to your webserver
  * opening the page directly from the file system won't work (due to access restrictions)
* If you want to look at he generated Abtract Visual Model (AVM), you should find it in the **interpreter project's** gen folder
* Temporary files are written to the default Java temporary directory (System property "java.io.tmpdir"), which usually should be "$TOMCAT_HOME/temp".

## Requirements ##
* Java 1.7
* Generated html-files must accessed from a local web server due to access restrictions to local files (e.g. in Firefox)



