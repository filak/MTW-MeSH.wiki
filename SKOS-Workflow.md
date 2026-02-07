# Generating SKOS from MeSH RDF dataset

> Work in progress ... Feedback is kindly welcomed !

This workflow is intended to be run annualy when your MeSH translation is ready to be published.

Update the MeSH version year as applicable.

## Prerequisites

Download all the files from:

https://github.com/NLK-NML/MeSH-CZ-RDF/tree/main/meshcz/2026/SKOS/ and its sub directory **/sparql**

**Necessary adjustments**

You MUST to use your own prefix - replace

     PREFIX meshcz: <http://mesh.medvik.cz/meshcz/>

with ie.

     PREFIX meshfr: <http://mesh.inserm.fr/link/>

Replace all ocurrences of **meshcz:** in all these downloaded files:

- [mesh-skos-patch.ttl](https://github.com/NLK-NML/MeSH-CZ-RDF/blob/main/meshcz/2026/SKOS/mesh-skos-patch.ttl)
- [mesh-base-to-skos.rq](https://github.com/NLK-NML/MeSH-CZ-RDF/blob/main/meshcz/2026/SKOS/sparql/mesh-base-to-skos.rq)
- [mesh-qual-to-skos.rq](https://github.com/NLK-NML/MeSH-CZ-RDF/blob/main/meshcz/2026/SKOS/sparql/mesh-qual-to-skos.rq)

Update the **mesh-skos-patch.ttl** file - replace in all the top level categories

     skos:prefLabel "..."@cs ; 

with terms in your language - ie:

     skos:prefLabel "Organismes"@fr ; 

Update this in mesh-base-skos.ttl to your external MeSH link or remove this completely:

     BIND(IRI(CONCAT("https://www.medvik.cz/link/", ?id)) AS ?exactMatch)

## Creating the dataset

Copy all 5 files into your \<FUSEKI_DATA_DIR\> (FUSEKI_BASE) directory.

Stop your Fuseki instance.

Run these 4 queries from commandline/terminal:

```
tdb2_tdbquery --loc=databases/mesh --query=mesh-base-to-skos.rq --time > mesh-skos-base.ttl
```
```
tdb2_tdbquery --loc=databases/mesh --query=mesh-qual-to-skos.rq --time > mesh-skos-qual.ttl
```
```
tdb2_tdbquery --loc=databases/mesh --query=mesh-rest-to-skos.rq --time > mesh-skos-rest.ttl
```
```
tdb2_tdbquery --loc=databases/mesh --query=mesh-scr-to-skos.rq --time > mesh-skos-scr.ttl
```

Combine the results + mesh-skos-patch.ttl into one TURTLE **mesh-skos.ttl** file: 
```
riot --out=TTL mesh-skos-patch.ttl mesh-skos-base.ttl mesh-skos-qual.ttl mesh-skos-rest.ttl mesh-skos-scr.ttl > mesh-skos.ttl
```

Gzip the **mesh-skos.ttl** file and copy it into your <IMPORT> (**_imports**) directory.

## Loading the dataset

Download the **skosmos.ttl* Jena config file:

https://github.com/NLK-NML/MeSH-CZ-RDF-Docker/blob/main/fuseki/config/skosmos.ttl

- update the tdb2:location and text:directory **to match your Fuseki data directory path** (same path as in your mesh.ttl)
- copy the config file into the Fuseki **configuration** directory

Go to your <IMPORT> directory and run the import into the **skosmos** database:

You MUST use the **--graph** parameter - set it according to your mesh<lang>: prefix
```
tdb2_tdbloader --loc %FUSEKI_BASE%/databases/skosmos --graph=http://mesh.inserm.fr/ mesh-skos.ttl.gz
```

Go to your \<FUSEKI_DATA_DIR\> (FUSEKI_BASE) directory.

Run the indexation - Jena v5:
```
java --add-modules jdk.incubator.vector -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=%FUSEKI_BASE%/configuration/skosmos.ttl
```

**Start the Fuseki instance.**

The **skosmos** dataset should be visible in the Fuseki Admin GUI - http://localhost:3030/#/

## Running Skosmos

> Requires Docker or Docker Desktop installed and running.

Clone this repo https://github.com/NLK-NML/MeSH-CZ-RDF-Docker/tree/main

You can update the [skosmos-mesh.ttl](https://github.com/NLK-NML/MeSH-CZ-RDF-Docker/blob/main/skosmos/config/skosmos-mesh.ttl) config file as you need.

Build the image:

     docker-compose -f docker-skosmos.yaml up --build

Run the container:

     docker-compose -f docker-skosmos.yaml up

Enjoy Skosmos at:  http://localhost:8080










