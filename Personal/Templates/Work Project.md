---
description: "Create a new work project page"
command: "New Work Project"
tags: meta/template/page
suggestedName: "Projects/"
forPrefix: "Projects/"
openIfExists: true
frontmatter: |
  tags: project, work
  state: planned
  created: ${date.today()}
  due:
---
## Outcome
<!-- One sentence: what does done look like? -->

## Context
<!-- Why this matters, background, links. -->

## Tasks
<!-- Put the first step here as: - [ ] First step #next #work -->
<!-- Remaining plan steps are plain - bullets, in order. -->
<!-- Blocked on someone: - [ ] Waiting on X for Y, check YYYY-MM-DD #waiting #work -->

## Log
- ${date.today()}: started

## Notes

## Retrospective
<!-- Fill in when completing, then move to Archive. -->
