# Welcome

***Medical Subject Headings*** (MeSH) is a controlled vocabulary (thesaurus) for biomedical fields produced by the *National Library of Medicine* ([NLM](https://www.nlm.nih.gov/mesh/), Bethesda, USA).

MTW stands for **Medical Subject Headings Translation Workflow** application.

The Czech versions of MeSH are published in RDF formats at https://github.com/NLK-NML/MeSH-CZ-RDF

# MTW app

NLM has deprecated its legacy *MeSH Translation Maintenance System* (MTMS) by the end of 2018 leaving the translating organizations virtually empty-handed. Fortunately NLM provides a [linked data](https://id.nlm.nih.gov/mesh/) representation of the MeSH vocabulary, so the open source application for supporting the MeSH translation has been developed for ***National Medical Library*** (**[NML](https://nlk.cz)**, Prague, Czech Republic). The MTW app has been used **in production since January 2019**.

The MTW app is also being used at ***French Biomedical Research Institute*** [Inserm](https://inserm.fr/en).

## Advantages of using RDF

* implementation of MeSH complex structures & relations without tables/schemas mapping
* SPARQL endpoints for data access
* ability to extend the official data model
([custom namespaces for the translations](https://github.com/filak/MTW-MeSH/wiki/RDF-MTW-Data-model))
* efficient handling of the annual data updates
* possibility to publish the translation as linked data

## Design goals

* web application with no proprietary software or components - open source stack
* no special hardware - app running even on a PC/laptop
* cross-platform (though developed on Windows)
* simple datasets management - updates, backups, migrations
* clean and intuitive interface - see some [screenshots](https://github.com/filak/MTW-MeSH/wiki/ScreenShots)

## Features

* MeSH tree browsing & filtering
* fulltext searching with *, ? and phrase "" and boolean support
* statistics & todo lists, clipboard
* compare & diff descriptor versions
* custom concepts support
* complete audit & changes approval
* [translation and approval workflow](Translation-and-approval-workflow)
* reporting & user management
* user roles based workflow: viewer, contributor, editor, manager, administrator
* duplicate terms checking & other data consistency checks
* exports to UMLS TSV, JSON, XML, MARC21 etc.

## Stack

Development of MTW has been possible thanks to other open source projects, notably:

* SPARQL server: Apache Jena Fuseki
* Web framework - Python: Flask & Jinja2 templates
* WSGI server - Python:   Waitress
* Frontend: Bootstrap & Bootswatch
* [Management database](https://github.com/filak/MTW-MeSH/blob/master/docs/database.md) for users and workflow history — SQLite (default), MSSQL or PostgreSQL

# Getting started

For editorial work, start with [Translation and approval workflow](Translation-and-approval-workflow).
Use [Loading MeSH datasets](Loading-MeSH-datasets) for dataset choices and
[MeSH Annual Updates](MeSH-Annual-Updates) for annual review.

Choose the installation guide for your deployment:

- [Install and run MTW on Windows](https://github.com/filak/MTW-MeSH/blob/master/docs/windows.md)
- [Docker installation and operations](https://github.com/filak/MTW-MeSH/blob/master/docs/docker.md)

## Upgrade or maintain an installation

To move a legacy installation to MTW 1.8.0, use the
[Windows](https://github.com/filak/MTW-MeSH/blob/master/docs/windows-legacy-upgrade.md) or
[Docker](https://github.com/filak/MTW-MeSH/blob/master/docs/docker-legacy-upgrade.md) upgrade guide.
Migrate a copy of the old database and keep the original for recovery.

For routine backups, recovery and validation, follow
[native maintenance](https://github.com/filak/MTW-MeSH/blob/master/docs/operations.md) or
[Docker operations](https://github.com/filak/MTW-MeSH/blob/master/docs/docker.md#back-up-and-restore-the-complete-installation).
The [management CLI reference](https://github.com/filak/MTW-MeSH/blob/master/docs/cli.md) lists commands and supported inputs.

## Publish a translation

Review the [RDF model](RDF-MTW-Data-model) to interpret translated terms
and custom concepts. Use the [SKOS workflow](SKOS-Workflow) to prepare a
vocabulary for browsing in Skosmos.

# Support

Please use the [Issues](https://github.com/filak/MTW-MeSH/issues).

# License

[MIT](https://github.com/filak/MTW-MeSH/blob/master/LICENSE)
