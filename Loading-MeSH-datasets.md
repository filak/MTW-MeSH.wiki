# Loading MeSH datasets

Choose the inputs that match your task. An initial load starts a translation,
an annual update carries existing work into a new MeSH release, and a restore
recovers a previous installation.

| Task | Inputs | Procedure |
| --- | --- | --- |
| Start a new translation | English MeSH for the selected year | [Initial load](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#initial-load) |
| Start with existing translations | English MeSH and reviewed translation RDF | [Load English and translation data](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#load-english-and-translation-data) |
| Move to a new MeSH year | New English source and translations from the previous year | [MeSH Annual Updates](MeSH-Annual-Updates) |
| Recover an installation | Full RDF dump and matching management database and instance files | [Native restore](https://github.com/filak/MTW-MeSH/blob/master/docs/operations.md#restore-a-native-installation) or [Docker restore](https://github.com/filak/MTW-MeSH/blob/master/docs/docker.md#restore) |

For a complete container installation, follow the [Docker guide](https://github.com/filak/MTW-MeSH/blob/master/docs/docker.md#complete-installation).

## Get the official MeSH RDF dataset

Select the [NLM release](https://nlmpubs.nlm.nih.gov/projects/mesh/rdf/) for the
intended translation year. A generic filename such as `mesh.nt.gz` does not
identify the year. Check the release, source namespace and inactive records,
including when you use a [prepared dataset](https://github.com/NLK-NML/MeSH-CZ-RDF/tree/master/original/).
Keep the original files and record your selection.

Follow [English source preparation](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#2-prepare-the-english-source).
The management CLI accepts plain or gzip-compressed N-Triples and Turtle for
English and translation input. Check the [namespace and graph rules](https://github.com/filak/MTW-MeSH/blob/master/docs/cli.md#rdf-input-formats)
against the [MTW RDF model](RDF-MTW-Data-model).

## Review inactive records

A translation can still refer to a descriptor that NLM has deleted. Use the
[inactive-record procedure](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#3-prepare-optional-inactive-records)
that matches the release stage.

- **Before the release**, use the previous full RDF backup and the new
  `deleted_mh.txt` report to identify newly deleted descriptors and their linked
  concepts and terms. Check the supplement against the new source once available.
- **After the release**, confirm that the NLM endpoint and the downloaded RDF
  cover the same year. Filter the inactive records against the official release.

Check for missing historical records and conflicting labels or links. Keep the
official release's current records. With a separate translation file, an annual
update can load one reviewed English supplement separately. For other workflows,
[merge and validate the English source](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#4-merge-and-validate-the-source)
before loading.

## Get the translation RDF dataset for your language

For a first import from an extended UMLS TSV file, check the
[required columns](https://github.com/filak/MTW-MeSH/blob/master/src/tools/README.md#extended-umls-tsv-input)
and [convert the translation to RDF](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#5-prepare-optional-translation-input).
Verify the target language, namespace and sample terms. Conversion creates new
resource identifiers. For an existing installation, use its backup to preserve
the identifiers used by the translation team.

## Import the RDF datasets

Follow the selected procedure above to load the data and build the text index.
[Check the dataset](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#serve-and-check) by browsing the tree and
searching for known English terms and any imported translations.

## Load data from a backup

Use the full RDF dump (`fuseki.nq.gz` in a portable backup) to
[restore RDF](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#restore-rdf) into unused storage. N-Quads preserve
named graphs. The smaller `translation.nt.gz` contains only translation data
for an update. For complete recovery, restore the matching instance and
management database as well, then [validate the installation](https://github.com/filak/MTW-MeSH/blob/master/docs/operations.md#validate-before-enabling-writes).
