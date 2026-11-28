---
name: New Day
description: Add a dated Daily Updates entry confirming that the daily workflow ran.
intent: Keep site visitors informed that the daily update ran without duplicating or replacing existing updates.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: new-day" in:body'
permissions:
  contents: read
  copilot-requests: write
engine: copilot
strict: true
network:
  allowed: []
tools:
  edit:
steps:
  - name: Capture the run's UTC date
    run: |
      mkdir -p /tmp/gh-aw/agent
      date -u +%Y-%m-%d > /tmp/gh-aw/agent/run-utc-date.txt
safe-outputs:
  create-pull-request:
    title-prefix: "[new-day] "
    allowed-files:
      - index.html
    max: 1
---

# New Day

Add one Daily Updates entry to `index.html` confirming that this daily workflow
ran. Only edit `index.html`; never modify `styles.css` or any other repository
file.

## Determine the date and check for duplicates

Read the UTC date in `/tmp/gh-aw/agent/run-utc-date.txt`. This date was captured
before agent execution. Keep it fixed for the entire run, even across midnight;
do not use a local timezone, commit date, or hard-coded date. If the date file
or `index.html` is missing or unreadable, call `report_incomplete` and make no
change.

Read all of `index.html` and inspect every existing Daily Updates navigation
control and dialog before editing. Follow the existing date wording, such as
`1st of August`, with English ordinal suffixes (`11th`, `12th`, and `13th` are
exceptions to the last-digit rule). Follow the lowercase month/day ID pattern:
`august-1-dialog`, `august-1-question`, and `august-1-answer`.

If the UTC date is already represented by any Daily Updates entry, navigation
control, or dialog, call `noop` with a brief reason and leave the file unchanged.
This includes placeholders, completed FAQ updates, and partially present pairs.
Never replace or repair an existing entry. If date identity is ambiguous or the
new IDs would collide with any existing IDs, call `report_incomplete` without
editing instead of guessing or creating duplicates.

## Add the entry

Only when the date is absent:

1. Append exactly one `<li>` to the existing `.daily-updates-list`, preserving
   the order and content of all existing entries. Copy the existing button
   structure: `class="daily-update-trigger"`, `type="button"`,
   `aria-haspopup="dialog"`, `aria-controls` pointing to the new dialog ID,
   `data-dialog-trigger`, a span containing the formatted date, and the
   `&#8594;` arrow in an `aria-hidden="true"` span.
2. Add exactly one matching `<dialog class="daily-update-dialog">` alongside
   the existing dialogs, before the existing dialog-trigger script. Use the
   date-based dialog ID and set `aria-labelledby` and `aria-describedby` to
   the unique question and answer IDs inside that dialog.
3. Match `.daily-update-dialog-content` and `.daily-update-dialog-header`.
   Include the header wording `Daily Update / <formatted date>` and copy the
   existing `<form method="dialog">` close button, including its class, type,
   accessible label, title, and `&#10005;` icon.
4. Set the question `<h2>` to `Daily update status`. Set the answer `<p>` to
   `The daily update workflow ran for <formatted date> (UTC). No FAQ highlight
   has been added yet.` This is a status placeholder, not an FAQ.

Preserve every existing daily update exactly, including its date, content, IDs,
and navigation control. Preserve unrelated HTML, indentation, styling hooks,
and JavaScript. Escape HTML text correctly. Do not introduce CSS, scripts,
dependencies, or a new date format.

## Verify and propose

Check that only `index.html` changed, every existing update is preserved, and
the new date has exactly one navigation control and one dialog. Verify that
all new IDs are unique, the trigger's `aria-controls` resolves to its dialog,
and the dialog's ARIA references resolve to its question and answer. If these
checks fail, undo only your own edits and call `report_incomplete`.

If no changes are needed, call `noop`. Otherwise call the configured
`create-pull-request` safe output exactly once, with a title naming the UTC date
and a description summarizing the entry and accessibility/duplicate checks.
Do not push, create PRs through shell or API writes, or merge anything. The
activation guard waits while an earlier New Day PR is open to avoid repeated
proposals for the same unmerged date.
