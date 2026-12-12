# Before any data loading

Use [native RDF tasks](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md)
for the maintained load, restore, and update procedures. Use the
[standalone tool reference](https://github.com/filak/MTW-MeSH/blob/main/src/tools/README.md)
for tool arguments and input limitations.

Jena assembler config file <**MTW_HOME_DIR**>/instance/conf/mesh.ttl **MUST BE** set up properly ! 

**Jena 5**
https://github.com/filak/MTW-MeSH/blob/main/instance/conf/mesh_Jena5.ttl

Copy the file to <**MTW_HOME_DIR**>/instance/conf/ and rename it as **mesh.ttl**

Adjust the paths in **mesh.ttl** to your <**FUSEKI_DATA_DIR**>

> **Use forward slashes**

        tdb2:location  "c:/<FUSEKI_DATA_DIR>/databases/mesh" ;

        text:directory "c:/<FUSEKI_DATA_DIR>/indexes/mesh" ;

* Validate **mesh.ttl**

> No output = file is OK

      riot --validate mesh.ttl

* Copy the **mesh.ttl** file to:

    <**FUSEKI_DATA_DIR**>/configuration/

# Get the official MeSH RDF dataset

Choose the English source for the intended MeSH year. The official RDF files are
available from [NLM](https://nlmpubs.nlm.nih.gov/projects/mesh/rdf/).
Check the year and namespace of a generic `mesh.nt.gz` file before selecting it.

A [prepared complete source dataset](https://github.com/NLK-NML/MeSH-CZ-RDF/tree/main/original/)
can be another input choice. Review its year, namespace, and inactive-record
coverage before use. Record which source was selected.

## Step 1: Get the latest MeSH RDF

Match the source year to the intended translation period. Decide whether the
source identifiers will retain a year-specific namespace or use an unversioned
namespace. Preserve that choice consistently across the English data and any
supplements. See the [public RDF model](RDF-MTW-Data-model).

Use the repository's [English source preparation procedure](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md#2-prepare-the-english-source)
for file staging, an approved namespace conversion, and validation.

## Step 2: Create the inactive items RDF datasets

Inactive and newly deleted source records support review of historical
translations and references. Check the selected source's existing coverage
before deciding which additional records are needed.

Inactive records from the NLM endpoint and newly deleted records identified by an
annual change report serve different purposes. The latter can require source
records from the previous dataset. Review those records with the translating team.
Keep English source supplements separate from target-language translation RDF.

Use [inactive-record preparation](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md#3-prepare-optional-inactive-records)
for the download and extraction procedure and supported input formats.

## Step 3: Merge and gzip the RDF datasets

The accepted source should cover the chosen year and the required inactive
records with consistent source identifiers. Review the combined result before
using it for an initial load or an annual update.

Use [merge and validation](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md#4-merge-and-validate-the-source)
for the operational steps. The prepared source can be plain or gzip-compressed
N-Triples. Keep the original inputs and the record of preparation decisions.

# Get the translation RDF dataset for your language

For a new translation without existing target-language data, start with the
selected English source. For an existing MTW installation, retain its matching
translation data and resource identifiers when updating or recovering it.

## Convert the official UMLS TSV file

A supplied extended UMLS TSV translation is another possible starting point.
Its target language and target namespace must match the intended translation in
the MTW app. Conversion creates new resource identifiers; a complete dataset
backup remains the input for recovering an existing installation.

Use the [TSV column and tool reference](https://github.com/filak/MTW-MeSH/blob/main/src/tools/README.md#extended-umls-tsv-input)
and [translation preparation procedure](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md#5-prepare-optional-translation-input)
for the required format, conversion, and output checks.
Continue with the repository's [prepared-input handoff](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md#6-hand-off-the-prepared-inputs)
for the applicable loading or update procedure.

# Import the RDF datasets

0. **ALWAYS validate ALL the input files**

    Run the validation:

    > No output = dataset is OK
        
        riot --validate *.gz

1. Move the input files into a versioned <**IMPORT**> directory ie.  .../MeSH-data/2023/import/

2. Load the MeSH datatset(s) into Apache Jena

    **Stop Fuseki server instance (if running)**
    
    Go to your <**IMPORT**> directory
    
    Run the import:
        
        tdb2_tdbloader --loc %FUSEKI_BASE%/databases/mesh mesh.nt.gz mtw-trx_ ...
    
    or if you do not have the translation then just:
    
        tdb2_tdbloader --loc %FUSEKI_BASE%/databases/mesh mesh.nt.gz

3. Create Fuseki search index

    Run the indexation with Jena v5: 
    
        java --add-modules jdk.incubator.vector -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=%FUSEKI_BASE%/configuration/mesh.ttl
    
4. [Start and check Fuseki](https://github.com/filak/MTW-MeSH/blob/main/docs/rdf.md#serve-and-check).

# Load data from a backup

1. **Stop MTW services**

2. **Stop your Fuseki instance**

3. Go to your <**FUSEKI_DATA_DIR**> 
and make sure the <**mesh**> directories under datatabases and indexes dirs are empty !

Run the import: 

```
tdb2_tdbloader --loc %FUSEKI_BASE%/databases/mesh %FUSEKI_BASE%/backups/mesh_YYYY-MM-DD_....nq.gz
```

Create the search index - Jena v5 - run: 

```    
java --add-modules jdk.incubator.vector -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=configuration/mesh.ttl
```

4. Start your Fuseki instance

5. Start MTW services

Continue to [MeSH Annual Updates](https://github.com/filak/MTW-MeSH/wiki/MeSH-Annual-Updates)
