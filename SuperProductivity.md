---
name: "Library/Dklawren/SuperProductivity"
tags: meta/library
---

## Super Productivity

Reads and writes tasks in a **local Super Productivity desktop app** through its built-in Local REST API.

### Setup

1. In Super Productivity: **Settings → Misc → Enable local REST API (desktop only)**.
2. Copy the **Access Token** shown right below that switch.
3. Add the token to `CONFIG.md`:

```lua
config.set("superProductivity", {
  token = "access_token_here",
  apiHost = "http://127.0.0.1:3876"
})
```

`apiHost` is optional and defaults to `http://127.0.0.1:3876`.

Notes:

- Requests go through the SilverBullet server (`net.proxyFetch`), so there is no CORS problem. SilverBullet must run on the same machine as Super Productivity: the API only accepts `Host: 127.0.0.1:3876` or `localhost:3876` and rejects requests carrying a browser `Origin` header.
- The token lives in the app's data dir, e.g. `~/.var/app/com.super_productivity.SuperProductivity/config/superProductivity/local-rest-api-token` for the Flatpak build.

### API surface

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Liveness, no token needed |
| `GET /tasks` | List tasks: `query`, `projectId`, `tagId`, `includeDone`, `source=active\|archived\|all` |
| `POST /tasks` | Create a task (`title`, `notes`, `dueDay`, `dueWithTime`, `tagIds`, `projectId`, …) |
| `PATCH /tasks/:id` | Update fields, e.g. `{"isDone": true}` |
| `DELETE /tasks/:id` | Delete a task |
| `POST /tasks/:id/start`, `POST /task-control/stop` | Time tracking |
| `GET /projects`, `GET /tags`, `GET /status`, `GET /notes` | Reference data |

Everything else in this library is built on those calls.

### Templates

```space-lua
-- Renders a Super Productivity task object
templates.superProductivityTaskItem = template.new([==[
* ${title} — **${project}** ${due}
]==])
-- Renders a Super Productivity project object
templates.superProductivityProjectItem = template.new([==[
* **${title}** (${id})
]==])
-- Renders a Super Productivity tag object
templates.superProductivityTagItem = template.new([==[
* ${title} (${id})
]==])
```

### Utility and Task Functions

```space-lua
-- priority: 10
SuperProductivity = SuperProductivity or {}
SuperProductivity.cache = SuperProductivity.cache or { projectMap = nil, tagMap = nil, at = 0 }
SuperProductivity.cacheTtlSeconds = SuperProductivity.cacheTtlSeconds or 60

function SuperProductivity.htmlEscape(str)
  local s = tostring(str or "")
  s = string.gsub(s, "&", "&amp;")
  s = string.gsub(s, "<", "&lt;")
  s = string.gsub(s, ">", "&gt;")
  s = string.gsub(s, '"', "&quot;")
  s = string.gsub(s, "'", "&#39;")
  return s
end

function SuperProductivity.urlEncode(str)
  return (tostring(str):gsub("[^%w%-%.%_%~]", function(c)
    return string.format("%%%02X", string.byte(c))
  end))
end

function SuperProductivity.config()
  local cfg = config.get("superProductivity") or {}
  local token = cfg.token
  if not token or token == "" then
    error('Super Productivity access token not set — add config.set("superProductivity", { token = "..." }) to CONFIG.md')
  end
  local host = cfg.apiHost or "http://127.0.0.1:3876"
  host = (host:gsub("/+$", ""))
  return { token = token, apiHost = host }
end

-- Encodes a Lua table as JSON. Tables are sent as objects, so only send
-- string-keyed tables in request bodies.
function SuperProductivity.encodeBody(body)
  if body == nil then
    return nil
  end
  local ok, encoded = pcall(function()
    return js.window.JSON.stringify(js.tojs(body))
  end)
  if not ok then
    js.log("SuperProductivity failed to encode body", body, encoded)
    error("Failed to encode Super Productivity request body")
  end
  return encoded
end

function SuperProductivity.apiCall(path, method, body)
  local cfg = SuperProductivity.config()
  method = method or "GET"
  local payload = nil
  if body ~= nil and (method == "POST" or method == "PUT" or method == "PATCH") then
    payload = SuperProductivity.encodeBody(body)
  end
  return net.proxyFetch(cfg.apiHost .. "/" .. path, {
    method = method,
    headers = {
      ["Authorization"] = "Bearer " .. cfg.token,
      ["Content-Type"] = "application/json",
      ["Accept"] = "application/json"
    },
    body = payload
  })
end

function SuperProductivity.isApiOk(resp)
  if not resp then
    return false
  end
  if resp.ok ~= nil then
    return resp.ok == true
  end
  return resp.status ~= nil and resp.status >= 200 and resp.status < 300
end

-- Extracts a readable message from an API or proxy error response.
function SuperProductivity.errorMessage(resp)
  if not resp then
    return "no response"
  end
  local body = resp.body
  if type(body) == "table" then
    if type(body.error) == "table" and body.error.message then
      return tostring(body.error.message)
    end
    if body.error ~= nil then
      return tostring(body.error)
    end
  elseif type(body) == "string" and body ~= "" then
    return body:sub(1, 300)
  end
  if resp.status then
    return "HTTP " .. tostring(resp.status)
  end
  return "unknown error"
end

-- GETs a path and returns `body.data`, raising a readable error otherwise.
function SuperProductivity.fetchData(path, context)
  local ok, resp = pcall(SuperProductivity.apiCall, path, "GET")
  if not ok then
    js.log("SuperProductivity request failed", path, resp)
    error("Super Productivity unreachable (" .. context .. "): " .. tostring(resp)
      .. " — is the desktop app running with the local REST API enabled?")
  end
  if not SuperProductivity.isApiOk(resp) then
    js.log("SuperProductivity API error", path, resp)
    error("Super Productivity API error (" .. context .. "): " .. SuperProductivity.errorMessage(resp))
  end
  local body = resp.body
  if type(body) == "table" then
    return body.data
  end
  return nil
end

function SuperProductivity.clearCache()
  SuperProductivity.cache = { projectMap = nil, tagMap = nil, at = 0 }
end

-- Project and tag id → title maps, cached for a minute.
function SuperProductivity.loadLookups(isForce)
  local cache = SuperProductivity.cache
  local now = os.time()
  if not isForce and cache.projectMap and cache.tagMap and (now - cache.at) < SuperProductivity.cacheTtlSeconds then
    return cache.projectMap, cache.tagMap
  end
  local projects = SuperProductivity.fetchData("projects", "projects") or {}
  local tags = SuperProductivity.fetchData("tags", "tags") or {}
  local projectMap, tagMap = {}, {}
  for _, project in ipairs(projects) do
    projectMap[project.id] = project.title
  end
  for _, tag in ipairs(tags) do
    tagMap[tag.id] = tag.title
  end
  SuperProductivity.cache.projectMap = projectMap
  SuperProductivity.cache.tagMap = tagMap
  SuperProductivity.cache.at = now
  return projectMap, tagMap
end

function SuperProductivity.getProjectList()
  local projectMap = SuperProductivity.loadLookups()
  local list = {}
  for id, title in pairs(projectMap) do
    table.insert(list, { id = id, title = title })
  end
  table.sort(list, function(a, b) return a.title < b.title end)
  return list
end

function SuperProductivity.getTagList()
  local _, tagMap = SuperProductivity.loadLookups()
  local list = {}
  for id, title in pairs(tagMap) do
    table.insert(list, { id = id, title = title })
  end
  table.sort(list, function(a, b) return a.title < b.title end)
  return list
end

-- Accepts a project id or title (exact, then substring match).
function SuperProductivity.resolveProjectId(value, projectMap)
  if not value or value == "" then
    return nil
  end
  if projectMap[value] then
    return value
  end
  local wanted = value:lower()
  for id, title in pairs(projectMap) do
    if title:lower() == wanted then
      return id
    end
  end
  for id, title in pairs(projectMap) do
    if title:lower():find(wanted, 1, true) then
      return id
    end
  end
  return nil
end

-- Accepts a tag id or title (exact, then substring match). "Today" maps to the
-- virtual TODAY tag, which means "due today".
function SuperProductivity.resolveTagId(value, tagMap)
  if not value or value == "" then
    return nil
  end
  if value == "TODAY" or value:lower() == "today" then
    return "TODAY"
  end
  if tagMap[value] then
    return value
  end
  local wanted = value:lower()
  for id, title in pairs(tagMap) do
    if title:lower() == wanted then
      return id
    end
  end
  for id, title in pairs(tagMap) do
    if title:lower():find(wanted, 1, true) then
      return id
    end
  end
  return nil
end

function SuperProductivity.formatTimestamp(ms, fmt)
  local value = tonumber(ms)
  if not value or value <= 0 then
    return nil
  end
  return os.date(fmt or "%Y-%m-%d", math.floor(value / 1000))
end

function SuperProductivity.formatDuration(ms)
  local value = tonumber(ms) or 0
  if value <= 0 then
    return ""
  end
  local minutes = math.floor(value / 60000 + 0.5)
  if minutes < 60 then
    return minutes .. "m"
  end
  local hours = math.floor(minutes / 60)
  local rest = minutes % 60
  if rest == 0 then
    return hours .. "h"
  end
  return hours .. "h " .. rest .. "m"
end

function SuperProductivity.taskDueDate(task)
  if task.dueWithTime then
    return SuperProductivity.formatTimestamp(task.dueWithTime, "%Y-%m-%d")
  end
  if task.dueDay and task.dueDay ~= "" then
    return task.dueDay
  end
  return nil
end

function SuperProductivity.taskDueText(task)
  if task.dueWithTime then
    return SuperProductivity.formatTimestamp(task.dueWithTime, "%Y-%m-%d %H:%M")
  end
  if task.dueDay and task.dueDay ~= "" then
    return task.dueDay
  end
  return ""
end

-- Adds display fields to a raw API task: project, tagTitles, tagsText, due,
-- dueDate, status, estimate, spent.
function SuperProductivity.enrichTask(task, projectMap, tagMap)
  local enriched = {}
  for key, value in pairs(task) do
    enriched[key] = value
  end
  enriched.project = projectMap[enriched.projectId] or ""
  local tagTitles = {}
  for _, tagId in ipairs(enriched.tagIds or {}) do
    local title = tagMap[tagId]
    if title then
      table.insert(tagTitles, title)
    end
  end
  enriched.tagTitles = tagTitles
  enriched.tagsText = table.concat(tagTitles, ", ")
  enriched.dueDate = SuperProductivity.taskDueDate(enriched)
  enriched.due = SuperProductivity.taskDueText(enriched)
  enriched.status = enriched.isDone and "done" or "open"
  enriched.estimate = SuperProductivity.formatDuration(enriched.timeEstimate)
  enriched.spent = SuperProductivity.formatDuration(enriched.timeSpent)
  return enriched
end

function SuperProductivity.sortTasks(tasks, sortBy)
  sortBy = sortBy or "due"
  local function key(task)
    if sortBy == "title" then
      return (task.title or ""):lower()
    end
    if sortBy == "project" then
      return (task.project or ""):lower() .. "|" .. (task.title or ""):lower()
    end
    if sortBy == "created" then
      return string.format("%013d", tonumber(task.created) or 0)
    end
    if sortBy == "status" then
      return (task.isDone and "1" or "0") .. "|" .. (task.title or ""):lower()
    end
    -- due (default): tasks without a date sort last
    return (task.dueDate or "9999-99-99") .. "|" .. (task.title or ""):lower()
  end
  table.sort(tasks, function(a, b) return key(a) < key(b) end)
end

-- Returns a list of tasks. Supported filter keys:
--   titleQuery     server-side title search (sent as the API's `query` param;
--                  `query` is a reserved word in Space Lua)
--   project        project title or id (use projectId for exactness)
--   projectId      exact project id, e.g. "INBOX_PROJECT"
--   tag            tag title or id; "Today" means due today
--   tagId          exact tag id
--   includeDone    include completed tasks (default false)
--   source         "active" (default), "archived" or "all"
--   dueOn          YYYY-MM-DD, exact due date
--   dueBefore      YYYY-MM-DD, strictly before
--   dueAfter       YYYY-MM-DD, strictly after
--   overdue        true: open tasks with a due date before today
--   today          true: SP's Today list, open tasks due on or before today
--                  (overdue included). SP ignores plannedAt for Today.
--   hideSubtasks   skip subtasks (default false)
--   search         substring match over title, notes, project, tags
--   where          function(task) -> boolean, arbitrary predicate
--   sortBy         "due" (default), "title", "project", "created", "status"
--   limit          maximum number of tasks
--   refreshLookups true: reload the project/tag cache first
function SuperProductivity.getTasks(filter)
  filter = filter or {}
  local projectMap, tagMap = SuperProductivity.loadLookups(filter.refreshLookups)

  local params = {}
  if filter.titleQuery and filter.titleQuery ~= "" then
    table.insert(params, "query=" .. SuperProductivity.urlEncode(filter.titleQuery))
  end
  if filter.source and filter.source ~= "" then
    table.insert(params, "source=" .. SuperProductivity.urlEncode(filter.source))
  end
  if filter.includeDone then
    table.insert(params, "includeDone=true")
  end

  local path = "tasks"
  if #params > 0 then
    path = path .. "?" .. table.concat(params, "&")
  end

  local tasks = SuperProductivity.fetchData(path, "tasks") or {}
  local today = os.date("%Y-%m-%d")
  local projectId = filter.projectId or SuperProductivity.resolveProjectId(filter.project, projectMap)
  local tagId = filter.tagId or SuperProductivity.resolveTagId(filter.tag, tagMap)

  local result = {}
  for _, raw in ipairs(tasks) do
    local task = SuperProductivity.enrichTask(raw, projectMap, tagMap)
    local keep = true

    if keep and not filter.includeDone and task.isDone then
      keep = false
    end
    if keep and filter.hideSubtasks and task.parentId then
      keep = false
    end
    if keep and projectId and task.projectId ~= projectId then
      keep = false
    end
    if keep and tagId then
      if tagId == "TODAY" then
        keep = task.dueDate == today
      else
        keep = false
        for _, id in ipairs(task.tagIds or {}) do
          if id == tagId then
            keep = true
          end
        end
      end
    end
    if keep and filter.dueOn and task.dueDate ~= filter.dueOn then
      keep = false
    end
    if keep and filter.dueBefore and (not task.dueDate or task.dueDate >= filter.dueBefore) then
      keep = false
    end
    if keep and filter.dueAfter and (not task.dueDate or task.dueDate <= filter.dueAfter) then
      keep = false
    end
    if keep and filter.overdue then
      keep = (not task.isDone) and task.dueDate ~= nil and task.dueDate < today
    end
    if keep and filter.today then
      keep = (not task.isDone) and task.dueDate ~= nil and task.dueDate <= today
    end
    if keep and filter.search and filter.search ~= "" then
      local haystack = table.concat({
        task.title or "",
        task.notes or "",
        task.project or "",
        task.tagsText or ""
      }, " "):lower()
      keep = haystack:find(filter.search:lower(), 1, true) ~= nil
    end
    if keep and filter.where then
      local ok, matched = pcall(filter.where, task)
      if not ok then
        js.log("SuperProductivity where filter error", matched)
      end
      keep = ok and matched == true
    end

    if keep then
      table.insert(result, task)
    end
  end

  SuperProductivity.sortTasks(result, filter.sortBy)

  if filter.limit and filter.limit > 0 and #result > filter.limit then
    local limited = {}
    for i = 1, filter.limit do
      limited[i] = result[i]
    end
    result = limited
  end

  return result
end

function SuperProductivity.truncate(text, limit)
  local value = tostring(text or "")
  limit = limit or 80
  if #value <= limit then
    return value
  end
  local snip = value:sub(1, limit)
  local lastSpace = snip:match(".*() ")
  if lastSpace then
    return value:sub(1, lastSpace - 1) .. "..."
  end
  return value:sub(1, limit - 3) .. "..."
end

-- Renders the given task filter as a table with Complete/Reopen and Start
-- buttons. Pass the same filter table as SuperProductivity.getTasks.
function SuperProductivity.getTasksWidget(filter)
  local ok, tasks = pcall(SuperProductivity.getTasks, filter)
  if not ok then
    js.log("SuperProductivity getTasksWidget error", tasks)
    return widget.htmlBlock(dom.div {
      class = "sp-error",
      dom.text(tostring(tasks))
    })
  end

  local rows = {}
  for _, task in ipairs(tasks) do
    local current = task
    local actions = {}
    if current.isDone then
      table.insert(actions, widgets.button("Reopen", function()
        local ok2, err = pcall(SuperProductivity.updateTask, current.id, { isDone = false })
        if ok2 then
          editor.flashNotification("Task reopened in Super Productivity")
        else
          js.log("SuperProductivity reopen error", err)
          editor.flashNotification("Failed to reopen task: " .. tostring(err), "error")
        end
        editor.invokeCommand("Widgets: Refresh All")
      end, { class = "sp-btn" }))
    else
      table.insert(actions, widgets.button("Complete", function()
        local ok2, err = pcall(SuperProductivity.completeTask, current.id)
        if ok2 then
          editor.flashNotification("Task completed in Super Productivity")
        else
          js.log("SuperProductivity complete error", err)
          editor.flashNotification("Failed to complete task: " .. tostring(err), "error")
        end
        editor.invokeCommand("Widgets: Refresh All")
      end, { class = "sp-btn" }))
      table.insert(actions, widgets.button("Start", function()
        local ok2, err = pcall(SuperProductivity.startTask, current.id)
        if ok2 then
          editor.flashNotification("Tracking: " .. (current.title or ""))
        else
          js.log("SuperProductivity start error", err)
          editor.flashNotification("Failed to start task: " .. tostring(err), "error")
        end
      end, { class = "sp-btn sp-btn-secondary" }))
    end

    table.insert(rows, dom.tr {
      dom.td { title = current.title or "", dom.text(SuperProductivity.truncate(current.title, 80)) },
      dom.td { dom.text(current.project or "") },
      dom.td { dom.text(current.tagsText or "") },
      dom.td { dom.text(current.due or "") },
      dom.td { dom.text(current.estimate or "") },
      dom.td { dom.text(current.status or "") },
      dom.td { actions }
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
    class = "sp-tasks-widget",
    dom.thead {
      dom.tr {
        dom.td { "Task" },
        dom.td { "Project" },
        dom.td { "Tags" },
        dom.td { "Due" },
        dom.td { "Est" },
        dom.td { "Status" },
        dom.td { "Actions" }
      }
    },
    dom.tbody(rows)
  })
end

function SuperProductivity.getStatus()
  return SuperProductivity.fetchData("status", "status")
end

-- Creates a task. Without a projectId the task lands in the Inbox; short
-- syntax in the title (`+Project`, `#tag`, `@tomorrow 19:00`, `30m`) is parsed
-- by Super Productivity itself, as long as the tag/project already exists.
function SuperProductivity.createTask(payload)
  if not payload or not payload.title or payload.title == "" then
    error("A task title is required")
  end
  local ok, resp = pcall(SuperProductivity.apiCall, "tasks", "POST", payload)
  if not ok then
    js.log("SuperProductivity createTask request failed", resp)
    error("Super Productivity unreachable: " .. tostring(resp))
  end
  if not SuperProductivity.isApiOk(resp) then
    js.log("SuperProductivity createTask error", resp)
    error("Failed to create task: " .. SuperProductivity.errorMessage(resp))
  end
  return resp.body and resp.body.data
end

function SuperProductivity.updateTask(id, changes)
  local ok, resp = pcall(SuperProductivity.apiCall, "tasks/" .. id, "PATCH", changes or {})
  if not ok then
    js.log("SuperProductivity updateTask request failed", resp)
    error("Super Productivity unreachable: " .. tostring(resp))
  end
  if not SuperProductivity.isApiOk(resp) then
    js.log("SuperProductivity updateTask error", resp)
    error("Failed to update task: " .. SuperProductivity.errorMessage(resp))
  end
  return resp.body and resp.body.data
end

function SuperProductivity.completeTask(id)
  return SuperProductivity.updateTask(id, { isDone = true })
end

function SuperProductivity.startTask(id)
  local ok, resp = pcall(SuperProductivity.apiCall, "tasks/" .. id .. "/start", "POST", {})
  if not ok or not SuperProductivity.isApiOk(resp) then
    js.log("SuperProductivity startTask error", resp)
    error("Failed to start task: " .. SuperProductivity.errorMessage(resp))
  end
  return resp.body and resp.body.data
end

function SuperProductivity.deleteTask(id)
  local ok, resp = pcall(SuperProductivity.apiCall, "tasks/" .. id, "DELETE")
  if not ok or not SuperProductivity.isApiOk(resp) then
    js.log("SuperProductivity deleteTask error", resp)
    error("Failed to delete task: " .. SuperProductivity.errorMessage(resp))
  end
  return true
end
```

### Adding a Task

`Super Productivity: Quick Add Task` opens a small dialog. Any highlighted text becomes the default title, and the dialog posts to the Inbox unless the title contains short syntax such as `+Project` or `#tag`.

```space-lua
function SuperProductivity.openAddTaskDialog()
  local ok, selection = pcall(editor.getSelection)
  local defaultTitle = ""
  if ok and selection and selection.text and selection.text ~= "" then
    defaultTitle = selection.text
  end

  local safeTitle = SuperProductivity.htmlEscape(defaultTitle)

  local html = [[
    <div id="sp-add-task-dialog" class="sp-add-task-overlay">
      <div class="sp-add-task-card">
        <div class="sp-add-task-header">Add Super Productivity Task</div>
        <form id="sp-add-task-form">
          <label class="sp-label" for="sp-title-input">Task</label>
          <input type="text" id="sp-title-input" class="sp-input" value="]] .. safeTitle .. [[" placeholder="e.g., Call mom tomorrow #personal 30m" required>
          <label class="sp-label" for="sp-notes-input">Notes (optional)</label>
          <textarea id="sp-notes-input" class="sp-input sp-textarea" rows="3" placeholder="Details, links, context"></textarea>
          <div class="sp-actions">
            <button type="button" id="sp-cancel" class="sp-btn sp-btn-cancel">Cancel</button>
            <button type="submit" class="sp-btn sp-btn-submit">Add to Inbox</button>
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
      const dialog = document.getElementById('sp-add-task-dialog');
      const form = document.getElementById('sp-add-task-form');
      const cancel = document.getElementById('sp-cancel');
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
        window.__superProductivityAddTaskHandler({
          title: document.getElementById('sp-title-input').value,
          notes: document.getElementById('sp-notes-input').value
        });
        cleanup();
      });
      setTimeout(function() {
        const inputEl = document.getElementById('sp-title-input');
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

command.define {
  name = "Super Productivity: Quick Add Task",
  run = function()
    SuperProductivity.openAddTaskDialog()
  end
}

command.define {
  name = "Super Productivity: Refresh Cache",
  run = function()
    SuperProductivity.clearCache()
    editor.flashNotification("Super Productivity project and tag cache cleared")
  end
}

-- Global handler called by the add-task dialog.
-- Overwriting it on each reload ensures the latest code is always used.
js.window.__superProductivityAddTaskHandler = function(payload)
  js.log("SuperProductivity add-task payload", payload)
  local title = payload and payload.title or ""
  title = (title:gsub("^%s+", ""))
  title = (title:gsub("%s+$", ""))
  if title == "" then
    editor.flashNotification("A task title is required", "error")
    return
  end
  local taskPayload = { title = title }
  local notes = payload.notes or ""
  if notes ~= "" then
    taskPayload.notes = notes
  end
  js.log("SuperProductivity add-task taskPayload", taskPayload)
  local ok, err = pcall(SuperProductivity.createTask, taskPayload)
  if ok then
    editor.flashNotification("Task added to Super Productivity Inbox")
  else
    js.log("SuperProductivity add task error", err)
    editor.flashNotification("Failed to add task: " .. tostring(err), "error")
  end
end
```

### Styles

```space-style
/* Super Productivity add-task dialog */
.sp-add-task-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.sp-add-task-card {
  background: var(--modal-background-color, #fff);
  color: var(--modal-color, #000);
  border: 1px solid var(--modal-border-color, #ccc);
  border-radius: 8px;
  padding: 20px;
  width: 460px;
  max-width: 90vw;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}

.sp-add-task-header {
  font-size: 1.1em;
  font-weight: bold;
  margin-bottom: 15px;
  color: var(--modal-header-label-color, #000);
}

.sp-label {
  display: block;
  font-size: 0.8em;
  margin-top: 10px;
  margin-bottom: 4px;
  opacity: 0.8;
}

.sp-input {
  width: 100%;
  box-sizing: border-box;
  padding: 6px;
  border-radius: 4px;
  border: 1px solid var(--modal-border-color, #ccc);
  background: var(--modal-help-background-color, #f5f5f5);
  color: var(--modal-color, #000);
  font-family: var(--ui-font, sans-serif);
}

.sp-textarea {
  resize: vertical;
}

.sp-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 15px;
}

.sp-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-family: var(--ui-font, sans-serif);
}

.sp-btn-cancel {
  background: var(--modal-help-background-color, #eee);
  color: var(--modal-color, #000);
}

.sp-btn-submit {
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
}

/* Super Productivity task widget */
table.sp-tasks-widget {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9em;
}

table.sp-tasks-widget th,
table.sp-tasks-widget td {
  padding: 4px 8px;
  text-align: left;
  vertical-align: top;
  border-bottom: 1px solid var(--modal-border-color, #eee);
}

table.sp-tasks-widget thead tr {
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
}

table.sp-tasks-widget tbody tr:nth-child(even) {
  background: var(--modal-help-background-color, rgba(0, 0, 0, 0.03));
}

table.sp-tasks-widget td:last-child {
  text-align: right;
  white-space: nowrap;
}

button.sp-btn {
  padding: 2px 8px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
  font-size: 0.85em;
  margin-left: 4px;
}

button.sp-btn-secondary {
  background: var(--modal-help-background-color, #eee);
  color: var(--modal-color, #000);
}

.sp-error {
  padding: 8px;
  border-left: 3px solid var(--ui-accent-color, #cc0000);
  font-size: 0.9em;
}
```

### Examples

**Projects and tags**

${template.each(SuperProductivity.getProjectList(), templates.superProductivityProjectItem)}

**Open tasks**

${SuperProductivity.getTasksWidget()}

**Tasks due today**

\${SuperProductivity.getTasksWidget({ tag = "Today" })}

**Today list (due today or overdue, matches SP's Today view)**

\${SuperProductivity.getTasksWidget({ today = true })}

**Overdue tasks in one project**

\${SuperProductivity.getTasksWidget({ project = "Inbox", overdue = true })}

**Anything matching a search, including done tasks**

\${SuperProductivity.getTasksWidget({ search = "bugzilla", includeDone = true, sortBy = "title" })}

**Arbitrary predicate**

\${SuperProductivity.getTasksWidget({ where = function(task) return (task.timeSpent or 0) == 0 and #(task.subTaskIds or {}) == 0 end, limit = 25 })}
