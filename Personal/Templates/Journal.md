---
tags: meta/template
frontmatter: |
  tags: ${config.get("journal.tag")}
  type: journal
  date: ${date.today()}
  energy_level: 
  took_meds: false
  sleep_hrs: 
  sleep_quality: 
---
# ${date.today()}

## Focus
- 

## Schedule
- 

## Notes
-

## Due/Scheduled Tasks
${"$"}{query[[from t = index.tag "task" where not t.done and ((t.due and t.due <= os.date('%Y-%m-%d')) or (t.scheduled and t.scheduled <= os.date('%Y-%m-%d'))) order by t.due select templates.taskItemTagsDue(t)]]}

## New Tasks
-

## Log
- 
