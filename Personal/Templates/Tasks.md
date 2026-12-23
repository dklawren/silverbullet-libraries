```space-lua
function itagsToString(itags)
  local formatted = {}
  for _, tag in ipairs(itags) do
    if tag ~= "task" then
      table.insert(formatted, "#" .. tag)
    end
  end
  return table.concat(formatted, " ")
end

function dueToString(due)
  if not due then return "" end
  return "[due:: " .. due .. "]"
end

function dueAtTimeToString(dueAtTime)
  if not dueAtTime then return "" end
  return "[dueAtTime:: " .. dueAtTime .. "]"
end

templates.taskItemTags = template.new([==[
* [${state}] [[${ref}]] ${name} ${itagsToString(itags)}
]==])

templates.taskItemTagsDue = template.new([==[
* [${state}] [[${string.find(ref, "[@#]") and ref or "$" .. ref}]] ${name} ${itagsToString(itags)} ${dueToString(due)} ${dueAtTimeToString(dueAtTime)} 
]==])
```