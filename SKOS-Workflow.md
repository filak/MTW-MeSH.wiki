# Publish a MeSH translation in SKOS

Use this workflow to publish a browsable vocabulary from a reviewed MeSH
translation. The output is a SKOS file in Turtle format. Keep the full MTW
backup for [recovery](Loading-MeSH-datasets#load-data-from-a-backup).

## Select the release

Complete the [publication review](Translation-and-approval-workflow#check-publication-readiness).
Record the MeSH year, target language and namespace. The
[2026 Czech SKOS example](https://github.com/NLK-NML/MeSH-CZ-RDF/tree/main/meshcz/2026/SKOS/)
provides export scripts, SPARQL queries and a patch file. Select the files for
your release and adapt the labels in `mesh-skos-patch.ttl` to your language.

## Create and check the vocabulary

1. Use the release's export scripts to generate the base vocabulary, qualifiers,
   remaining records and supplementary concept records. For direct access to
   TDB files, follow the [offline maintenance precautions](https://github.com/filak/MTW-MeSH/blob/master/docs/operations.md#before-maintenance).
2. Combine the query results and the patch into `mesh-skos.ttl`. Validate the
   Turtle file and check preferred labels, language tags and hierarchy links
   against representative records in the MTW app.
3. Keep the reviewed file with the release. Compress it as `mesh-skos.ttl.gz`
   for transfer if needed.

## Browse the result in Skosmos

Use the [MeSH-CZ-RDF Docker project](https://github.com/NLK-NML/MeSH-CZ-RDF-Docker/tree/main)
for the example deployment. Give the publication dataset its own triplestore
and text index. Match the named graph used for the import to the graph in
the [Skosmos vocabulary configuration](https://github.com/NLK-NML/MeSH-CZ-RDF-Docker/blob/master/skosmos/config/skosmos-mesh.ttl).

In [Skosmos](https://github.com/NatLibFi/Skosmos), search for a translated
preferred label and an alternative label. Follow broader and narrower links
and confirm that the displayed vocabulary matches the selected release.
