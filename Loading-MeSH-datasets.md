# Before any data loading

Jena assembler config file <**MTW_HOME_DIR**>/instance/conf/mesh.ttl **MUST BE** set up properly ! 

**Jena 4**
https://github.com/filak/MTW-MeSH/blob/master/flask-app/instance/conf/mesh_Jena4.ttl

**Jena 5**
https://github.com/filak/MTW-MeSH/blob/master/flask-app/instance/conf/mesh_Jena5.ttl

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

Download the official MeSH RDF dataset **mesh.nt.gz** from https://nlmpubs.nlm.nih.gov/projects/mesh/rdf/

> Tip: You can use **curl** tool for the downloading

    curl --ssl-no-revoke -O https://nlmpubs.nlm.nih.gov/projects/mesh/rdf/mesh.nt.gz 
          
# Get the translation RDF dataset for your language

> If you have not translated MeSH before you can proceed to [Import](https://github.com/filak/MTW-MeSH/wiki/Loading-MeSH-datasets#import-the-rdf-datasets).

## Convert the official UMLS TSV file

Use the **trans_only_YYYY_extended.txt** and convert it with the **mesh-trx2nt** tool.

The file MUST have the following columns/items:

    DescriptorUI | ConceptUI | Language | TermType | String | TermUI | ScopeNote | Tree | Created | Relation | ParentCUI	

- the header row is optional
- the TermUI column is always empty
- the Relation and ParentCUI need to be present at rows with *Custom Concepts* (ConceptUI starts with **F...**) and TermType **PEP** only

Display help - open CMD and run:
    
     mesh-trx2nt -h

```
usage: mesh-trx2nt inputFile langcode meshxPrefix [options]

Extracting translation dataset from NLM UMLS text file [trans_only_2023_expanded.txt]

positional arguments:
  inputFile    NLM UMLS text file name (plain or gzipped)
  langcode     Language code
  meshxPrefix  MeSH Translation namespace prefix ie. http://my.mesh.com/id/

options:
  -h, --help   show this help message and exit
  --out OUT    Output file name prefix
```

**IMPORTANT**

The **langcode** parameter **MUST be the same** as the **TARGET_LANG** value in your **mtw.ini config file** ! 

The **meshxPrefix** parameter **MUST be the same** as the **TARGET_NS** value in your **mtw.ini config file** ! 

**Run the conversion** - open CMD and run (just an example):
    
     mesh-trx2nt trans_only_2023_extended.txt fr http://id.mesh.fr/ 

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
        
        tdb2_tdbloader --loc %FUSEKI_BASE%/databases/mesh mesh_complete.trig.gz mtw-trx_ ...
    
    or if you do not have a translation then just:
    
        tdb2_tdbloader --loc %FUSEKI_BASE%/databases/mesh mesh_complete.trig.gz

3. Create Fuseki search index
   
    Go to your <**FUSEKI_DATA_DIR**>

        cd %FUSEKI_BASE%
   
    Run the indexation - Jena v4:
    
        java -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=configuration/mesh.ttl

    Run the indexation - Jena v5+: 
    
        java --add-modules jdk.incubator.vector -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=configuration/mesh.ttl
    
4. [Start Fuseki server](https://github.com/filak/MTW-MeSH/wiki/Running-Fuseki-server) instance

# Load data from a backup

1. **Stop MTW services**

2. **Stop your Fuseki instance**

3. Go to your <**FUSEKI_DATA_DIR**> 
and make sure the <**mesh**> directories under datatabases and indexes dirs are empty !

Run the import: 

```
tdb2_tdbloader --loc %FUSEKI_BASE%/databases/mesh %FUSEKI_BASE%/backups/mesh_YYYY-MM-DD_....nq.gz
```

Create the search index - Jena v4 - run:

```
java -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=configuration/mesh.ttl
```

Create the search index - Jena v5+ - run: 

```    
java --add-modules jdk.incubator.vector -cp %FUSEKI_HOME%/fuseki-server.jar jena.textindexer --desc=configuration/mesh.ttl
```

4. Start your Fuseki instance

5. Start MTW services

Continue to [MeSH Annual Updates](https://github.com/filak/MTW-MeSH/wiki/MeSH-Annual-Updates)