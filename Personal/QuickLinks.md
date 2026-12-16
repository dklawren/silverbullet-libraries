#meta

```space-lua
-- Add or remove links here; each renders at the top of every page.
quickLinks = quickLinks or {}
quickLinks.links = {
  "[[Home]]",
  "[[Today]]",
  "[[Inbox]]",
  "[[Bugzilla]]",
  "[[Github]]",
  "[[All Tasks]]",
  "[[Routines]]",
  "[[Resources/Productivity/Daily Work Routine|Daily Startup and Shutdown]]"
}

event.listen {
  name = "hooks:renderTopWidgets",
  run = function(e)
    return widget.new {
      markdown = table.concat(quickLinks.links, " | ") .. "\n",
      cssClasses = {"quick-links"},
    }
  end
}
```

```space-style
.quick-links {
  display: inline-flex;
  align-items: center;
  gap: 0.5em;
  padding: 0.2em 0.8em;
  /* background: var(--subtle-background-color); */
  border: 1px solid var(--surface1);
  border-radius: 6px;
  font-size: 0.9em;
}
```
