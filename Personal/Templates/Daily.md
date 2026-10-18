---
suggestedName:rnDaily/${date.today()}"
tags: meta/template
frontmatter: |
  tags: ${config.get("journal.tag")}
  type: daily
  created: ${date.today()}
  energy_level: 1
  mood: good
  deep_work_hours: hrs
  exercise: none
  sleep: hrs
---
# ${date.today()}

## Today's Top 3 Priorities
1. |^|
2. 
3. 

## Appointments
- 09:00 - 
- 10:00 - 
- 11:00 - 
- 13:00 - 
- 14:00 - 
- 15:00 - 

## Tasks
${"$"}{TaskManager(query[[from index.tag "task" where not done and ((due and due <= os.date('%Y-%m-%d')) or (scheduled and scheduled <= os.date('%Y-%m-%d'))) order by due]], {
  {"Priority", "priority", "string"},
  {"Due Date", "due", "YY-MM-DD"},
})}

- 

## Notes
- 

![[Resources/Productivity/Daily Work Routine]]
