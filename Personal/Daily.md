#meta
```lua
event.listen {
  name = "editor:pageCreating",
  run = function(e)
    local pageName = e.data.name
    if not pageName:startsWith("Journal/") then 
      return 
    end
    local tpl, fm = template.fromPage("Library/Dklawren/Personal/Templates/Journal")
    local initialText = ""
    if fm.frontmatter then
      initialText = "---\n"
        .. string.trim(template.new(fm.frontmatter)())
        .. "\n---\n"
    end
    return {
      text = initialText .. tpl(),
      perm = "rw"
    }
  end
}
```