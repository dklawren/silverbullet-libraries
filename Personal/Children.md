---
description: add Children widgets
tags: meta/custom
---

```space-lua
-- priority: 10  
widgets = widgets or {}  
  
page = page or {}  
function page.child(path)  
  local path = path or editor.getCurrentPage()  
  local parts = {}  
  local pa = query[[from index.tag "page"  
    where string.startsWith(name, path .. "/")   
    ]]  
    
  if not pa or #pa == 0 then  
    return nil   
  end   
  
  return pa  
end  
  
function widgets.children(pageName)  
  pageName = pageName or editor.getCurrentPage()  
    
  -- Use your page.child() function to get children  
  local children = page.child(pageName)  
    
  -- Always return a widget, even if no children found  
  local md = "# Children\n"  
  if children then  
    for _, child in ipairs(children) do  
      -- Extract just the child name (remove parent prefix)  
      local childName = child.name:sub(#pageName + 2)  
      md = md .. "* [[" .. child.name .. "|" .. childName .. "]]\n"  
    end  
  else  
    md = md .. "*No child pages found*\n"  
  end  
    
  return widget.new {  
    markdown = md  
  }  
end

event.listen {  
  name = "hooks:renderBottomWidgets",  
  run = function(e)  
    local pageName = editor.getCurrentPage()  
    local children = page.child(pageName)  
      
    -- Only render if children exist  
    if children then  
      return widgets.children(pageName)  
    end  
  end  
}
```