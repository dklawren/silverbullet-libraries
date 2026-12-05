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
${Calendar.forDate(date.today())}

## Reminders
${Calendar.remindersForDate(date.today())}

## Notes
-

## Due/Scheduled Tasks
${"$"}{OpenTodo.getTasksWidget({ due = "today" })}

## New Tasks
-

## Log
- 
