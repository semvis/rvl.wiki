- needs to be configured to run at localhost/semvis at the moment
- test by calling http://localhost/semvis/projects in a browser, this should return a list of projects from the example project library

### Temporary files ###
Temporary files are currently required to store the edited data and mapping definitions. They are stored using the `java.io.tmpdir` directory. See test ProjectsResource#saveToTempFile. This should work in Tomcat as well as using the embedded Grizzly server.