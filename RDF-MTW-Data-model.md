# MTW translation RDF model

This page describes the public translation model. Use
[Translation and approval workflow](Translation-and-approval-workflow) for the
editorial process. Use [native RDF tasks](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#prerequisites)
for installation and assembler setup.

## MTW Namespaces

PREFIX **text:** \<http\://jena.apache.org/text#>
- required by [Jena Full Text search](https://jena.apache.org/documentation/query/text-query.html)

PREFIX **meshx:** \<configurable for each target language>
- identifiers used for Terms & custom Concepts URIs
- values can be either MESH DUI/CUI/TermID or UUID v4 (random)
- MeSH-CZ uses: \<http\://mesh.medvik.cz/link/>

PREFIX **mesht:** \<http\://www.medvik.cz/schema/mesh/vocab/#>

Keep the source MeSH namespace separate from the target resource namespace.
When the management CLI loads new English data, it converts versioned NLM
MeSH prefixes such as `http://id.nlm.nih.gov/mesh/2026/` to
`http://id.nlm.nih.gov/mesh/`. A full RDF restore preserves the original
namespaces. Check the [RDF input rules](https://github.com/filak/MTW-MeSH/blob/master/docs/cli.md#rdf-input-formats)
and keep existing target identifiers when carrying translations forward.

## Predicates

Language tag is used for non-english literal values ie. @cs

> \* Denotes custom predicates - otherwise a property has the same definition and usage as the [official meshv:predicates](https://hhs.github.io/meshrdf/predicates)

**mesht:active** - Custom Concept/Terms property
- present only when Concept/Term has been deleted - always: false

**mesht:annotation** - Descriptor property

**mesht:concept** - Descriptor property

**mesht:considerAlso** - Descriptor property

**mesht:dateCreated** - Term property

**mesht:dateUpdated** - Term property

**mesht:dateDeleted** - Custom Concept property when deleted

**mesht:historyNote** - Descriptor property

**mesht:identifier** - Term property
- kept for the archiving purpose (retained from the original MESH XML dataset)
- not used with newly translated terms as this identifier is optional in UMLS TSV spec
- might be generated in future if required - #TBD

**mesht:lexicalTag** - Term property

*_mesht:lockedBy_ - Descriptor property
- identifies the user who reserved the descriptor for work

**mesht:narrowerConcept** - Concept property

**mesht:broaderConcept** - Concept property
- links the descriptor's preferred source concept to a broader custom concept

*_mesht:notTranslatable_ - Concept property
- if exists/true a MTW user stated the concept is not translatable

**mesht:prefLabel** - Term property

**mesht:preferredTerm** - Concept property

**mesht:relatedConcept** - Concept property

**mesht:scopeNote** - Concept property

**mesht:onlineNote**, **mesht:publicMeSHNote** - Descriptor note properties
- availability of note fields depends on the workflow configuration

**mesht:term** - Concept property

**mesht:sourceNote** - Concept property
- information sources used for the translation

*_mesht:translatorsNote_ - Concept/Descriptor property
- custom translators non-public/internal note

## SPARQL examples

You can use the [SPARQL examples](https://github.com/filak/MTW-MeSH/blob/master/docs/sparql/README.md) to inspect a descriptor,
check translation coverage or find duplicate labels. Substitute your identifiers,
language tags and namespaces. Use the MTW app's managed exports for publication.

## Simplified RDF examples

These examples use the Czech target namespace. Use the namespace and language
of the selected translation. The examples show selected triples, not complete
records. UUID values are examples, not identifiers to reuse for new records.

### Translated preferred term

```turtle
@prefix mesh: <http://id.nlm.nih.gov/mesh/> .
@prefix meshx: <http://mesh.medvik.cz/link/> .
@prefix mesht: <http://www.medvik.cz/schema/mesh/vocab/#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

mesh:M0025841 mesht:preferredTerm meshx:cze0019091 .
meshx:cze0019091
    mesht:prefLabel "rotátorová manžeta"@cs ;
    mesht:dateCreated "2006-03-22"^^xsd:date ;
    mesht:identifier "cze0019091" .
```

### Term created in MTW

```turtle
@prefix mesh: <http://id.nlm.nih.gov/mesh/> .
@prefix meshx: <http://mesh.medvik.cz/link/> .
@prefix mesht: <http://www.medvik.cz/schema/mesh/vocab/#> .

mesh:M000611436
    mesht:preferredTerm meshx:3e0d87cf-fe1f-4909-ad4d-905eeaa1c3ae ;
    mesht:scopeNote "Pouzdro tvořené šlachami svalů."@cs .
meshx:3e0d87cf-fe1f-4909-ad4d-905eeaa1c3ae
    mesht:prefLabel "musculus teres minor"@cs .
```

### Custom concept

```turtle
@prefix mesh: <http://id.nlm.nih.gov/mesh/> .
@prefix meshx: <http://mesh.medvik.cz/link/> .
@prefix mesht: <http://www.medvik.cz/schema/mesh/vocab/#> .

mesh:D018153 mesht:concept meshx:4ffb2f83-16fe-4e6e-88d1-58aaa32306fd .
mesh:M0027363 mesht:narrowerConcept meshx:4ffb2f83-16fe-4e6e-88d1-58aaa32306fd .
meshx:4ffb2f83-16fe-4e6e-88d1-58aaa32306fd
    mesht:identifier "F20210002" ;
    mesht:scopeNote "Krátká forma názvu České republiky."@cs ;
    mesht:scopeNote "Short form name of the Czech Republic."@en ;
    mesht:translatorsNote "Editorial justification for this custom concept."@en ;
    mesht:preferredTerm meshx:5e1bb9ea-68ca-4848-b1af-bd5d4ca3eabf ;
    mesht:term meshx:55792212-383e-47da-b0dd-5655543ae476 .
meshx:5e1bb9ea-68ca-4848-b1af-bd5d4ca3eabf mesht:prefLabel "Česko"@cs .
meshx:55792212-383e-47da-b0dd-5655543ae476 mesht:prefLabel "Czechia"@en .
```
