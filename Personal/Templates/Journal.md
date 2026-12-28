---
tags: meta/template
frontmatter: "tags: ${config.get(\"journal.tag\")}\ntype: journal\ndate: ${date.today()}"
---
# ${date.today()}

## Focus
- 

## Schedule
${Calendar.forDate(date.today())}

## Reminders
${"$"}{query[[from t = index.tag "task" where not t.done and t.page == "Routines" and ((t.due and t.due <= os.date('%Y-%m-%d')) or (t.scheduled and t.scheduled <= os.date('%Y-%m-%d'))) order by t.due asc select templates.taskItemTagsDue(t)]]}

## Notes
-

## Due/Scheduled Tasks
${"$"}{query[[from t = index.tag "task" where not t.done and not t.page:startsWith("Archive/") and t.page != "Routines" and ((t.due and t.due <= os.date('%Y-%m-%d')) or (t.scheduled and t.scheduled <= os.date('%Y-%m-%d'))) order by t.due asc select templates.taskItemTagsDue(t)]]}

## New Tasks
-

## Log
- 
