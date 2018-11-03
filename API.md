### RVL-Server ###

* list projects:
 * /semvis/projects/latest
 * show specific project: /semvis/projects/{project-id}

* get JSON data for D3
 * latest generated: /semvis/projects/latest
 * run project and get the generated JSON: /semvis/projects/run/{project-id}

---

* POST
 * projects/run
 * Accept: application/json,*/*
 * Content-Type: multipart/form-data;

* GET
 * projects/mappingfile/{id}
 * Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
 * Content-Type: multipart/form-data;

* GET
 * projects/datamodel/{id}
 * Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
 * Content-Type: multipart/form-data;

---

### Examples ###

* GET
 * projects/example/data
 * projects/example/mappings

### Tests ###

* GET
 * projects/run/temp-test

