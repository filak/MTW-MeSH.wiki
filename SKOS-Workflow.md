# Generating SKOS from MeSH RDF dataset

> Work in progress ... Feedback is kindly welcomed !

This workflow is intended to be run annualy when your MeSH translation is ready to be published.

Update the MeSH version year as applicable.

## Prerequisites

Download all the files from:

https://github.com/NLK-NML/MeSH-CZ-RDF/tree/main/meshcz/2026/SKOS/ and its sub directory **/sparql**

## Necessary adjustments

You MUST to use your own prefix - replace

     PREFIX meshcz: <http://mesh.medvik.cz/meshcz/>

with ie.

     PREFIX meshfr: <http://mesh.inserm.fr/link/>

Replace all ocurrences of **meshcz:** in all these downloaded files:

- [meshcz-skos-patch.ttl](https://github.com/NLK-NML/MeSH-CZ-RDF/blob/main/meshcz/2026/SKOS/meshcz-skos-patch.ttl)
- [mesh-base-to-skos.rq](https://github.com/NLK-NML/MeSH-CZ-RDF/blob/main/meshcz/2026/SKOS/sparql/mesh-base-to-skos.rq)
- [mesh-qual-to-skos.rq](https://github.com/NLK-NML/MeSH-CZ-RDF/blob/main/meshcz/2026/SKOS/sparql/mesh-qual-to-skos.rq)

Adjust the **meshcz-skos-patch.ttl** file - replace in all the top level categories

     skos:prefLabel "..."@cs ; 

with terms in your language - ie:

     skos:prefLabel "Organismes"@fr ; 

## Running the construct queries

> TBD...

