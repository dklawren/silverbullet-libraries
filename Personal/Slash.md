#meta
```space-lua
slashCommand.define {
  name = "deadline",
  description = "Insert deadline without a date",
  run = function()
    editor.insertAtCursor("[due:: |^|]", false, true)
  end
}

slashCommand.define {
  name = "scheduled",
  description = "Insert scheduled date without a date",
  run = function()
    editor.insertAtCursor("[scheduled:: |^|]", false, true)
  end
}

slashCommand.define {
  name = "deadline-today",
  description = "Insert deadline with todays date",
  run = function()
    editor.insertAtCursor("[due:: " .. date.today() .. "]", false, true)
  end
}

slashCommand.define {
  name = "scheduled-today",
  description = "Insert scheduled date with todays date",
  run = function()
    editor.insertAtCursor("[scheduled:: " .. date.today() .. "]", false, true)
  end
}

slashCommand.define {
  name = "deadline-tomorrow",
  description = "Insert deadline with tomorrows date",
  run = function()
    editor.insertAtCursor("[due:: " .. date.tomorrow() .. "]", false, true)
  end
}

slashCommand.define {
  name = "scheduled-tomorrow",
  description = "Insert scheduled date with tomorrows date",
  run = function()
    editor.insertAtCursor("[scheduled:: " .. date.tomorrow() .. "]", false, true)
  end
}

slashcommand.define {
  name = "time",
  description = "Insert the current time",
  run = function()
    editor.insertAtCursor(os.date('%H:%M') .. ": ")
  end
}
```