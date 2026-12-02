---
name: "Library/Dklawren/OpenTodo"
tags: meta/library
---

## OpenTodo

Query, add, complete, and postpone tasks in an [OpenTodo](https://open-todo.app) server through its REST API (<https://open-todo.app/docs/api>).

You need an API token. Create one in OpenTodo under **Settings > Integrations > API tokens** (scope `full`).

### Example Config
```lua
config.set('opentodo', {
  token = 'ot_xxxxxxxxxxxxxxxx',
  host = 'https://todo.example.com'
})
```

`host` is the server root, without `/api/v1`.

### Templates

```space-lua
-- Renders an OpenTodo task object
templates.openTodoTaskItem = template.new([==[
* **${project}** ${title} ([opentodo](${url}))
]==])
-- Renders an OpenTodo project object
templates.openTodoProjectItem = template.new([==[
* **${id}** ${name}
]==])
-- Renders an OpenTodo label object
templates.openTodoLabelItem = template.new([==[
* **${id}** ${name}
]==])
```

### Utility and Task Functions

```space-lua
-- priority: 10
OpenTodo = OpenTodo or {}
OpenTodo.projectIdMap = OpenTodo.projectIdMap or {}
OpenTodo.sectionIdMap = OpenTodo.sectionIdMap or {}
OpenTodo.labelIdMap = OpenTodo.labelIdMap or {}
OpenTodo.labelNameMap = OpenTodo.labelNameMap or {}

function OpenTodo.htmlEscape(str)
  local s = tostring(str or "")
  s = string.gsub(s, "&", "&amp;")
  s = string.gsub(s, "<", "&lt;")
  s = string.gsub(s, ">", "&gt;")
  s = string.gsub(s, '"', "&quot;")
  s = string.gsub(s, "'", "&#39;")
  return s
end

function OpenTodo.isApiOk(resp)
  return resp and resp.status and resp.status >= 200 and resp.status < 300
end

function OpenTodo.config()
  local cfg = config.get('opentodo') or {}
  if not cfg.token then
    error("OpenTodo token not set")
  end
  if not cfg.host then
    error("OpenTodo host not set")
  end
  -- Tolerate a trailing slash or a host that already includes /api/v1
  local host = cfg.host:gsub("/+$", ""):gsub("/api/v1$", "")
  return { token = cfg.token, host = host }
end

-- Converts empty Lua tables to JS arrays ([]) so fields like labels are
-- sent as arrays and not as objects.
function OpenTodo.emptyTableAsArray(value)
  if type(value) ~= "table" then
    return value
  end
  if next(value) == nil then
    return js.window.Array()
  end
  for key, item in pairs(value) do
    value[key] = OpenTodo.emptyTableAsArray(item)
  end
  return value
end

function OpenTodo.encodeBody(body)
  local ok, jsonBody = pcall(function()
    return js.window.JSON.stringify(js.tojs(body))
  end)
  if not ok then
    js.log("OpenTodo failed to encode body", body, jsonBody)
    error("Failed to encode OpenTodo API request body")
  end
  return jsonBody
end

-- Accepts a path such as "tasks" or "tasks/<id>" (relative to /api/v1)
function OpenTodo.apiCall(path, method, body)
  local cfg = OpenTodo.config()
  if body ~= nil and (method == "POST" or method == "PUT" or method == "PATCH") then
    body = OpenTodo.encodeBody(body)
  else
    body = nil
  end
  return net.proxyFetch(cfg.host .. "/api/v1/" .. path, {
    method = method,
    headers = {
      ["Authorization"] = "Bearer " .. cfg.token,
      ["Content-Type"] = "application/json",
      ["Accept"] = "application/json"
    },
    body = body
  })
end

-- Calls the API and raises a readable error unless the response is 2xx
function OpenTodo.request(path, method, body, what)
  local ok, resp = pcall(OpenTodo.apiCall, path, method, body)
  if not ok or not OpenTodo.isApiOk(resp) then
    js.log("OpenTodo API error", what, resp)
    local detail = ""
    if ok and resp and type(resp.body) == "table" and type(resp.body.error) == "table" then
      detail = ": " .. tostring(resp.body.error.message or resp.body.error.code)
    end
    error("OpenTodo: failed to " .. what .. detail)
  end
  return resp.body
end

function OpenTodo.urlEncode(str)
  return str:gsub("[^%w%-%.%_%~]", function(c)
    return string.format("%%%02X", string.byte(c))
  end)
end

-- JSON null may arrive as nil or as a non-string/number sentinel
function OpenTodo.isSet(value)
  return value ~= nil and value ~= false and type(value) ~= "userdata"
end

-- Reference data (projects, sections, labels), cached until refreshed

function OpenTodo.refresh()
  OpenTodo.projectIdMap = {}
  OpenTodo.sectionIdMap = {}
  OpenTodo.labelIdMap = {}
  OpenTodo.labelNameMap = {}
end

function OpenTodo.getProjectIdMap()
  if next(OpenTodo.projectIdMap) then
    return OpenTodo.projectIdMap
  end
  local body = OpenTodo.request("projects", "GET", nil, "list projects")
  for _, item in ipairs(body.projects or {}) do
    if not item.deleted_at and not item.archived then
      OpenTodo.projectIdMap[item.id] = item.name
    end
  end
  return OpenTodo.projectIdMap
end

function OpenTodo.getSectionIdMap()
  if next(OpenTodo.sectionIdMap) then
    return OpenTodo.sectionIdMap
  end
  local body = OpenTodo.request("sections", "GET", nil, "list sections")
  for _, item in ipairs(body.sections or {}) do
    if not item.deleted_at then
      OpenTodo.sectionIdMap[item.id] = item.name
    end
  end
  return OpenTodo.sectionIdMap
end

function OpenTodo.getLabelIdMap()
  if next(OpenTodo.labelIdMap) then
    return OpenTodo.labelIdMap
  end
  local body = OpenTodo.request("labels", "GET", nil, "list labels")
  OpenTodo.labelNameMap = {}
  for _, item in ipairs(body.labels or {}) do
    if not item.deleted_at then
      OpenTodo.labelIdMap[item.id] = item.name
      OpenTodo.labelNameMap[item.name:lower()] = item.id
    end
  end
  return OpenTodo.labelIdMap
end

function OpenTodo.sortedList(idMap)
  local list = {}
  for id, name in pairs(idMap) do
    table.insert(list, { id = id, name = name })
  end
  table.sort(list, function(a, b) return a.name:lower() < b.name:lower() end)
  return list
end

function OpenTodo.getProjectList()
  return OpenTodo.sortedList(OpenTodo.getProjectIdMap())
end

function OpenTodo.getLabelList()
  return OpenTodo.sortedList(OpenTodo.getLabelIdMap())
end

-- Finds a project id by id or case-insensitive name, "inbox" returns nil
function OpenTodo.resolveProjectId(project)
  if not project or project == "" then
    return nil
  end
  local map = OpenTodo.getProjectIdMap()
  if map[project] then
    return project
  end
  local lower = tostring(project):lower()
  for id, name in pairs(map) do
    if name:lower() == lower then
      return id
    end
  end
  return nil
end

-- Finds a label id by id or case-insensitive name
function OpenTodo.resolveLabelId(label)
  if not label or label == "" then
    return nil
  end
  local map = OpenTodo.getLabelIdMap()
  if map[label] then
    return label
  end
  return OpenTodo.labelNameMap[tostring(label):lower()]
end

-- Returns the label id for a name, creating the label when it is missing
function OpenTodo.ensureLabel(name)
  local id = OpenTodo.resolveLabelId(name)
  if id then
    return id
  end
  local label = OpenTodo.request("labels", "POST", { name = name }, "create label " .. name)
  OpenTodo.labelIdMap[label.id] = label.name
  OpenTodo.labelNameMap[label.name:lower()] = label.id
  return label.id
end

function OpenTodo.taskUrl(id)
  return OpenTodo.config().host .. "/task/" .. id
end

function OpenTodo.enrichTask(task)
  task.url = OpenTodo.taskUrl(task.id)
  local projects = OpenTodo.getProjectIdMap()
  local sections = OpenTodo.getSectionIdMap()
  local labels = OpenTodo.getLabelIdMap()
  task.project = projects[task.project_id] or "Inbox"
  task.section = sections[task.section_id] or ""
  task.labelNames = {}
  for _, id in ipairs(task.labels or {}) do
    if labels[id] then
      table.insert(task.labelNames, labels[id])
    end
  end
  task.dueDate = (type(task.due) == "table" and task.due.date) or ""
  task.dueTime = (type(task.due) == "table" and task.due.time) or ""
  return task
end

function OpenTodo.today()
  return os.date("%Y-%m-%d")
end

function OpenTodo.dateOffset(days)
  return os.date("%Y-%m-%d", os.time() + days * 86400)
end

-- Fetches tasks and filters them client-side. The filter is a table:
--   project   project name or id, or "inbox" for tasks without a project
--   label     label name or id
--   due       "today" (due today or overdue), "overdue", "upcoming", or "none"
--   dueFrom, dueTo   inclusive YYYY-MM-DD bounds
--   priority  1 (highest) to 4
--   search    text matched against title, description, project, section, labels
--   someday   true to include parked "someday" tasks (excluded by default)
--   completed true to return completed tasks instead of open ones
function OpenTodo.getTasks(filter)
  filter = filter or {}
  if type(filter) == "string" then
    filter = { due = filter }
  end

  local body = OpenTodo.request("tasks", "GET", nil, "list tasks")
  local tasks = {}
  for _, item in ipairs(body.tasks or {}) do
    local isDeleted = OpenTodo.isSet(item.deleted_at)
    local isDone = OpenTodo.isSet(item.completed_at)
    local isParked = item.start == "someday"
    local wantDone = filter.completed == true
    if not isDeleted and isDone == wantDone and (filter.someday or not isParked) then
      local task = {}
      for key, value in pairs(item) do
        task[key] = value
      end
      table.insert(tasks, OpenTodo.enrichTask(task))
    end
  end

  local function keep(predicate)
    local filtered = {}
    for _, task in ipairs(tasks) do
      if predicate(task) then
        table.insert(filtered, task)
      end
    end
    tasks = filtered
  end

  if filter.project and filter.project ~= "" then
    if tostring(filter.project):lower() == "inbox" then
      keep(function(t) return not t.project_id end)
    else
      local projectId = OpenTodo.resolveProjectId(filter.project)
      keep(function(t) return projectId ~= nil and t.project_id == projectId end)
    end
  end

  if filter.label and filter.label ~= "" then
    local labelId = OpenTodo.resolveLabelId(filter.label)
    keep(function(t)
      for _, id in ipairs(t.labels or {}) do
        if id == labelId then
          return true
        end
      end
      return false
    end)
  end

  local today = OpenTodo.today()
  if filter.due == "today" then
    keep(function(t) return t.dueDate ~= "" and t.dueDate <= today end)
  elseif filter.due == "overdue" then
    keep(function(t) return t.dueDate ~= "" and t.dueDate < today end)
  elseif filter.due == "upcoming" then
    keep(function(t) return t.dueDate ~= "" and t.dueDate > today end)
  elseif filter.due == "none" then
    keep(function(t) return t.dueDate == "" end)
  end

  if filter.dueFrom and filter.dueFrom ~= "" then
    keep(function(t) return t.dueDate ~= "" and t.dueDate >= filter.dueFrom end)
  end
  if filter.dueTo and filter.dueTo ~= "" then
    keep(function(t) return t.dueDate ~= "" and t.dueDate <= filter.dueTo end)
  end

  if filter.priority and filter.priority ~= "" then
    local target = tonumber(filter.priority)
    keep(function(t) return (t.priority or 4) == target end)
  end

  if filter.search and filter.search ~= "" then
    local term = tostring(filter.search):lower()
    keep(function(t)
      local text = table.concat({
        t.title or "",
        t.description or "",
        t.project or "",
        t.section or "",
        table.concat(t.labelNames or {}, " ")
      }, " "):lower()
      return text:find(term, 1, true) ~= nil
    end)
  end

  -- Dated tasks first by date and time, then priority, then title
  table.sort(tasks, function(a, b)
    local da = a.dueDate ~= "" and (a.dueDate .. " " .. (a.dueTime ~= "" and a.dueTime or "00:00")) or "9999"
    local db = b.dueDate ~= "" and (b.dueDate .. " " .. (b.dueTime ~= "" and b.dueTime or "00:00")) or "9999"
    if da ~= db then
      return da < db
    end
    if (a.priority or 4) ~= (b.priority or 4) then
      return (a.priority or 4) < (b.priority or 4)
    end
    return (a.title or "") < (b.title or "")
  end)

  return tasks
end

function OpenTodo.createTask(payload)
  if payload.labels then
    payload.labels = OpenTodo.emptyTableAsArray(payload.labels)
  end
  return OpenTodo.request("tasks", "POST", payload, "create task")
end

function OpenTodo.updateTask(id, payload)
  return OpenTodo.request("tasks/" .. id, "PATCH", payload, "update task")
end

-- Completing sets completed_at (Unix ms); null reopens the task
function OpenTodo.completeTask(id)
  return OpenTodo.updateTask(id, { completed_at = os.time() * 1000 })
end

function OpenTodo.deleteTask(id)
  return OpenTodo.request("tasks/" .. id, "DELETE", nil, "delete task")
end

function OpenTodo.postponeTask(id, date)
  return OpenTodo.updateTask(id, { due = { date = date or OpenTodo.dateOffset(1) } })
end

-- Parses a quick-add line with the server's own parser, then creates the task.
-- Understands due dates, #project, @label, p1-p4, durations and so on.
function OpenTodo.quickAddTask(line)
  local parsed = OpenTodo.request("quick-add/parse", "POST", {
    line = line,
    today = OpenTodo.today(),
    now = os.date("%H:%M")
  }, "parse quick-add line")

  local fields = parsed.fields or {}
  local payload = { title = parsed.title }
  local skip = { labels = true, spent_minutes = true, reminders = true, links = true }
  for key, value in pairs(fields) do
    if not skip[key] then
      payload[key] = value
    end
  end

  local labelIds = {}
  for _, label in ipairs(fields.labels or {}) do
    if label.id then
      table.insert(labelIds, label.id)
    elseif label.name then
      table.insert(labelIds, OpenTodo.ensureLabel(label.name))
    end
  end
  if #labelIds > 0 then
    payload.labels = labelIds
  end

  local task = OpenTodo.createTask(payload)

  -- URLs named in the line become attachments of the new task
  for _, url in ipairs(fields.links or {}) do
    local ok, err = pcall(OpenTodo.request, "tasks/" .. task.id .. "/attachments", "POST", { url = url }, "attach link")
    if not ok then
      js.log("OpenTodo attach link error", err)
    end
  end
  return task
end

function OpenTodo.truncate(text, limit)
  text = text or ""
  if #text <= limit then
    return text
  end
  local snip = text:sub(1, limit)
  local lastSpace = snip:match(".*() ")
  if lastSpace then
    return text:sub(1, lastSpace - 1) .. "..."
  end
  return text:sub(1, limit - 3) .. "..."
end

function OpenTodo.notifyResult(ok, err, success, failure)
  if ok then
    editor.flashNotification(success)
  else
    js.log("OpenTodo error", err)
    editor.flashNotification(failure .. ": " .. tostring(err), "error")
  end
  editor.invokeCommand("Widgets: Refresh All")
end

function OpenTodo.getTasksWidget(filter)
  local ok, tasks = pcall(OpenTodo.getTasks, filter)
  if not ok or not tasks then
    js.log("OpenTodo getTasksWidget error", tasks)
    tasks = {}
  end

  local rows = {}
  for _, task in ipairs(tasks) do
    local current = task
    local due = current.dueDate
    if due ~= "" and current.dueTime ~= "" then
      due = due .. " " .. current.dueTime
    end

    table.insert(rows, dom.tr {
      dom.td { title = current.title or "", OpenTodo.truncate(current.title, 80) },
      dom.td { current.project or "" },
      dom.td { current.section or "" },
      dom.td { table.concat(current.labelNames or {}, ", ") },
      dom.td { due },
      dom.td { tostring(current.priority or 4) },
      dom.td {
        widgets.button("Link", function()
          js.window.open(current.url)
        end, { class = "opentodo-link-btn" }),
        widgets.button("Postpone", function()
          local ok2, err = pcall(OpenTodo.postponeTask, current.id)
          OpenTodo.notifyResult(ok2, err, "Task postponed to tomorrow", "Failed to postpone task")
        end, { class = "opentodo-postpone-btn" }),
        widgets.button("Complete", function()
          local ok2, err = pcall(OpenTodo.completeTask, current.id)
          OpenTodo.notifyResult(ok2, err, "Task marked complete in OpenTodo", "Failed to complete task")
        end, { class = "opentodo-complete-btn" })
      }
    })
  end

  if #rows == 0 then
    rows = {
      dom.tr {
        dom.td { colspan = "7", "_No tasks found_" }
      }
    }
  end

  return widget.htmlBlock(dom.table {
    class = "opentodo-tasks-widget",
    dom.thead {
      dom.tr {
        dom.td { "Task" },
        dom.td { "Project" },
        dom.td { "Section" },
        dom.td { "Labels" },
        dom.td { "Due" },
        dom.td { "Priority" },
        dom.td { "Actions" }
      }
    },
    dom.tbody(rows)
  })
end

function OpenTodo.openAddTaskDialog()
  local ok, selection = pcall(editor.getSelection)
  local defaultInput = ""
  if ok and selection and selection.text and selection.text ~= "" then
    defaultInput = selection.text
  end

  local safeInput = OpenTodo.htmlEscape(defaultInput)

  local html = [[
    <div id="opentodo-add-task-dialog" class="opentodo-add-task-overlay">
      <div class="opentodo-add-task-card">
        <div class="opentodo-add-task-header">Add OpenTodo Task</div>
        <form id="opentodo-add-task-form">
          <label class="opentodo-label">Quick add</label>
          <input type="text" id="opentodo-input" class="opentodo-input" value="]] .. safeInput .. [[" placeholder="e.g., Call mom tomorrow #Personal @phone p1" required>
          <div class="opentodo-actions">
            <button type="button" id="opentodo-cancel" class="opentodo-btn opentodo-btn-cancel">Cancel</button>
            <button type="submit" class="opentodo-btn opentodo-btn-submit">Add Task</button>
          </div>
        </form>
      </div>
    </div>
  ]]

  local container = js.window.document.createElement("div")
  container.innerHTML = html
  js.window.document.body.appendChild(container)

  local script = [[
    (function() {
      const dialog = document.getElementById('opentodo-add-task-dialog');
      const form = document.getElementById('opentodo-add-task-form');
      const cancel = document.getElementById('opentodo-cancel');
      const cleanup = function() {
        if (dialog) dialog.remove();
        document.removeEventListener('keydown', escHandler);
      };
      function escHandler(e) {
        if (e.key === 'Escape') cleanup();
      }
      document.addEventListener('keydown', escHandler);
      cancel.addEventListener('click', cleanup);
      dialog.addEventListener('click', function(e) { if (e.target === dialog) cleanup(); });
      form.addEventListener('submit', function(e) {
        e.preventDefault();
        window.__openTodoAddTaskHandler({
          input: document.getElementById('opentodo-input').value
        });
        cleanup();
      });
      setTimeout(function() {
        const inputEl = document.getElementById('opentodo-input');
        if (inputEl) {
          inputEl.focus();
          inputEl.setSelectionRange(inputEl.value.length, inputEl.value.length);
        }
      }, 0);
    })();
  ]]

  local scriptEl = js.window.document.createElement("script")
  scriptEl.innerHTML = script
  js.window.document.body.appendChild(scriptEl)
end
```

### Adding a Task

This creates a global command to add a task using OpenTodo's natural-language quick add (due dates, `#project`, `@label`, priority, and so on). A line with no project lands in your OpenTodo Inbox. Any highlighted text is used as the default input.

```space-lua
command.define {
  name = "OpenTodo: Create Task",
  run = function()
    OpenTodo.openAddTaskDialog()
  end
}

command.define {
  name = "OpenTodo: Refresh Projects and Labels",
  run = function()
    OpenTodo.refresh()
    editor.flashNotification("OpenTodo cache cleared")
  end
}

-- Global handler called by the add-task dialog.
-- Overwriting it on each reload ensures the latest code is always used.
if js.window then
  js.window.__openTodoAddTaskHandler = function(payload)
    if not payload or not payload.input or payload.input == "" then
      editor.flashNotification("Quick add input is required", "error")
      return
    end
    local ok, err = pcall(OpenTodo.quickAddTask, payload.input)
    if ok then
      editor.flashNotification("Task added to OpenTodo")
    else
      js.log("OpenTodo add task error", err)
      editor.flashNotification("Failed to add task: " .. tostring(err), "error")
    end
  end
end
```

### Styles

```space-style
/* OpenTodo add-task dialog */
.opentodo-add-task-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.opentodo-add-task-card {
  background: var(--modal-background-color, #fff);
  color: var(--modal-color, #000);
  border: 1px solid var(--modal-border-color, #ccc);
  border-radius: 8px;
  padding: 20px;
  width: 420px;
  max-width: 90vw;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}

.opentodo-add-task-header {
  font-size: 1.1em;
  font-weight: bold;
  margin-bottom: 15px;
  color: var(--modal-header-label-color, #000);
}

.opentodo-label {
  display: block;
  font-size: 0.8em;
  margin-top: 10px;
  margin-bottom: 4px;
  opacity: 0.8;
}

.opentodo-input {
  width: 100%;
  box-sizing: border-box;
  padding: 6px;
  border-radius: 4px;
  border: 1px solid var(--modal-border-color, #ccc);
  background: var(--modal-help-background-color, #f5f5f5);
  color: var(--modal-color, #000);
  font-family: var(--ui-font, sans-serif);
}

.opentodo-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 15px;
}

.opentodo-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-family: var(--ui-font, sans-serif);
}

.opentodo-btn-cancel {
  background: var(--modal-help-background-color, #eee);
  color: var(--modal-color, #000);
}

.opentodo-btn-submit {
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
}

/* OpenTodo task widget */
table.opentodo-tasks-widget {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9em;
}

table.opentodo-tasks-widget th,
table.opentodo-tasks-widget td {
  padding: 4px 8px;
  text-align: left;
  vertical-align: top;
  border-bottom: 1px solid var(--modal-border-color, #eee);
}

table.opentodo-tasks-widget thead tr {
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
}

table.opentodo-tasks-widget tbody tr:nth-child(even) {
  background: var(--modal-help-background-color, rgba(0, 0, 0, 0.03));
}

table.opentodo-tasks-widget td:last-child {
  text-align: right;
  white-space: nowrap;
}

button.opentodo-postpone-btn,
button.opentodo-complete-btn,
button.opentodo-link-btn {
  padding: 2px 8px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85em;
  margin-left: 4px;
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
}

button.opentodo-link-btn {
  background: transparent;
  color: var(--ui-accent-color, #0066cc);
  border: 1px solid var(--ui-accent-color, #0066cc);
}
```

### Examples

**List of Projects**

${template.each(OpenTodo.getProjectList(), templates.openTodoProjectItem)}

**List of Labels**

${template.each(OpenTodo.getLabelList(), templates.openTodoLabelItem)}

**Open tasks widget**

${OpenTodo.getTasksWidget()}

**Due today or overdue**

\${OpenTodo.getTasksWidget({ due = "today" })}

**Inbox tasks**

\${OpenTodo.getTasksWidget({ project = "inbox" })}

**Filter by project, label, priority, and search**

\${OpenTodo.getTasksWidget({ project = "Work", label = "waiting", priority = 1, search = "bugzilla" })}

**Get tasks as data**

\${OpenTodo.getTasks({ due = "overdue" })}
