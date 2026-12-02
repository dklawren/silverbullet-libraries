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
${"$"}{OpenTodo.getTasksWidget({ due = "today" })}

## New Tasks
-

## Log
- 
