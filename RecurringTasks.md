---
name: "Library/Dklawren/RecurringTasks"
tags: meta/library
---
# Recurring Tasks

Repeating tasks in the Task Forge attribute format (`[key:: value]`). Completing a task that has a `[repeat:: ...]` attribute stamps it with `[completion:: YYYY-MM-DD] [completedAt:: HH:MM]` and inserts a fresh unchecked copy below it, with the next due date.

---

## Requirements

- **[Silverbullet](https://silverbullet.md)** v2. This library is written in Space Lua.
- Optional: Task Forge or another app that reads the same `[key:: value]` attributes.

---

## Task format

```markdown
- [ ] Pay rent [repeat:: monthly] [start:: 2026-12-01] [due:: 2027-01-01]
```

Supported `repeat` values:

- `daily` / `every day`
- `every weekday` / `weekdays`
- `weekly` / `every week`
- `monthly` / `every month`
- `quarterly` / `every 3 months`
- `yearly` / `every year`
- `every N days`

On renewal the next `due` is counted from the old `due`, skipping dates that are not after today, so an overdue task is renewed once. `start` moves to the old `due`. The `[id:: ...]` attribute is removed from the new copy so Task Forge assigns a fresh one.

---

## Slash commands

- `/taskDaily`, `/taskWeekly`, `/taskMonthly`, `/taskQuarterly`, `/taskYearly`: insert a recurring task with `repeat`, `start` and `due` filled in.
- `/taskEveryNDays`: prompts for the number of days.

---

## Widgets

```lua
${widgets.recurringTasksAll()}
${widgets.recurringTasksDue()}
```

Both accept an optional task list from your own query. `isRecurringTaskDue(t)` can be used in any query's `where` clause:

```lua
${widgets.recurringTasksDue(query[[from t = index.tag "task" where t["repeat"] and not t.done and isRecurringTaskDue(t) order by t.page]])}
```

## Row template

`templates.taskItemTagsDue(t)` works for any task list, recurring or not. It shows the checkbox, link, name, tags, `due`, `dueAtTime` and `repeat`, plus a Done button on recurring tasks.

```lua
${query[[from t = index.tag "task" where not t.done and t.due order by t.due select templates.taskItemTagsDue(t)]]}
```

### Done button

Silverbullet does not send a usable `task:stateChange` event when a task is ticked from a query on another page ([#788](https://github.com/silverbulletmd/silverbullet/issues/788)), so the task is not renewed. `recurringTaskDoneButton(t)` returns a Done button for an open task with `[repeat:: ...]`, and an empty string for any other task. It completes and renews the task on its own page without leaving the current one. `templates.taskItemTagsDue` includes it. To use it in your own row template:

```lua
templates.myTask = template.new([==[
* [${state}] [[${ref}]] ${name} ${recurringTaskDoneButton(_)}
]==])
```

---

## Attribute autocomplete

Typing `[` suggests attribute keys, and typing `[key:: ` suggests values. To change the suggestions, edit `ATTR_KEYS` and `ATTR_VALUES` at the top of the autocomplete block. Based on [Task syntax - SilverBullet Community](https://community.silverbullet.md/t/task-syntax-status-vs-task-attribute-key/3871).

---

## Implementation

```space-lua
-- ===========================================================
-- Recurring Task System for SilverBullet v2
-- ===========================================================

-- ---- Date Helpers ----

local function parseDate(dateStr)
  if not dateStr or type(dateStr) ~= "string" then return nil end
  local y, m, d = dateStr:match("^(%d%d%d%d)%-(%d%d)%-(%d%d)")
  if not y then return nil end
  return tonumber(y), tonumber(m), tonumber(d)
end

local function todayParts()
  return tonumber(os.date("%Y")),
         tonumber(os.date("%m")),
         tonumber(os.date("%d")),
         tonumber(os.date("%w"))  -- 0=Sunday, 6=Saturday
end

local function toEpoch(y, m, d)
  return os.time({ year = y, month = m, day = d, hour = 12 })
end

local function daysInMonth(y, m)
  local days = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 }
  if m == 2 and ((y % 4 == 0 and y % 100 ~= 0) or (y % 400 == 0)) then
    return 29
  end
  return days[m]
end

local function clampDay(y, m, d)
  local max = daysInMonth(y, m)
  return d > max and max or d
end

local function parseEveryNDays(freq)
  local n = freq:match("^every%s+(%d+)%s+days?$")
  if n then return tonumber(n) end
  return nil
end

-- Global so it is accessible from async slash command callbacks
function nextDueDate(freq, fromDate)
  local y, m, d, baseTime

  if fromDate then
    local fy, fm, fd = parseDate(fromDate)
    if fy then
      y, m, d = fy, fm, fd
      baseTime = toEpoch(y, m, d)
    end
  end

  if not y then
    y = tonumber(os.date("%Y"))
    m = tonumber(os.date("%m"))
    d = tonumber(os.date("%d"))
    baseTime = os.time()
  end

  if freq == "every day" or freq == "daily" then
    return os.date("%Y-%m-%d", baseTime + 86400)
  elseif freq == "every weekday" or freq == "weekdays" then
    local t = baseTime + 86400
    local wday = tonumber(os.date("%w", t))
    while wday == 0 or wday == 6 do  -- skip Sunday (0) and Saturday (6)
      t = t + 86400
      wday = tonumber(os.date("%w", t))
    end
    return os.date("%Y-%m-%d", t)
  elseif freq == "every week" or freq == "weekly" then
    return os.date("%Y-%m-%d", baseTime + 7 * 86400)
  elseif freq == "every month" or freq == "monthly" then
    m = m + 1
    if m > 12 then m = 1; y = y + 1 end
    d = clampDay(y, m, d)
    return string.format("%04d-%02d-%02d", y, m, d)
  elseif freq == "every 3 months" or freq == "quarterly"  then
    m = m + 3
    if m > 12 then m = m - 12; y = y + 1 end
    d = clampDay(y, m, d)
    return string.format("%04d-%02d-%02d", y, m, d)
  elseif freq == "every year" or freq == "yearly" then
    y = y + 1
    d = clampDay(y, m, d)
    return string.format("%04d-%02d-%02d", y, m, d)
  else
    local n = parseEveryNDays(freq)
    if n then
      return os.date("%Y-%m-%d", baseTime + n * 86400)
    end
  end
  return os.date("%Y-%m-%d")
end

-- ---- Core Function ----
-- Use in any LIQ where clause: isRecurringTaskDue(t)

function isRecurringTaskDue(task)
  local freq = task["repeat"]
  if not freq then return false end
  freq = string.lower(tostring(freq))

  local ty, tm, td, twday = todayParts()
  local todayEpoch = toEpoch(ty, tm, td)

  -- Guard: StartDate in the future -> not yet due
  local sy, sm, sd = parseDate(task.StartDate)
  if sy then
    if toEpoch(sy, sm, sd) > todayEpoch then return false end
  end

  -- If DueDate exists, it is the source of truth
  local dy, dm, dd = parseDate(task.DueDate)
  if dy then
    return toEpoch(dy, dm, dd) <= todayEpoch
  end

  -- Frequency matching (fallback when no DueDate)
  if freq == "every day" or freq == "daily" then
    return true

  elseif freq == "every week" or freq == "weekly" then
    if not sy then return true end
    local startWday = tonumber(os.date("%w", toEpoch(sy, sm, sd)))
    return twday == startWday

  elseif freq == "every month" or freq == "monthly" then
    if not sy then return true end
    return td == sd

  elseif freq == "every 3 months" or freq == "quarterly" then
    if not sy then return true end
    return ((tm - sm) % 12) % 3 == 0 and td == sd

  elseif freq == "every year" or freq == "yearly" then
    if not sy then return true end
    return tm == sm and td == sd

  else
    local n = parseEveryNDays(freq)
    if n then
      if not sy then return true end
      local daysDiff = math.floor((todayEpoch - toEpoch(sy, sm, sd)) / 86400)
      return daysDiff >= 0 and daysDiff % n == 0
    end
  end

  return false  -- unknown frequency
end

-- ---- Renewal ----

-- First due date after today, stepping from the old due date to keep its rhythm
local function nextDueAfter(freq, oldDueDate, today)
  local due = nextDueDate(freq, oldDueDate)
  while due <= today do
    local following = nextDueDate(freq, due)
    if following <= due then break end  -- unknown frequency: never advances
    due = following
  end
  return due
end

-- Given the line of a just-checked task, returns the stamped line plus its fresh unchecked copy.
-- Returns nil when there is nothing to renew. Global so the tests below can reach it.
function renewRecurringTaskLine(line, today, time)
  local repeatVal = line:match("%[repeat::%s*([^%]]+)%]")
  if not repeatVal then return nil end

  -- Guard: make sure this line actually has a checked box
  if not line:match("%[x%]") then return nil end

  -- Guard: already stamped (already renewed). [completion::] matches Task Forge; [completed::] is the older form
  if line:match("%[completed::") or line:match("%[completion::") then return nil end

  -- Extract old DueDate to anchor the next occurrence
  local oldDueDate = line:match("%[due::%s*([^%]]+)%]")
  if oldDueDate then
    oldDueDate = oldDueDate:gsub("%s+$", "")
  end

  -- New StartDate = old DueDate (or today if none)
  local newStartDate = oldDueDate or today

  -- Build completed line: date in Task Forge's [completion::] format, plus the time (Task Forge writes none)
  local completedLine = line:gsub("%s+$", "") .. " [completion:: " .. today .. "] [completedAt:: " .. time .. "]"

  -- Build new unchecked copy
  local newLine = line:gsub("%[x%]", "[ ]", 1)

  -- Update StartDate to newStartDate (anchored to old DueDate)
  if newLine:match("%[start::") then
    newLine = newLine:gsub("%[start::%s*[^%]]*%]", "[start:: " .. newStartDate .. "]")
  end

  local repeatFreq = string.lower(tostring(repeatVal)):gsub("%s+$", "")
  local nextDue = nextDueAfter(repeatFreq, oldDueDate, today)
  if newLine:match("%[due::") then
    newLine = newLine:gsub("%[due::%s*[^%]]*%]", "[due:: " .. nextDue .. "]")
  else
    newLine = newLine:gsub("%[repeat::", "[due:: " .. nextDue .. "] [repeat::")
  end

  -- Remove a leftover completion time from the new copy
  newLine = newLine:gsub("%s*%[completedAt::[^%]]*%]", "")
  -- Drop the id so Task Forge gives the new copy its own (ids must be unique)
  newLine = newLine:gsub("%s*%[id::[^%]]*%]", "")

  return completedLine .. "\n" .. newLine
end

-- ---- Auto-Renew on Completion ----

event.listen { name = "task:stateChange", run = function(event)
  local data = event.data or event
  -- Ticks made from another page carry no position; recurringTaskDoneButton covers those
  if not data or not data.from then return end

  -- Only handle task completion
  if data.newState ~= "x" then return end

  local from = data.from
  local text = editor.getText()
  if not text or text == "" then return end

  -- Find the line containing 0-based position from
  -- Convert to 1-based Lua string index
  local p = from + 1

  -- Scan backward to line start
  local ls = 1
  for i = p - 1, 1, -1 do
    if text:sub(i, i) == "\n" then
      ls = i + 1
      break
    end
  end

  -- Scan forward to line end
  local le = #text
  for i = p, #text do
    if text:sub(i, i) == "\n" then
      le = i - 1
      break
    end
  end

  local renewed = renewRecurringTaskLine(text:sub(ls, le), os.date("%Y-%m-%d"), os.date("%H:%M"))
  if not renewed then return end

  -- Replace original line and insert new copy below it
  -- ls is 1-based line start; 0-based = ls - 1
  -- le is 1-based line end (inclusive); 0-based exclusive = le
  editor.replaceRange(ls - 1, le, renewed)

  editor.flashNotification("Recurring task renewed")
end }

-- ---- Done Button ----

-- Finds the open task with this text. Matches on text, not position: the index lags behind edits,
-- and identical open tasks are interchangeable. Returns its line and 1-based start, or nil.
local function findOpenTask(pageText, taskText)
  local start = 1
  for line in (pageText .. "\n"):gmatch("([^\n]*)\n") do
    if line:match("^%s*%S+%s+%[ %]%s+(.-)%s*$") == taskText then return line, start end
    start = start + #line + 1
  end
  return nil
end

-- Completes and renews a task from the index on its own page, without navigating there.
-- Returns ok, message.
function completeRecurringTask(task)
  local onCurrentPage = task.page == editor.getCurrentPage()
  local text = onCurrentPage and editor.getText() or space.readPage(task.page)

  local line, start = findOpenTask(text, task.text)
  if not line then return false, "Task not found on " .. task.page .. "; it may have changed" end

  local checked = line:gsub("%[ %]", "[x]", 1)
  local renewed = renewRecurringTaskLine(checked, os.date("%Y-%m-%d"), os.date("%H:%M"))
  if not renewed then
    return false, "Not renewed: the open task on " .. task.page .. " already has a completion date; remove it first"
  end

  if onCurrentPage then
    -- The editor may hold unsaved changes, so edit its buffer instead of the file
    editor.replaceRange(start - 1, start - 1 + #line, renewed)
  else
    space.writePage(task.page, text:sub(1, start - 1) .. renewed .. text:sub(start + #line))
  end
  return true, "Recurring task renewed"
end

-- Clicks are completed one at a time: two at once would both read the page before either wrote it,
-- and the second write would undo the first.
local pending = {}
local completing = false

local function queueCompletion(task)
  table.insert(pending, task)
  if completing then return end
  completing = true
  while #pending > 0 do
    local ran, ok, message = pcall(completeRecurringTask, table.remove(pending, 1))
    if not ran then ok, message = false, "Could not complete the task: " .. tostring(ok) end
    editor.flashNotification(message, ok and "info" or "error")
  end
  completing = false
end

function recurringTaskDoneButton(task)
  if task.done or not task["repeat"] then return "" end
  return widgets.button("Done", function() queueCompletion(task) end, { title = "Complete this task on its own page and add the next one" })
end

-- ---- Row Template ----

-- Global because template expressions cannot see this block's locals
function itagsToString(itags)
  local formatted = {}
  for _, tag in ipairs(itags) do
    if tag ~= "task" then
      table.insert(formatted, "#" .. tag)
    end
  end
  return table.concat(formatted, " ")
end

function taskAttribute(key, value)
  if not value then return "" end
  return "[" .. key .. ":: " .. value .. "]"
end

-- repeat is a reserved word in Lua, so it is read as _["repeat"]
templates.taskItemTagsDue = template.new([==[
* [${state}] [[${string.find(ref, "[@#]") and ref or "$" .. ref}]] ${name} ${itagsToString(itags)} ${taskAttribute("due", due)} ${taskAttribute("dueAtTime", dueAtTime)} ${taskAttribute("repeat", _["repeat"])} ${recurringTaskDoneButton(_)}
]==])

-- ---- Widgets ----

function widgets.recurringTasksDue(tasks)
  if not tasks then
    tasks = query[[
      from t = index.tag "task"
      where t["repeat"] and not t.done and isRecurringTaskDue(t)
      order by t.page
    ]]
  end

  if not tasks or #tasks == 0 then
    return widget.new { display = "block", markdown = "*No recurring tasks due today.*" }
  end

  local md = { "**Recurring Tasks Due Today**", "" }
  for _, t in ipairs(tasks) do
    local name = t.name or ""
    local freq = t["repeat"] or ""
    local page = t.page or ""
    table.insert(md, "- [ ] " .. name .. " | _" .. freq .. "_ | [[" .. page .. "]]")
  end

  return widget.new { display = "block", markdown = table.concat(md, "\n") }
end

function widgets.recurringTasksAll(tasks)
  if not tasks then
    tasks = query[[
      from t = index.tag "task"
      where t["repeat"]
      order by t["repeat"], t.page
    ]]
  end

  if not tasks or #tasks == 0 then
    return widget.new { display = "block", markdown = "*No recurring tasks found.*" }
  end

  local md = {
    "**All Recurring Tasks**",
    "",
    "| Status | Task | Frequency | Page | Start Date |",
    "| --- | --- | --- | --- | --- |"
  }

  for _, t in ipairs(tasks) do
    local status = t.done and "done" or "pending"
    local name = t.name or ""
    local freq = t["repeat"] or ""
    local page = t.page or ""
    local start = t.StartDate or "--"
    table.insert(md, "| " .. status .. " | " .. name .. " | " .. freq .. " | [[" .. page .. "]] | " .. start .. " |")
  end

  return widget.new { display = "block", markdown = table.concat(md, "\n") }
end

-- ---- Slash Commands ----

local frequencies = { "daily", "weekly", "monthly", "quarterly", "yearly" }

for _, freq in ipairs(frequencies) do
  local cmdName = "task" .. freq:sub(1, 1):upper() .. freq:sub(2)
  slashCommand.define({
    name = cmdName,
    run = function()
      local today = os.date("%Y-%m-%d")
      local due = nextDueDate(freq)
      editor.insertAtCursor("- [ ] [repeat:: " .. freq .. "] [start:: " .. today .. "] [due:: " .. due .. "] ")
    end
  })
end

slashCommand.define({
  name = "taskEveryNDays",
  run = function()
    local n = editor.prompt("How many days between occurrences?")
    if not n or n == "" then return end
    n = tonumber(n)
    if not n or n < 1 then
      editor.flashNotification("Please enter a valid number")
      return
    end

    local today = os.date("%Y-%m-%d")
    local freq = "every " .. n .. " days"
    local due = nextDueDate(freq)
    editor.insertAtCursor("- [ ] [repeat:: " .. freq .. "][start: " .. today .. "]due:: " .. due .. "] ")
  end
})
```

```space-lua
-- priority: -1

-- Edit these lists directly; they rarely change.
local ATTR_KEYS = {
  "due", "dueAtTime", "start", "scheduled", "repeat", "recurrenceLimit",
  "remindAt", "onCompletion", "priority", "created",
  "status", "taskID", "contact", "est"
}

local TIMES = { "09:00", "12:00", "17:00" }

-- repeat values are the frequencies nextDueDate understands
local ATTR_VALUES = {
  ["repeat"]   = { "daily", "every weekday", "weekly", "monthly", "quarterly", "yearly" },
  onCompletion = { "keep", "delete" },
  dueAtTime    = TIMES,
  remindAt     = TIMES,
  priority     = { "1", "2", "3", "4", "5" },
  status       = { "todo", "doing", "review", "done" },
  est          = { "15m", "30m", "1h", "2h", "4h" }
}

local function valuesFor(key)
  for k, vals in pairs(ATTR_VALUES) do
    if k:lower() == key:lower() then return vals end
  end
end

event.listen {
  name = "editor:complete",
  run = function(e)
    local linePrefix = e.data.linePrefix or ""
    local pos        = e.data.pos or 0

    -- If SilverBullet auto-closed [ to [], consume the ] that sits after the cursor
    local function toPos()
      local line = editor.getCurrentLine()
      local offsetInLine = pos - line.from
      if line.text:sub(offsetInLine + 1, offsetInLine + 1) == "]" then
        return pos + 1
      end
      return pos
    end

    -- Phase 2: value completion — [key:: <partial>
    local keyMatch, valPartial = string.match(linePrefix, "%[([%w_%-]+)::%s*([%w_%-: ]*)$")

    if keyMatch then
      local opts = {}
      for _, v in ipairs(valuesFor(keyMatch) or {}) do
        if string.find(v:lower(), valPartial:lower(), 1, true) then
          table.insert(opts, {
            label  = v,
            detail = "[" .. keyMatch .. ":: ...]",
            apply  = function()
              editor.dispatch({
                changes = {
                  from   = pos - string.len(valPartial),
                  to     = toPos(),
                  insert = v .. "]"
                }
              })
            end
          })
        end
      end
      -- No configured values: return nothing so no empty dropdown appears
      if #opts == 0 then return end
      return { from = pos - string.len(valPartial), options = opts }
    end

    -- Phase 1: key completion — [<partial>  (triggers right on [ since partial can be "")
    local keyPartial = string.match(linePrefix, "%[([%w_%-]*)$")
    if not keyPartial then return end

    local opts = {}
    for _, key in ipairs(ATTR_KEYS) do
      if string.find(key:lower(), keyPartial:lower(), 1, true) then
        table.insert(opts, {
          label  = key,
          detail = "task attribute",
          apply  = function()
            editor.dispatch({
              changes = {
                -- Replace from [ through the cursor; leave any auto-closed ] for phase 2's toPos()
                from   = pos - string.len(keyPartial) - 1,
                to     = pos,
                insert = "[" .. key .. ":: "
              }
            })
            -- Open phase 2 immediately without requiring a keystroke
            pcall(function() editor.complete() end)
          end
        })
      end
    end

    if #opts == 0 then return end
    return { from = pos - string.len(keyPartial), options = opts }
  end
}
```

### Tests

Checks for the renewal rules. They only use text, so they never change a page. Each line is PASS or FAIL.

${recurringTaskTests()}

```space-lua
function recurringTaskTests()
  -- today is Monday 2026-12-28
  local cases = {
    { "on time", "[repeat:: every day] [due:: 2026-12-28]", "[repeat:: every day] [due:: 2026-12-29]" },
    { "overdue skips to after today", "[repeat:: every day] [due:: 2026-12-24]", "[repeat:: every day] [due:: 2026-12-29]" },
    { "overdue keeps its weekday", "[repeat:: every week] [due:: 2026-12-18]", "[repeat:: every week] [due:: 2027-01-01]" },
    { "weekdays skip the weekend", "[repeat:: every weekday] [due:: 2027-01-01]", "[repeat:: every weekday] [due:: 2027-01-04]" },
    { "done early", "[repeat:: every week] [due:: 2027-01-05]", "[repeat:: every week] [due:: 2027-01-12]" },
    { "id dropped, start moved", "[repeat:: monthly] [start:: 2026-11-28] [due:: 2026-12-28] [id:: a1]", "[repeat:: monthly] [start:: 2026-12-28] [due:: 2027-01-28]" },
    { "unknown frequency ends", "[repeat:: sometimes] [due:: 2020-01-01]", "[repeat:: sometimes] [due:: " .. os.date("%Y-%m-%d") .. "]" },
    { "already stamped", "[repeat:: every day] [due:: 2026-12-28] [completion:: 2026-12-28]", nil },
    { "not recurring", "[due:: 2026-12-28]", nil },
  }
  local out = {}
  for _, c in ipairs(cases) do
    local line = "- [x] Task " .. c[2]
    local expected = c[3] and (line .. " [completion:: 2026-12-28] [completedAt:: 09:00]\n- [ ] Task " .. c[3])
    local actual = renewRecurringTaskLine(line, "2026-12-28", "09:00")
    if actual == expected then
      table.insert(out, "* PASS " .. c[1])
    else
      table.insert(out, "* FAIL " .. c[1] .. ": `" .. tostring(actual):gsub("\n", " / ") .. "`")
    end
  end
  return table.concat(out, "\n")
end
```
