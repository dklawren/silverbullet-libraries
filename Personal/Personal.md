---
name: "Library/Dklawren/Personal/Personal"
tags: meta/library
files:
  - AddInboxTask.md
  - Children.md
  - Daily.md
  - DateFunctions.md
  - Inbox.md
  - QuickLinks.md
  - Shortcuts.md
  - Slash.md
  - Style.md
  - Templates/Area.md
  - Templates/Blog Post.md
  - Templates/Daily.md
  - Templates/Journal.md
  - Templates/Meeting.md
  - Templates/Personal Project.md
  - Templates/Project.md
  - Templates/Reference.md
  - Templates/Tasks.md
  - Templates/Weekly.md
  - Templates/Weekly Review.md
  - Templates/Work Project.md
---

# Personal Setup

My own SilverBullet styles, commands, widgets, and templates, packaged as one library. Several pages point at pages in my space (quick links, shortcuts), so expect to edit them if you use this yourself.

## Pages

- [[Library/Dklawren/Personal/Style]]: editor theme and fonts, plus dashboard styling
- [[Library/Dklawren/Personal/Slash]]: slash commands (`/deadline`, `/scheduled`, ...)
- [[Library/Dklawren/Personal/Shortcuts]]: navigation key bindings
- [[Library/Dklawren/Personal/QuickLinks]]: links shown at the top of every page
- [[Library/Dklawren/Personal/Children]]: child page widgets
- [[Library/Dklawren/Personal/AddInboxTask]]: `Journal: Add Inbox Task` command
- [[Library/Dklawren/Personal/Inbox]]: text cleanup helpers
- [[Library/Dklawren/Personal/Daily]]: applies the journal template to new `Journal/` pages
- [[Library/Dklawren/Personal/DateFunctions]]: `yearWeekNum()`

## Templates

Page templates under `Library/Dklawren/Personal/Templates/`: Area, Blog Post, Daily, Journal, Meeting, Personal Project, Project, Reference, Tasks, Weekly, Weekly Review, Work Project.

To use the journal template, set this in `CONFIG.md`:

```lua
config.set("journal.template", "Library/Dklawren/Personal/Templates/Journal")
```
