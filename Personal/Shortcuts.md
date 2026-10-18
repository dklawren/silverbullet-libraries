#meta

```space-lua
command.define {
  name = "Navigate: Work Tasks",
  key = "Ctrl-g t",
  run = function()
    editor.navigate("Work Tasks")
  end
}

command.define {
  name = "Navigate: Today",
  key = "Ctrl-g d",
  command = "Journal: Today"
}

command.define {
  name = "Navigate: Inbox",
  key = "Ctrl-g i",
  run = function()
    editor.navigate("Inbox")
  end
}

command.define {
  name = "Navigate: Routines",
  key = "Ctrl-g r",
  run = function()
    editor.navigate("Routines")
  end
}
```