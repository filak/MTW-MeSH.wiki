# MeSH annual updates

Each year, replace the English MeSH release and carry forward the translation.
Keep the management database so the team can review earlier decisions and audit
history. Complete any required [application upgrade](https://github.com/filak/MTW-MeSH/blob/master/docs/operations.md#upgrade-an-installation)
before changing the MeSH year.

## Close the current year

1. [Review publication readiness](Translation-and-approval-workflow#check-publication-readiness).
   Resolve pending proposals, duplicate terms and unexpected locks.
2. Save the year's required exports, such as UMLS TSV, MARC and statistics.
   For a linked vocabulary, see the [SKOS workflow](SKOS-Workflow).
3. Review the [UMLS change reports](#umls-data-exports) and select the
   [new English source and inactive records](Loading-MeSH-datasets#review-inactive-records).
   Identify records that need an editorial decision.

## Carry translations forward

Follow the [native annual update](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#annual-update) or
[Docker annual update](https://github.com/filak/MTW-MeSH/blob/master/docs/docker.md#update-annual-rdf). Stop writers and
Fuseki for a consistent backup. Keep the complete backup and previous storage
for rollback. Use the portable backup's `translation.nt.gz` with the new English
release. If you have only a [full Fuseki backup](https://github.com/filak/MTW-MeSH/blob/master/docs/rdf.md#standalone-fuseki-update-from-a-full-backup),
the update can extract MTW translation predicates from its default graph.

Loading RDF and changing the MTW app's year are separate steps. The
[year update](https://github.com/filak/MTW-MeSH/blob/master/docs/cli.md#commands) records the year history and clears
derived caches. Keep the target language and namespace consistent.

## Check the new year before editing

1. Review `missing-source.tsv` with the team. Compare unexpected references with
   deleted descriptors, inactive records and custom concepts.
2. [Validate the installation](https://github.com/filak/MTW-MeSH/blob/master/docs/operations.md#validate-before-enabling-writes).
   Confirm the year, language and translation coverage. Check tree browsing,
   search in both languages, audit history and sample exports.
3. Once the dataset and year are confirmed, ask a manager or administrator to
   reset the initial statistics in **Manage**. Use this baseline to track progress.

## UMLS Data exports

Compare the NLM change reports with the translation before the update. A shared
workbook helps reviewers record decisions and divide the work. Create one sheet
per report in a workbook such as `MeSH_UMLS_YYYY`. The examples below include
columns for links, translations and review notes.

- deleted_mh.txt => **MH_Deleted** list
- new_mh.txt => **MH_New** list

      DescriptorUI;ConceptUI;Language;Term Type;String;TermUI;ScopeNote;Tree;Change Type;Browser;MTW;TrxTerm;TrxNotes;TrxScopeNote

- conceptUI_diff.txt => **Concepts_Changes** - after adding [Fx columns](#functions-fx-for-additional-columns) select values for **TermType** filter: **MH, PEP, ET**

      DescriptorUI;ConceptUI;Language;Term Type;String;ScopeNote;Change Type;Browser;MTW;TrxTerm;TrxNotes

- changed_marked.txt => **MH_Changed** list - after adding [Fx columns](#functions-fx-for-additional-columns) select values for **ChangeType** filter: **UPDATED_MH, UPDATED_MH/UPDATED_ScopeNote, UPDATED_ScopeNote, DELETED_ROW, NEW_ROW**

      DescriptorUI;ConceptUI;Language;Term Type;String;TermUI;ScopeNote;Tree;Change Type;Browser;MTW;TrxTerm;TrxNotes

- ScopeNote_changes.txt => remove empty rows => **ScopeNotes_Changed** list

      DescriptorUI;ConceptUI;Language;Term Type;String;TermUI;ScopeNote;Tree;Change Type;Browser;MTW;TrxScopeNote;TrxNotes

### Functions (Fx) for additional columns

Enable column filters. Replace the sample MTW host and path with your installation’s public URL. The formulas use the descriptor identifier in column A.

- Browser

      =HYPERLINK(CONCAT("https://meshb-prev.nlm.nih.gov/record/ui?ui=",A2),"view")

- MTW

      =HYPERLINK(CONCAT("https://YOUR-MTW-INSTANCE-HOST/mtw/search/dui:",A2),"mtw")

## Translation strategy

You can use the following strategy to prioritize the work on the translation (in combination with the [MTW Dashboard](https://raw.githubusercontent.com/filak/MTW-MeSH/master/docs/screenshots/mtw-man-intro.webp)):

1. MH_New - Term Type MH - translate main heading term (and scope note if applicable)
2. MH_New - Term Type PEP - translate terms
3. MH_Changed - Term Type MH - revise main heading term (and scope note if applicable)
4. MH_Changed - Term Type PEP - revise terms
5. MH_New - Term Type ET - translate terms
6. MH_Changed - Term Type ET - revise terms
