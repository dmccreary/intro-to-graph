# Zensical Migration TODO

Gaps found while migrating this repo to build with Zensical (see
`zensical-test`'s `docs/conversion-plan.md` and `docs/fleet-rollout-status.md`
for the full runbook). These are genuine pre-existing content gaps, left
undone rather than fabricated. This file is excluded from the built site via
`exclude_docs:` in `mkdocs.yml`.

## Missing chapter 13 quiz

`docs/chapters/13-graph-rule-engines/index.md` ("Why Graph Databases Can Use
Much Less Power Than Distributed Rule Engines") has no `quiz.md`, unlike every
other chapter. `docs/learning-graph/chapter-metrics.md` already shows this
chapter's Quiz column as `0`. The `mkdocs.yml` nav entry for this chapter
only has a "Content" sub-item, not a "Quiz" one, to avoid linking to a file
that doesn't exist.

## Missing "Prerequisites" section in course-description.md

`docs/faq.md` links to `course-description.md#prerequisites` three times
(lines with "Course Description" in the **See:** line), but
`docs/course-description.md` has no heading that would produce a
`#prerequisites` anchor. Both `mkdocs build --strict` (INFO level) and
`zensical build -s` (WARNING level) flag this. A "Prerequisites" section was
apparently planned but never written.

## Missing AML/Fraud diagram in chapter 11

`docs/learning-graph/diagram-details.md` and `docs/learning-graph/diagram-table.md`
both catalog a "Financial Network Graph Model for AML/Fraud Detection" diagram
and link to `../chapters/11-financial-healthcare-regulatory/index.md#diagram-financial-network-graph-model-for-aml-fraud-detection`.
Chapter 11 discusses AML and fraud detection extensively in prose, but never
actually has a `#### Diagram: Financial Network Graph Model for AML/Fraud
Detection` heading, so the anchor doesn't exist. The diagram was cataloged
but never added to the chapter content.

## Build status

Because of the three gaps above, `zensical build --clean -s` (strict) reports
5 "anchor does not exist" warnings and does not pass clean. `mkdocs build
--strict` passes clean (MkDocs treats these specific cases as INFO, not
WARNING). Non-strict builds on both tools are unaffected (81/81 page parity).
These are pre-existing, unrelated to the Zensical migration itself.
