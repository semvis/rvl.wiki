* RVL Java Code Generator
* RVL Interpreter

Installation (WIP, this docu may not yet be complete)
============

* check out (or fork and checkout) this repository ("rvl").
* check out the [VISO repository](https://github.com/viso-ontology/viso-ontology)
* generate JAVA classes from RVL and VISO by running 
 * VISOapiGenerator and
 * RVLapiGenerator
* Maybe refresh your IDE to show the generated code
* On errors make sure to update your maven repository in order to have the latest RDF-Generator (Collection instead of List parameter generated for one method in old version)
* Configure an "ogvic.properties" file by copying "ogvic.properties.template"
 * Store the properties file to BOTH, the rvl-interpreter and the example projects
* Try running tests for generating visualisations from the example data
 * run all tests in the package org.purl.rvl.example.basic ("rvl-interpreter" project)
 * run additional tests in the package org.purl.rvl.example ("example" project)
  * ATTENTION (WIP): not all tests here may be usable. The use case folder is not yet published at GitHub.
* The (last) generated graphic can be found in the "d3vis" project:
 * Open /gen/html/index.html (via a local webserver, see requirements below)

Requirements
============
* Java 1.6
* Generated html-files must accessed from a local web server due to access restrictions to local files (e.g. in Firefox)



