#meta

```space-lua
-- InboxTask library: rapid-capture tasks tagged #inbox added to today's journal.
InboxTask = InboxTask or {}

function InboxTask.todayJournalPage()
  local prefix = system.getConfig("journal.prefix", "Journal/")
  return prefix .. os.date("%Y-%m-%d")
end

function InboxTask.cleanText(text)
  local s = tostring(text or "")
  s = s:gsub("\n", " ")
  s = s:gsub("\194\160", " ") -- NBSP
  s = s:gsub("%s+", " ")
  s = s:gsub("^%s+", "")
  s = s:gsub("%s+$", "")
  return s
end

function InboxTask.ensureJournalPage(page)
  if space.pageExists(page) then
    return true
  end
  local ok, tpl, fm = pcall(template.fromPage, "Library/Dklawren/Personal/Templates/Journal")
  if not ok then
    return false, tpl
  end
  local initialText = ""
  if fm.frontmatter then
    initialText = "---\n" .. string.trim(template.new(fm.frontmatter)()) .. "\n---\n"
  end
  space.writePage(page, initialText .. tpl())
  return true
end

-- Scans lines looking for a heading, returns the index of its leading '#'
local function headingStartAt(text, heading, from)
  local pos = from or 1
  while true do
    local nl = text:find("\n", pos, true)
    local lineEnd = nl or (#text + 1)
    local line = text:sub(pos, lineEnd - 1)
    if line == heading then
      return pos
    end
    if not nl then return nil end
    pos = nl + 1
  end
end

-- Appends a task line to the bottom of the "## Tasks" section, before the
-- next top-level heading (or end of page). Creates the section if missing.
function InboxTask.addTaskLine(text, taskLine)
  local tasksHead = headingStartAt(text, "## New Tasks", 1)
  if not tasksHead then
    local trimmed = (text:gsub("%s+$", ""))
    return trimmed .. "\n\n## New Tasks\n" .. taskLine .. "\n"
  end

  -- Section content starts after the heading line's newline
  local headEnd = text:find("\n", tasksHead, true)
  local sectionStart = headEnd and (headEnd + 1) or (#text + 1)

  -- Next top-level (or second-level) heading ends the section
  local nextHead = nil
  local pos = sectionStart
  while true do
    local nl = text:find("\n", pos, true)
    local lineEnd = nl or (#text + 1)
    local line = text:sub(pos, lineEnd - 1)
    if line:match("^#+ ") then
      nextHead = pos
      break
    end
    if not nl then break end
    pos = nl + 1
  end
  local sectionEnd = nextHead or (#text + 1)

  local sectionContent = text:sub(sectionStart, sectionEnd - 1)
  local trimmedContent = (sectionContent:gsub("\n+$", ""))

  local newText = text:sub(1, sectionStart - 1)
    .. trimmedContent
    .. (trimmedContent ~= "" and "\n" or "")
    .. taskLine
    .. "\n\n"
    .. text:sub(sectionEnd)
  return newText
end

-- Adds an inbox task to today's journal. Returns (true, pageName) on success.
-- Uses the editor buffer when the journal is open, otherwise writes to disk.
function InboxTask.addTaskToJournal(taskText)
  local clean = InboxTask.cleanText(taskText)
  if clean == "" then
    return false, "No task text"
  end
  local page = InboxTask.todayJournalPage()
  local ok, err = InboxTask.ensureJournalPage(page)
  if not ok then
    return false, err or "Could not create journal page"
  end

  local taskLine = "- [ ] " .. clean .. " #inbox"

  local okCur, current = pcall(editor.getCurrentPage)
  if okCur and current == page then
    local oldText = editor.getText()
    local newText = InboxTask.addTaskLine(oldText, taskLine)
    if newText == oldText then
      return false, "Could not find Tasks section"
    end
    editor.setText(newText, true)
    return true, page
  else
    local oldText = space.readPage(page)
    local newText = InboxTask.addTaskLine(oldText, taskLine)
    if newText == oldText then
      return false, "Could not find Tasks section"
    end
    space.writePage(page, newText)
    return true, page
  end
end

function InboxTask.htmlEscape(text)
  local s = tostring(text or "")
  s = s:gsub("&", "&amp;")
  s = s:gsub("<", "&lt;")
  s = s:gsub(">", "&gt;")
  s = s:gsub('"', "&quot;")
  s = s:gsub("'", "&#39;")
  return s
end

-- Opens the capture dialog as a modal overlay.
function InboxTask.openCaptureDialog()
  local ok, selection = pcall(editor.getSelection)
  local defaultInput = ""
  if ok and selection and selection.text and selection.text ~= "" then
    defaultInput = selection.text
  end
  local safeInput = InboxTask.htmlEscape(defaultInput)

  local html = [[
    <style>
      .sb-inbox-overlay{position:fixed;inset:0;z-index:2000;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,.5)}
      .sb-inbox-card{width:420px;max-width:90vw;max-height:90vh;overflow-y:auto;background:var(--modal-background-color,#fff);color:var(--modal-color,#000);border:1px solid var(--modal-border-color,#ccc);border-radius:8px;padding:20px;box-shadow:0 10px 40px rgba(0,0,0,.5)}
      .sb-inbox-header{font-size:1.1em;font-weight:bold;margin-bottom:4px;color:var(--modal-header-label-color,#000)}
      .sb-inbox-subheader{font-size:.85em;margin-bottom:12px;opacity:.7}
      .sb-inbox-label{display:block;font-size:.8em;margin-top:10px;margin-bottom:4px;opacity:.8}
      .sb-inbox-input{width:100%;box-sizing:border-box;padding:6px;border-radius:4px;border:1px solid var(--modal-border-color,#ccc);background:var(--modal-help-background-color,#f5f5f5);color:var(--modal-color,#000);font-family:var(--ui-font,sans-serif)}
      .sb-inbox-actions{display:flex;justify-content:flex-end;gap:10px;margin-top:15px}
      .sb-inbox-btn{padding:6px 12px;border:none;border-radius:4px;cursor:pointer;font-family:var(--ui-font,sans-serif)}
      .sb-inbox-btn-cancel{background:var(--modal-help-background-color,#eee);color:var(--modal-color,#000)}
      .sb-inbox-btn-submit{background:var(--ui-accent-color,#0066cc);color:#fff}
    </style>
    <div id="sb-inbox-dialog" class="sb-inbox-overlay">
      <div class="sb-inbox-card">
        <div class="sb-inbox-header">Add Inbox Task</div>
        <div class="sb-inbox-subheader">Adds a #inbox task to today's journal</div>
        <form id="sb-inbox-form">
          <label class="sb-inbox-label">Task</label>
          <input type="text" id="sb-inbox-input" class="sb-inbox-input" value="]] .. safeInput .. [[" placeholder="Rapid capture, to be processed later" required>
          <div class="sb-inbox-actions">
            <button type="button" id="sb-inbox-cancel" class="sb-inbox-btn sb-inbox-btn-cancel">Cancel</button>
            <button type="submit" class="sb-inbox-btn sb-inbox-btn-submit">Add to Journal</button>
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
      const dialog = document.getElementById('sb-inbox-dialog');
      const form = document.getElementById('sb-inbox-form');
      const cancel = document.getElementById('sb-inbox-cancel');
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
        window.__sbInboxTaskHandler({
          input: document.getElementById('sb-inbox-input').value
        });
        cleanup();
      });
      setTimeout(function() {
        const inputEl = document.getElementById('sb-inbox-input');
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
  name = "Journal: Add Inbox Task",
  run = function()
    InboxTask.openCaptureDialog()
  end
}

-- Global handler called by the capture dialog.
if js.window then
  js.window.__sbInboxTaskHandler = function(payload)
    if not payload or not payload.input then
      editor.flashNotification("No task text provided", "error")
      return
    end
    local ok, result = InboxTask.addTaskToJournal(payload.input)
    if ok then
      editor.flashNotification("Added inbox task to " .. result)
    else
      editor.flashNotification("Failed to add task: " .. tostring(result), "error")
    end
  end
end
```

### Styles

```space-style
/* Inbox task capture dialog */
.sb-inbox-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.sb-inbox-card {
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

.sb-inbox-header {
  font-size: 1.1em;
  font-weight: bold;
  margin-bottom: 4px;
  color: var(--modal-header-label-color, #000);
}

.sb-inbox-subheader {
  font-size: 0.85em;
  margin-bottom: 12px;
  opacity: 0.7;
}

.sb-inbox-label {
  display: block;
  font-size: 0.8em;
  margin-top: 10px;
  margin-bottom: 4px;
  opacity: 0.8;
}

.sb-inbox-input {
  width: 100%;
  box-sizing: border-box;
  padding: 6px;
  border-radius: 4px;
  border: 1px solid var(--modal-border-color, #ccc);
  background: var(--modal-help-background-color, #f5f5f5);
  color: var(--modal-color, #000);
  font-family: var(--ui-font, sans-serif);
}

.sb-inbox-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 15px;
}

.sb-inbox-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-family: var(--ui-font, sans-serif);
}

.sb-inbox-btn-cancel {
  background: var(--modal-help-background-color, #eee);
  color: var(--modal-color, #000);
}

.sb-inbox-btn-submit {
  background: var(--ui-accent-color, #0066cc);
  color: #fff;
}
```