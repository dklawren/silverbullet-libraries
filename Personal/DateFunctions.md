#meta
```space-lua
function yearWeekNum()
  return os.date("%Y") .. "-" .. os.date("%V")
end
```
${yearWeekNum()}
