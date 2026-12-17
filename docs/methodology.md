# Methodology and Validation

## Decision this demo supports

Review workload and dependency risk for specialists across weeks.

## Walkthrough

Select a specialist or week and inspect the workload evidence behind a flag.

Check the summary against an underlying row or detailed panel before interpreting it. For a scenario control, change one assumption at a time so the effect is traceable.

## Data and limits

The website describes this as an illustrative demo. This release packages the already served browser implementation and its sample fixtures, not an internal workbook, native build, or production dataset. Flags identify where to investigate; they do not establish individual performance.

## Technical notes

Start a local static server as shown in the README. The entry point is index.html, with no back-end service in this release. The site may request Google Fonts; it does not include the portfolio analytics script or collect portfolio GA events. Browser storage, where used by the demo, is local to the browser.
