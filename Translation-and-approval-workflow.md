# Translation and approval workflow

This page describes the editorial workflow in the MTW app.
Use the [visual tour](ScreenShots) to identify the main screens.
Use the [public RDF model](RDF-MTW-Data-model) for translation data meanings.

## Roles

| Role | Workflow responsibility |
| --- | --- |
| Viewer | Browse and inspect MeSH records. |
| Contributor | Translate and propose changes. Review the contributor's own approval records. |
| Editor | Translate and review proposals. Approve or reject changes. |
| Manager | Coordinate review, manage users, and run management statistics and exports. Can also approve or reject proposals. |
| Administrator | Configure users and manage the installation. Can also resolve proposals. Use normal editorial accounts for routine translation. |

The installation's workflow configuration controls the available roles and note
fields. Disabled and locked accounts cannot use the normal authenticated workflow.
Technical service accounts and editorial roles serve different purposes.

## Select and reserve work

Find descriptors through tree browsing, search, reports, or the clipboard.
Check the source concept, preferred term, existing target-language terms, notes,
and recent audit history before editing.

Use descriptor locking to show that a translator is working on a record.
Check the lock owner. Coordinate with that person before changing the same record.
Release your lock when work is complete. A descriptor lock is distinct from the
installation's maintenance lock, which blocks writes during operational work.

## Translate and propose

Translate preferred terms, entry terms, and applicable notes in the configured
target language. Retain the intended concept meaning. Use source notes to record
translation evidence. Use the translator's internal note for editorial context.

Create a custom concept only when the required meaning is absent from the source
structure. Review its relationship to the existing concept and explain the choice.
Check for an existing custom concept before creating another one.

When adding a custom concept, select **Narrower**, **Broader**, or **Related** under
**Concept relationship**. Editors, managers, and administrators can change this
relationship in the custom concept editor.

Choose the proposal option when a change requires review. Proposed changes are
recorded as pending. Some authorized changes can be recorded directly as updated,
deleted, or purged instead. Check the audit record after saving.
Do not assume that pending changes are isolated from the working RDF dataset.
Publication readiness requires review of pending work.

## Review and resolve

Editors, managers, and administrators can resolve proposals. Contributors can
inspect their own approval records. Use the approval screen's event, user, status,
and year filters to find work that needs review.

Review the source meaning, target wording, relationships, notes, and audit details.
Check duplicate terms, preferred term coverage, language tags, and any effects on
custom concepts. Coordinate uncertain decisions with the translator.

Approve an acceptable proposal. Reject an unacceptable proposal and record the
reason. Check the resulting record and audit status.
Rejection can restore previous data for supported events. If restoration fails,
the proposal stays unresolved. Review the displayed error and source record before
retrying. Do not mark the review complete while restoration is unresolved.

## Check publication readiness

Resolve pending changes and unexpected locks. Review duplicate terms, missing
preferred terms, notes, custom concepts, statistics, and representative exports.
Check whether rejected work needs a corrected proposal.
Have the responsible editor confirm that the selected year and language are ready
for publication.

Use [MeSH Annual Updates](MeSH-Annual-Updates) for annual change review and
[SKOS Workflow](SKOS-Workflow) for publication in SKOS.
For an annual release, save the approved exports before the year changes.
After the update, [check the new year](MeSH-Annual-Updates#check-the-new-year-before-editing)
with the operator. Compare missing references with the change reports before
the team resumes editing.
