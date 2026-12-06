---
name: "Library/Dklawren/Calendar"
tags: meta/library
---

## Calendar

Shows events from private ICS feeds (Google Calendar "Secret address in iCal format") on journal pages.

- Config: `config.set("calendar", { timezone = "America/New_York", feeds = { { name = "...", url = "..." } } })` in CONFIG.md. Feed URLs are secrets: never write them to a page or log.
- Cache: [[Calendar/cache]] holds the fetched events (trimmed to roughly -30 to +90 days, recurring series kept whole). Written only by `Calendar: Refresh`.
- Use: `${Calendar.forDate("2026-12-05")}` returns a markdown list. All-day events come first, then timed events sorted by start.
- Command `Calendar: Refresh` fetches all feeds and reminders, rewrites both caches, and, when today's journal page is open, replaces its `## Schedule` and `## Reminders` sections. Journals of other days are never rewritten: they keep the snapshot of their own day, which the caches can no longer rebuild. On other pages, live widgets re-render instead.
- Event text is markdown-escaped (including `$`), so a title such as `${...}` from someone else's invite is never run as Lua when it is written into a page.
- Reminders: `${Calendar.remindersForDate("2026-12-05")}` lists open VTODOs from a CalDAV collection (e.g. Radicale synced by Tasks.org), with an Overdue group on today's date. Config: `reminders = { url, username, password }` in the `calendar` table. Journal pages use it, so each keeps a record of its day.
- Reminders widget: `${Calendar.remindersWidget(Calendar.today())}` is the same list, live, with Done buttons. Use it on a working page such as Today. It shows the cache's current state, so it is not a record of past days.
- Done buttons: each reminder's current instance has a **Done** button. A repeating reminder moves to its next occurrence after its current DUE (as Tasks.org does), any other is marked COMPLETED. Only the changed properties are rewritten, and the save is refused if the reminder changed elsewhere since it was read (ETag). Each to-do must be stored as `<UID>.ics` in the collection, as Tasks.org's sync does. Repeats with COUNT, or rules this page cannot expand, are refused with a message.
- Inbox: `Calendar.inboxItems()` returns the open to-dos of a CalDAV capture list (e.g. Tasks.org's "Inbox"), read live, as rows `{ uid, summary, description, due }`. `Calendar.removeInboxItem(uid)` deletes one once it is filed elsewhere; agents triaging the inbox call both through the Lua API. Config: `inbox = { url, username, password }` in the `calendar` table.
- Supported recurrence: DAILY (BYDAY), WEEKLY (BYDAY, WKST), MONTHLY (BYMONTHDAY, BYDAY with ordinals), YEARLY (BYMONTH, plus BYMONTHDAY or BYDAY with ordinals when BYMONTH is given), INTERVAL, COUNT, UNTIL, EXDATE, RECURRENCE-ID overrides. Other rules are skipped, and a note names them under the list.
- Time zones: Space Lua has no tz database, so the `Calendar.zones` table below defines offsets and US/EU DST rules. An unknown TZID is shown as if it were in the target zone, with a note.
- Tests: see the Tests section at the end of this page.

### Example Config
```lua
config.set("calendar", {
  timezone = "America/New_York",
  feeds = {
    { name = "Personal", url = "https://calendar.google.com/calendar/ical/.../basic.ics" },
    { name = "Work", url = "https://calendar.google.com/calendar/ical/.../basic.ics" },
  },
  -- Optional, CalDAV to-do collections:
  reminders = { url = "https://dav.example.com/user/<reminders-id>/", username = "...", password = "..." },
  inbox = { url = "https://dav.example.com/user/<inbox-id>/", username = "...", password = "..." },
})
```

### Core: dates, time zones, ICS parsing, recurrence

Pure functions only (no space, network or editor access), so they can be tested with sample ICS text.

```space-lua
-- priority: 10
Calendar = Calendar or {}

local DAY = 86400

local function fdiv(a, b) return math.floor(a / b) end
local function mod(a, b) return a - math.floor(a / b) * b end

-- Days since 1970-01-01 (proleptic Gregorian, Howard Hinnant's algorithm)
function Calendar.daysFromCivil(y, m, d)
  if m <= 2 then y = y - 1 end
  local era = fdiv(y, 400)
  local yoe = y - era * 400
  local doy = fdiv(153 * mod(m + 9, 12) + 2, 5) + d - 1
  local doe = yoe * 365 + fdiv(yoe, 4) - fdiv(yoe, 100) + doy
  return era * 146097 + doe - 719468
end

function Calendar.civilFromDays(z)
  z = z + 719468
  local era = fdiv(z, 146097)
  local doe = z - era * 146097
  local yoe = fdiv(doe - fdiv(doe, 1460) + fdiv(doe, 36524) - fdiv(doe, 146096), 365)
  local doy = doe - (365 * yoe + fdiv(yoe, 4) - fdiv(yoe, 100))
  local mp = fdiv(5 * doy + 2, 153)
  local d = doy - fdiv(153 * mp + 2, 5) + 1
  local m = mp < 10 and mp + 3 or mp - 9
  local y = yoe + era * 400
  if m <= 2 then y = y + 1 end
  return y, m, d
end

-- "2026-12-05" -> day number
function Calendar.dayFromDate(dateStr)
  local y, m, d = dateStr:match("^(%d%d%d%d)%-(%d%d)%-(%d%d)$")
  if not y then error("Calendar: expected a YYYY-MM-DD date, got " .. tostring(dateStr)) end
  return Calendar.daysFromCivil(tonumber(y), tonumber(m), tonumber(d))
end

-- 0 = Monday ... 6 = Sunday (1970-01-01 was a Thursday)
local function weekday(day) return mod(day + 3, 7) end

local function daysInMonth(y, m)
  if m == 12 then return 31 end
  return Calendar.daysFromCivil(y, m + 1, 1) - Calendar.daysFromCivil(y, m, 1)
end

-- Day number of the n-th weekday wd in a month (n < 0 counts from the end); nil if absent
local function nthWeekday(y, m, wd, n)
  local first = Calendar.daysFromCivil(y, m, 1)
  local dim = daysInMonth(y, m)
  local d
  if n > 0 then
    d = first + mod(wd - weekday(first), 7) + (n - 1) * 7
  else
    local last = first + dim - 1
    d = last - mod(weekday(last) - wd, 7) + (n + 1) * 7
  end
  if d < first or d >= first + dim then return nil end
  return d
end

-- ---------- Time zones ----------
-- offset: standard UTC offset in hours. dst: "us" (2nd Sun Mar - 1st Sun Nov, 02:00 local)
-- or "eu" (last Sun Mar - last Sun Oct, 01:00 UTC).
local US_EAST = { offset = -5, dst = "us" }
local US_CENTRAL = { offset = -6, dst = "us" }
local US_MOUNTAIN = { offset = -7, dst = "us" }
local US_PACIFIC = { offset = -8, dst = "us" }
local UK = { offset = 0, dst = "eu" }
local CET = { offset = 1, dst = "eu" }
local UTC = { offset = 0 }

Calendar.zones = {
  ["UTC"] = UTC, ["Etc/UTC"] = UTC, ["GMT"] = UTC, ["Etc/GMT"] = UTC,
  ["America/New_York"] = US_EAST, ["America/Toronto"] = US_EAST, ["America/Detroit"] = US_EAST,
  ["US/Eastern"] = US_EAST, ["Eastern Standard Time"] = US_EAST,
  ["America/Chicago"] = US_CENTRAL, ["US/Central"] = US_CENTRAL, ["Central Standard Time"] = US_CENTRAL,
  ["America/Denver"] = US_MOUNTAIN, ["US/Mountain"] = US_MOUNTAIN, ["Mountain Standard Time"] = US_MOUNTAIN,
  ["America/Phoenix"] = { offset = -7 },
  ["America/Los_Angeles"] = US_PACIFIC, ["America/Vancouver"] = US_PACIFIC,
  ["US/Pacific"] = US_PACIFIC, ["Pacific Standard Time"] = US_PACIFIC,
  ["Europe/London"] = UK, ["Europe/Dublin"] = UK, ["GMT Standard Time"] = UK,
  ["Europe/Berlin"] = CET, ["Europe/Paris"] = CET, ["Europe/Amsterdam"] = CET,
  ["Europe/Brussels"] = CET, ["Europe/Madrid"] = CET, ["Europe/Rome"] = CET,
  ["Europe/Vienna"] = CET, ["Europe/Zurich"] = CET, ["Europe/Stockholm"] = CET,
  ["Europe/Oslo"] = CET, ["Europe/Copenhagen"] = CET, ["Europe/Prague"] = CET,
  ["Europe/Warsaw"] = CET, ["W. Europe Standard Time"] = CET,
  ["Asia/Kolkata"] = { offset = 5.5 }, ["Asia/Tokyo"] = { offset = 9 },
}

-- Zone table for a configured time zone name; errors when it is not in Calendar.zones
function Calendar.zone(tzName)
  local zone = Calendar.zones[tzName]
  if not zone then error("Calendar: time zone not supported: " .. tostring(tzName)) end
  return zone
end

-- UTC offset in seconds of a zone at a UTC instant
function Calendar.offsetAt(zone, utc)
  local std = math.floor(zone.offset * 3600)
  if not zone.dst then return std end
  local y = Calendar.civilFromDays(fdiv(utc + std, DAY))
  local startUtc, endUtc
  if zone.dst == "us" then
    startUtc = nthWeekday(y, 3, 6, 2) * DAY + 2 * 3600 - std
    endUtc = nthWeekday(y, 11, 6, 1) * DAY + 2 * 3600 - (std + 3600)
  else
    startUtc = nthWeekday(y, 3, 6, -1) * DAY + 3600
    endUtc = nthWeekday(y, 10, 6, -1) * DAY + 3600
  end
  if utc >= startUtc and utc < endUtc then return std + 3600 end
  return std
end

-- Wall-clock seconds (day * 86400 + seconds of day) in a zone -> UTC seconds.
-- As RFC 5545 requires, a time that occurs twice (DST end) is its first, daylight-time instance,
-- and a time skipped at DST start is read with the standard offset in force before the change.
function Calendar.wallToUtc(zone, wall)
  local std = math.floor(zone.offset * 3600)
  if zone.dst then
    local utc = wall - std - 3600
    if Calendar.offsetAt(zone, utc) == std + 3600 then return utc end
  end
  return wall - std
end

function Calendar.utcToWall(zone, utc)
  return utc + Calendar.offsetAt(zone, utc)
end

-- Day number -> "YYYY-MM-DD"
function Calendar.formatDate(day)
  local y, m, d = Calendar.civilFromDays(day)
  return string.format("%04d-%02d-%02d", y, m, d)
end

function Calendar.formatWall(wall, withDate)
  local secs = mod(wall, DAY)
  local hm = string.format("%02d:%02d", fdiv(secs, 3600), fdiv(mod(secs, 3600), 60))
  if not withDate then return hm end
  return Calendar.formatDate(fdiv(wall, DAY)) .. " " .. hm
end

-- ---------- ICS parsing ----------
-- One pass, so an escaped backslash followed by "n" stays a backslash and an "n"
local ICS_ESCAPES = { n = " ", N = " " }
local function unescapeText(v)
  return (v:gsub("\\(.)", function(c) return ICS_ESCAPES[c] or c end))
end

-- Position of the colon that starts a content line's value (colons in quoted params skipped)
local function valueColon(line)
  local colon = line:find(":", 1, true)
  if not colon then return nil end
  local quote = line:find('"', 1, true)
  if not quote or quote > colon then return colon end
  local inQuote = false
  for i = 1, #line do
    local c = line:sub(i, i)
    if c == '"' then
      inQuote = not inQuote
    elseif c == ":" and not inQuote then
      return i
    end
  end
  return nil
end

-- "NAME;P1=a;P2=\"b\":value" -> name, params, value
local function parseLine(line)
  local colon = valueColon(line)
  if not colon then return nil end
  local head = line:sub(1, colon - 1)
  local params = {}
  local name
  for part in head:gmatch("[^;]+") do
    if not name then
      name = part:upper()
    else
      local k, v = part:match("^([^=]+)=(.*)$")
      if k then params[k:upper()] = v:gsub('"', "") end
    end
  end
  return name, params, line:sub(colon + 1)
end

-- "20261205" / "20261205T090000" / "20261205T140000Z" -> date-time table
function Calendar.parseDateTime(value, params)
  local y, m, d = value:match("^(%d%d%d%d)(%d%d)(%d%d)")
  if not y then return nil end
  local dt = { day = Calendar.daysFromCivil(tonumber(y), tonumber(m), tonumber(d)), secs = 0 }
  local hh, mi, ss, z = value:match("T(%d%d)(%d%d)(%d%d)(Z?)")
  if not hh then
    dt.allDay = true
    return dt
  end
  dt.secs = tonumber(hh) * 3600 + tonumber(mi) * 60 + tonumber(ss)
  if z == "Z" then
    dt.utc = true
  else
    dt.tzid = params and params.TZID
  end
  return dt
end

-- "P1D", "PT1H30M", "-PT15M" -> seconds
local function parseDuration(v)
  local sign = v:sub(1, 1) == "-" and -1 or 1
  local datePart = v:match("P([^T]*)") or ""
  local timePart = v:match("T(.*)$") or ""
  local function n(s, unit) return tonumber(s:match("(%d+)" .. unit) or 0) end
  return sign * (n(datePart, "W") * 7 * DAY + n(datePart, "D") * DAY
    + n(timePart, "H") * 3600 + n(timePart, "M") * 60 + n(timePart, "S"))
end

-- Properties the parser reads, per component. With keepRaw only these lines are kept, so the
-- event cache never stores descriptions, attendees or conference details.
local KEEP_COMMON = {
  SUMMARY = true, LOCATION = true, UID = true, STATUS = true, RRULE = true, DTSTART = true,
  ["RECURRENCE-ID"] = true, EXDATE = true,
}
local KEEP = {
  VEVENT = { DTEND = true, DURATION = true },
  VTODO = { DUE = true, COMPLETED = true, PRIORITY = true, DESCRIPTION = true },
}

-- Parses every `kind` component ("VEVENT" or "VTODO") into a table.
-- With keepRaw, each item also carries its unfolded source lines in `raw`.
local function parseComponents(icsText, kind, keepRaw)
  local text = icsText:gsub("\r\n", "\n"):gsub("\r", "\n"):gsub("\n[ \t]", "")
  local beginLine, endLine, keep = "BEGIN:" .. kind, "END:" .. kind, KEEP[kind]
  local items = {}
  local cur, nested, raw
  for line in (text .. "\n"):gmatch("([^\n]*)\n") do
    if line == beginLine then
      cur, nested, raw = { exdates = {} }, 0, { line }
    elseif cur then
      if line == endLine then
        if keepRaw then
          raw[#raw + 1] = line
          cur.raw = table.concat(raw, "\n")
        end
        items[#items + 1] = cur
        cur = nil
      elseif line:sub(1, 6) == "BEGIN:" then
        nested = nested + 1
      elseif line:sub(1, 4) == "END:" then
        nested = nested - 1
      elseif nested == 0 then
        local name, params, value = parseLine(line)
        if keepRaw and (KEEP_COMMON[name] or keep[name]) then raw[#raw + 1] = line end
        if name == "SUMMARY" then cur.summary = unescapeText(value)
        elseif name == "LOCATION" then cur.location = unescapeText(value)
        elseif name == "DESCRIPTION" then cur.description = unescapeText(value)
        elseif name == "UID" then cur.uid = value
        elseif name == "STATUS" then cur.status = value:upper()
        elseif name == "PRIORITY" then cur.priority = tonumber(value)
        elseif name == "RRULE" then cur.rrule = value
        elseif name == "DTSTART" then cur.start = Calendar.parseDateTime(value, params)
        elseif name == "DTEND" then cur.finish = Calendar.parseDateTime(value, params)
        elseif name == "DUE" then cur.due = Calendar.parseDateTime(value, params)
        elseif name == "COMPLETED" then cur.completed = Calendar.parseDateTime(value, params)
        elseif name == "DURATION" then cur.duration = parseDuration(value)
        elseif name == "RECURRENCE-ID" then cur.recurrenceId = Calendar.parseDateTime(value, params)
        elseif name == "EXDATE" then
          for v in value:gmatch("[^,]+") do
            local dt = Calendar.parseDateTime(v, params)
            if dt then cur.exdates[#cur.exdates + 1] = dt end
          end
        end
      end
    end
  end
  return items
end

function Calendar.parseEvents(icsText, keepRaw) return parseComponents(icsText, "VEVENT", keepRaw) end
function Calendar.parseTodos(icsText, keepRaw) return parseComponents(icsText, "VTODO", keepRaw) end

-- A to-do is open unless it is completed or cancelled
function Calendar.isOpenTodo(todo)
  return not todo.completed and todo.status ~= "COMPLETED" and todo.status ~= "CANCELLED"
end

-- ---------- Recurrence expansion ----------
local WEEKDAYS = { MO = 0, TU = 1, WE = 2, TH = 3, FR = 4, SA = 5, SU = 6 }

-- "1,15,-1" -> { 1, 15, -1 }
local function numberList(s)
  local out = {}
  for item in s:gmatch("[^,]+") do out[#out + 1] = tonumber(item) end
  return out
end

local function parseRRule(s)
  local r = {}
  for k, v in s:gmatch("([^=;]+)=([^;]*)") do r[k:upper()] = v end
  local rule = {
    freq = r.FREQ,
    interval = tonumber(r.INTERVAL or "1") or 1,
    count = r.COUNT and tonumber(r.COUNT),
    untilDt = r.UNTIL and Calendar.parseDateTime(r.UNTIL, {}),
    wkst = WEEKDAYS[r.WKST or "MO"] or 0,
    unsupported = r.BYSETPOS or r.BYWEEKNO or r.BYYEARDAY or r.BYHOUR or r.BYMINUTE or r.BYSECOND,
  }
  if r.BYDAY then
    rule.byday = {}
    for item in r.BYDAY:gmatch("[^,]+") do
      local n, wd = item:match("^([+-]?%d*)(%a%a)$")
      if not wd or not WEEKDAYS[wd] then rule.unsupported = true break end
      rule.byday[#rule.byday + 1] = { n = tonumber(n), wd = WEEKDAYS[wd] }
    end
  end
  if r.BYMONTHDAY then rule.bymonthday = numberList(r.BYMONTHDAY) end
  if r.BYMONTH then
    rule.bymonth = numberList(r.BYMONTH)
    table.sort(rule.bymonth)
  end
  -- Flag every combination eachOccurrenceDay would get wrong, so it is noted instead of misshown
  local f = rule.freq
  local daily, weekly, yearly = f == "DAILY", f == "WEEKLY", f == "YEARLY"
  if not (daily or weekly or yearly or f == "MONTHLY") then rule.unsupported = true end
  if rule.bymonth and not yearly then rule.unsupported = true end
  if rule.bymonthday and (daily or weekly or rule.byday) then rule.unsupported = true end
  -- YEARLY BYDAY/BYMONTHDAY without BYMONTH apply to the whole year, not the start month
  if yearly and (rule.byday or rule.bymonthday) and not rule.bymonth then rule.unsupported = true end
  if (daily or weekly) and rule.byday then
    for _, b in ipairs(rule.byday) do if b.n then rule.unsupported = true end end
  end
  return rule
end

-- Candidate days in a month for MONTHLY/YEARLY rules, sorted
local function monthCandidates(y, m, rule, startDom)
  local first = Calendar.daysFromCivil(y, m, 1)
  local dim = daysInMonth(y, m)
  local out = {}
  if rule.bymonthday then
    for _, md in ipairs(rule.bymonthday) do
      if md < 0 then md = dim + md + 1 end
      if md >= 1 and md <= dim then out[#out + 1] = first + md - 1 end
    end
  elseif rule.byday then
    for _, b in ipairs(rule.byday) do
      if b.n then
        local d = nthWeekday(y, m, b.wd, b.n)
        if d then out[#out + 1] = d end
      else
        local d = first + mod(b.wd - weekday(first), 7)
        while d < first + dim do
          out[#out + 1] = d
          d = d + 7
        end
      end
    end
  elseif startDom <= dim then
    out[#out + 1] = first + startDom - 1
  end
  table.sort(out)
  return out
end

-- Calls visit(day) for each occurrence day (in the event's own wall-clock days), in order,
-- until visit returns false. fromDay lets uncounted rules skip ahead to the period holding it.
local function eachOccurrenceDay(rule, startDay, fromDay, visit)
  local interval = math.max(1, rule.interval)
  local canSkip = not rule.count
  local maxPeriods = 100000

  if rule.freq == "DAILY" then
    local k = canSkip and math.max(0, fdiv(fromDay - startDay, interval)) or 0
    local allowed
    if rule.byday then
      allowed = {}
      for _, b in ipairs(rule.byday) do allowed[b.wd] = true end
    end
    for _ = 1, maxPeriods do
      local d = startDay + k * interval
      if not allowed or allowed[weekday(d)] then
        if not visit(d) then return end
      elseif d > fromDay + 400 then
        return
      end
      k = k + 1
    end

  elseif rule.freq == "WEEKLY" then
    local offsets = {}
    for _, b in ipairs(rule.byday or { { wd = weekday(startDay) } }) do
      offsets[#offsets + 1] = mod(b.wd - rule.wkst, 7)
    end
    table.sort(offsets)
    local week0 = startDay - mod(weekday(startDay) - rule.wkst, 7)
    local step = 7 * interval
    local k = canSkip and math.max(0, fdiv(fromDay - week0, step)) or 0
    for _ = 1, maxPeriods do
      local ws = week0 + k * step
      for _, off in ipairs(offsets) do
        local d = ws + off
        if d >= startDay and not visit(d) then return end
      end
      k = k + 1
    end

  else -- MONTHLY / YEARLY
    local sy, sm, sd = Calendar.civilFromDays(startDay)
    local fy, fm = Calendar.civilFromDays(fromDay)
    local k = 0
    if canSkip then
      if rule.freq == "MONTHLY" then
        k = math.max(0, fdiv((fy * 12 + fm) - (sy * 12 + sm), interval))
      else
        k = math.max(0, fdiv(fy - sy, interval))
      end
    end
    for _ = 1, maxPeriods do
      local months = {}
      if rule.freq == "MONTHLY" then
        local total = sy * 12 + (sm - 1) + k * interval
        months[1] = { fdiv(total, 12), mod(total, 12) + 1 }
      else
        local y = sy + k * interval
        for _, m in ipairs(rule.bymonth or { sm }) do months[#months + 1] = { y, m } end
      end
      for _, ym in ipairs(months) do
        local y, m = ym[1], ym[2]
        local candidates = monthCandidates(y, m, rule, sd)
        if #candidates == 0 and Calendar.daysFromCivil(y, m, 1) > fromDay + 400 then return end
        for _, d in ipairs(candidates) do
          if d >= startDay and not visit(d) then return end
        end
      end
      k = k + 1
    end
  end
end

-- ---------- Selecting events for a day ----------
-- Unknown TZIDs fall back to the target zone; addIfOnDay notes them when such an event is shown
local function resolveZone(ctx, tzid)
  return (tzid and Calendar.zones[tzid]) or ctx.zone
end

-- Absolute start of a date-time: UTC seconds for timed values, day number for all-day values
local function toUtc(ctx, dt)
  local wall = dt.day * DAY + dt.secs
  if dt.utc then return wall end
  return Calendar.wallToUtc(resolveZone(ctx, dt.tzid), wall)
end

local function instanceKey(ctx, dt)
  if dt.allDay then return "D" .. dt.day end
  return "T" .. toUtc(ctx, dt)
end

-- Adds an event instance to the output, noting an unknown TZID only when its event is shown
local function emit(ctx, occ, item)
  ctx.out[#ctx.out + 1] = item
  if occ.tzid and not Calendar.zones[occ.tzid] then ctx.unknownZones[occ.tzid] = true end
end

local function addIfOnDay(ctx, ev, occ)
  if occ.allDay then
    local days = math.max(1, ev.durDays)
    if occ.day <= ctx.targetDay and ctx.targetDay < occ.day + days then
      emit(ctx, occ, {
        allDay = true, day = occ.day, uid = ev.uid,
        summary = ev.summary, location = ev.location, feed = ev.feed,
      })
    end
    return
  end
  local s = toUtc(ctx, occ)
  local e = s + math.max(ev.durSec, 1)
  if s < ctx.dayEnd and e > ctx.dayStart then
    emit(ctx, occ, {
      startUtc = s, endUtc = s + ev.durSec, day = occ.day, uid = ev.uid,
      summary = ev.summary, location = ev.location, feed = ev.feed,
    })
  end
end

local function prepare(ctx, ev)
  ev.durDays, ev.durSec = 1, 0
  if ev.finish and ev.start.allDay then
    ev.durDays = ev.finish.day - ev.start.day
  elseif ev.finish then
    ev.durSec = toUtc(ctx, ev.finish) - toUtc(ctx, ev.start)
  elseif ev.duration then
    ev.durSec = ev.duration
    ev.durDays = math.max(1, fdiv(ev.duration, DAY))
  end
end

local function expandSeries(ctx, ev, skipKeys)
  local rule = parseRRule(ev.rrule)
  if rule.unsupported then
    local untilDay = rule.untilDt and rule.untilDt.day
    local active = ev.start.day <= ctx.targetDay and (not untilDay or untilDay >= ctx.targetDay)
    if not active then return end
    ctx.unsupported[#ctx.unsupported + 1] = (ev.summary or "(no title)") .. " [" .. ev.rrule .. "]"
    return
  end
  local start = ev.start
  local exdates = {}
  for _, dt in ipairs(ev.exdates) do exdates[instanceKey(ctx, dt)] = true end

  local untilDay, untilUtc
  if rule.untilDt then
    if start.allDay or rule.untilDt.allDay then
      untilDay = rule.untilDt.day
    else
      untilUtc = toUtc(ctx, rule.untilDt)
    end
  end

  local spanDays = start.allDay and ev.durDays or (fdiv(ev.durSec, DAY) + 1)
  local fromDay = ctx.targetDay - spanDays - 2
  local count = 0
  eachOccurrenceDay(rule, start.day, fromDay, function(d)
    if d > ctx.targetDay + 1 then return false end
    local occ = { day = d, secs = start.secs, allDay = start.allDay, utc = start.utc, tzid = start.tzid }
    if untilDay and d > untilDay then return false end
    if untilUtc and toUtc(ctx, occ) > untilUtc then return false end
    count = count + 1
    if rule.count and count > rule.count then return false end
    local key = instanceKey(ctx, occ)
    if not exdates[key] and not skipKeys[key] then addIfOnDay(ctx, ev, occ) end
    return true
  end)
end

-- Sort order for instances: all-day ones first (or last), timed ones by start, ties by title
local function instanceOrder(allDayFirst)
  return function(a, b)
    if a.allDay ~= b.allDay then return (a.allDay == true) == allDayFirst end
    if not a.allDay and a.startUtc ~= b.startUtc then return a.startUtc < b.startUtc end
    return (a.summary or "") < (b.summary or "")
  end
end

-- events: parsed events (each may carry `feed`). allDayLast: sort all-day instances after timed ones.
-- Returns { events = sorted list, notes = list of strings }
function Calendar.eventsForDay(events, dateStr, tzName, allDayLast)
  local zone = Calendar.zone(tzName)
  local targetDay = Calendar.dayFromDate(dateStr)
  local ctx = {
    zone = zone, targetDay = targetDay,
    dayStart = Calendar.wallToUtc(zone, targetDay * DAY),
    dayEnd = Calendar.wallToUtc(zone, (targetDay + 1) * DAY),
    out = {}, unknownZones = {}, unsupported = {},
  }

  local overridden = {}
  for _, ev in ipairs(events) do
    if ev.recurrenceId and ev.uid then
      overridden[ev.uid] = overridden[ev.uid] or {}
      overridden[ev.uid][instanceKey(ctx, ev.recurrenceId)] = true
    end
  end

  for _, ev in ipairs(events) do
    if ev.start and ev.status ~= "CANCELLED" then
      prepare(ctx, ev)
      if ev.rrule and not ev.recurrenceId then
        expandSeries(ctx, ev, overridden[ev.uid or ""] or {})
      else
        addIfOnDay(ctx, ev, ev.start)
      end
    end
  end

  table.sort(ctx.out, instanceOrder(not allDayLast))

  local notes = {}
  for tzid in pairs(ctx.unknownZones) do
    notes[#notes + 1] = "Unknown time zone " .. tzid .. ", shown as " .. tzName .. " time"
  end
  for _, s in ipairs(ctx.unsupported) do
    notes[#notes + 1] = "Recurrence not supported, skipped: " .. s
  end
  table.sort(notes)
  return { events = ctx.out, notes = notes }
end

-- ---------- Reminders (VTODO) ----------
-- Tasks.org keeps one current instance per to-do: DUE (DTSTART when there is no DUE), rewritten
-- when the user completes a repeat. So DUE before the target day means overdue (shown once),
-- and RRULE is expanded forward from DUE only.
-- Returns { overdue = list, reminders = list (timed by time, then all-day), notes = list }.
-- overdueAsOf: "YYYY-MM-DD" of today; overdue is only computed when dateStr is that day.
function Calendar.remindersForDay(todos, dateStr, tzName, overdueAsOf)
  local zone = Calendar.zone(tzName)
  local targetDay = Calendar.dayFromDate(dateStr)
  local ctx = { zone = zone }
  local overdue, current, anchorDay = {}, {}, {}
  for _, t in ipairs(todos) do
    local anchor = t.due or t.start
    if anchor and Calendar.isOpenTodo(t) then
      local startUtc = not anchor.allDay and toUtc(ctx, anchor) or nil
      -- local wall-clock seconds; all-day items sort first on their day
      local wall = startUtc and Calendar.utcToWall(zone, startUtc) or anchor.day * DAY - 1
      local localDay = startUtc and fdiv(wall, DAY) or anchor.day
      if overdueAsOf == dateStr and localDay < targetDay then
        overdue[#overdue + 1] = {
          allDay = anchor.allDay, day = localDay, startUtc = startUtc, wall = wall,
          uid = t.uid, summary = t.summary, priority = t.priority,
        }
      else
        if t.uid then anchorDay[t.uid] = anchor.day end
        current[#current + 1] = {
          uid = t.uid, summary = t.summary, location = t.location, rrule = t.rrule,
          exdates = t.exdates, recurrenceId = t.recurrenceId, status = t.status, start = anchor,
        }
      end
    end
  end

  local result = Calendar.eventsForDay(current, dateStr, tzName, true)
  -- Only the instance at DUE is the to-do itself; later days show repeats not yet rolled to
  for _, r in ipairs(result.events) do r.current = r.uid ~= nil and anchorDay[r.uid] == r.day end
  table.sort(overdue, function(a, b)
    if a.wall ~= b.wall then return a.wall < b.wall end
    return (a.summary or "") < (b.summary or "")
  end)
  return { overdue = overdue, reminders = result.events, notes = result.notes }
end

-- ---------- Markdown ----------
-- Escape characters SilverBullet would read as tags, links, mentions, emphasis, strikethrough or
-- Lua expressions. `$` matters most: Refresh writes event text into the page, where `${...}` would run.
local function escapeMd(s)
  return (s:gsub("([\\#%[%]@*_`<>$~])", "\\%1"))
end

-- result: from eventsForDay. showFeed: prefix each line with its feed name
function Calendar.formatEvents(result, tzName, showFeed)
  local zone = Calendar.zone(tzName)
  local lines = {}
  for _, e in ipairs(result.events) do
    local when
    if e.allDay then
      when = "All day"
    else
      when = Calendar.formatWall(Calendar.utcToWall(zone, e.startUtc))
      if e.endUtc > e.startUtc then
        when = when .. "-" .. Calendar.formatWall(Calendar.utcToWall(zone, e.endUtc))
      end
    end
    local line = "- " .. when .. " "
    if showFeed and e.feed then line = line .. escapeMd(e.feed) .. ": " end
    line = line .. escapeMd(e.summary or "(no title)")
    if e.location and e.location ~= "" then line = line .. " (" .. escapeMd(e.location) .. ")" end
    lines[#lines + 1] = line
  end
  if #lines == 0 then lines[1] = "- No events" end
  for _, n in ipairs(result.notes) do lines[#lines + 1] = "- _Note: " .. escapeMd(n) .. "_" end
  return table.concat(lines, "\n")
end

-- Display rows for a remindersForDay result, shared by the markdown list and the live widget:
-- { overdue = rows, reminders = rows }, each row { when, summary, uid }. uid is set only where
-- the row can be completed: overdue items and a reminder's current instance, not later repeats.
function Calendar.reminderRows(result, tzName)
  local zone = Calendar.zone(tzName)
  local rows = { overdue = {}, reminders = {} }
  for _, o in ipairs(result.overdue) do
    rows.overdue[#rows.overdue + 1] = {
      when = o.allDay and Calendar.formatDate(o.day)
        or Calendar.formatWall(Calendar.utcToWall(zone, o.startUtc), true),
      summary = o.summary or "(no title)", uid = o.uid,
    }
  end
  for _, r in ipairs(result.reminders) do
    rows.reminders[#rows.reminders + 1] = {
      when = r.allDay and "All day" or Calendar.formatWall(Calendar.utcToWall(zone, r.startUtc)),
      summary = r.summary or "(no title)", uid = r.current and r.uid or nil,
    }
  end
  return rows
end

-- result: from remindersForDay. Overdue group first, then timed reminders by time, then all-day.
function Calendar.formatReminders(result, tzName)
  local rows = Calendar.reminderRows(result, tzName)
  local lines = {}
  if #rows.overdue > 0 then
    lines[#lines + 1] = "- **Overdue**"
    for _, o in ipairs(rows.overdue) do lines[#lines + 1] = "  - " .. o.when .. " " .. escapeMd(o.summary) end
  end
  for _, r in ipairs(rows.reminders) do lines[#lines + 1] = "- " .. r.when .. " " .. escapeMd(r.summary) end
  if #lines == 0 then lines[1] = "- No reminders" end
  for _, n in ipairs(result.notes) do lines[#lines + 1] = "- _Note: " .. escapeMd(n) .. "_" end
  return table.concat(lines, "\n")
end

-- ---------- Completing reminders ----------
-- Date-time table -> ICS value: "20261207", "20261207T093001" or "20261207T143001Z"
function Calendar.formatIcsDateTime(dt)
  local y, m, d = Calendar.civilFromDays(dt.day)
  local s = string.format("%04d%02d%02d", y, m, d)
  if dt.allDay then return s end
  s = s .. string.format("T%02d%02d%02d", fdiv(dt.secs, 3600), fdiv(mod(dt.secs, 3600), 60), mod(dt.secs, 60))
  return dt.utc and s .. "Z" or s
end

-- Next instance of a repeating to-do, the way Tasks.org rolls it: the first occurrence after the
-- current DUE (DTSTART when there is no DUE), same time of day and zone.
-- Returns the new date-time, or nil when the series has ended (UNTIL passed): complete it then.
-- Returns nil, reason when the rule cannot be rolled here.
function Calendar.nextDue(todo)
  local anchor = todo.due or todo.start
  if not (anchor and todo.rrule) then return nil, "not a repeating to-do" end
  local rule = parseRRule(todo.rrule)
  -- COUNT cannot be tracked: Tasks.org rewrites DUE and keeps no history of past instances
  if rule.unsupported or rule.count then return nil, "repeat rule not supported: " .. todo.rrule end
  local nextDay
  eachOccurrenceDay(rule, anchor.day, anchor.day + 1, function(d)
    if d <= anchor.day then return true end
    nextDay = d
    return false
  end)
  if not nextDay or (rule.untilDt and nextDay > rule.untilDt.day) then return nil end
  return { day = nextDay, secs = anchor.secs, allDay = anchor.allDay, utc = anchor.utc, tzid = anchor.tzid }
end

-- Rewrites a reminder's ICS resource (as served by CalDAV) to complete it. With nextDt the to-do
-- repeats: DUE moves to nextDt's day, and DTSTART moves by the same number of days. Without it
-- the to-do is marked COMPLETED. stamp ("YYYYMMDDTHHMMSSZ") goes into COMPLETED, LAST-MODIFIED and
-- DTSTAMP, and SEQUENCE is bumped when present. Every other line, its folding and the line ending
-- are kept as they are, so alarms and client-specific properties survive.
-- Errors unless the resource holds exactly one VTODO.
local SET_ORDER = { "STATUS", "COMPLETED", "PERCENT-COMPLETE", "LAST-MODIFIED", "DTSTAMP" }

function Calendar.completeTodoText(ics, stamp, nextDt)
  local eol = ics:find("\r\n", 1, true) and "\r\n" or "\n"
  -- Logical content lines: each group is a line plus its folded continuation lines
  local groups = {}
  local text = ics:gsub("\r\n", "\n"):gsub("\n+$", "")
  for line in (text .. "\n"):gmatch("([^\n]*)\n") do
    if line:match("^[ \t]") and #groups > 0 then
      table.insert(groups[#groups], line)
    else
      groups[#groups + 1] = { line }
    end
  end

  -- The VTODO's own properties (not those of a nested VALARM) and its END line
  local props, endIdx, todoCount, depth = {}, nil, 0, 0
  for i, g in ipairs(groups) do
    local line = g[1]
    if depth == 0 then
      if line == "BEGIN:VTODO" then todoCount, depth = todoCount + 1, 1 end
    elseif line:sub(1, 6) == "BEGIN:" then
      depth = depth + 1
    elseif line:sub(1, 4) == "END:" then
      depth = depth - 1
      if depth == 0 then endIdx = i end
    elseif depth == 1 then
      local colon = valueColon(line)
      if colon then
        local head = line:sub(1, colon - 1)
        props[#props + 1] = { i = i, head = head, name = head:match("^[^;]*"):upper(), value = line:sub(colon + 1) }
      end
    end
  end
  if todoCount ~= 1 then error("Calendar: expected one VTODO in the reminder, found " .. todoCount) end

  local set = { ["LAST-MODIFIED"] = stamp, DTSTAMP = stamp }
  local shiftDays
  if nextDt then
    -- Shift from the property the instance is anchored on: DUE, else DTSTART (as nextDue does)
    local anchor = {}
    for _, p in ipairs(props) do anchor[p.name] = anchor[p.name] or p end
    local old = anchor.DUE or anchor.DTSTART
    local oldDt = old and Calendar.parseDateTime(old.value)
    if not oldDt then error("Calendar: the reminder has no DUE to move") end
    shiftDays = nextDt.day - oldDt.day
  else
    set.STATUS, set.COMPLETED, set["PERCENT-COMPLETE"] = "COMPLETED", stamp, "100"
  end

  local replace, seen = {}, {}
  for _, p in ipairs(props) do
    seen[p.name] = true
    if set[p.name] then
      replace[p.i] = p.name .. ":" .. set[p.name]
    elseif p.name == "SEQUENCE" then
      replace[p.i] = "SEQUENCE:" .. ((tonumber(p.value) or 0) + 1)
    elseif shiftDays and (p.name == "DUE" or p.name == "DTSTART") then
      local dt = Calendar.parseDateTime(p.value)
      if dt then
        dt.day = dt.day + shiftDays
        replace[p.i] = p.head .. ":" .. Calendar.formatIcsDateTime(dt)
      end
    end
  end

  local out = {}
  for i, g in ipairs(groups) do
    if i == endIdx then
      for _, name in ipairs(SET_ORDER) do
        if set[name] and not seen[name] then out[#out + 1] = name .. ":" .. set[name] end
      end
    end
    if replace[i] then
      out[#out + 1] = replace[i]
    else
      for _, l in ipairs(g) do out[#out + 1] = l end
    end
  end
  return table.concat(out, eol) .. eol
end

-- ---------- Cache trimming ----------
-- Keeps events that can matter within [today - before, today + after] days.
function Calendar.trimEvents(events, todayDay, before, after)
  local lo, hi = todayDay - before, todayDay + after
  local kept = {}
  for _, ev in ipairs(events) do
    local keep = false
    if ev.start then
      if ev.rrule and not ev.recurrenceId then
        local u = parseRRule(ev.rrule).untilDt
        keep = ev.start.day <= hi and (not u or u.day >= lo - 1)
      else
        local endDay = ev.finish and ev.finish.day or ev.start.day
        local recDay = ev.recurrenceId and ev.recurrenceId.day or ev.start.day
        keep = (ev.start.day <= hi + 1 and endDay >= lo - 1) or (recDay >= lo - 1 and recDay <= hi + 1)
      end
    end
    if keep then kept[#kept + 1] = ev end
  end
  return kept
end
```

### Feeds, cache page, command

```space-style
.calendar-reminder-done {
  margin-left: 0.5em;
}
```

```space-lua
Calendar = Calendar or {}

Calendar.CACHE_PAGE = "Calendar/cache"
Calendar.REMINDERS_CACHE_PAGE = "Calendar/reminders-cache"
Calendar.SCHEDULE_HEADING = "## Schedule"
Calendar.REMINDERS_HEADING = "## Reminders"
Calendar.REMINDERS_CHANGED = "calendar:reminders-changed" -- event: the reminders cache was rewritten
Calendar.KEEP_DAYS_BEFORE = 30
Calendar.KEEP_DAYS_AFTER = 90

function Calendar.config()
  local cfg = config.get("calendar") or {}
  return {
    timezone = cfg.timezone or "America/New_York",
    feeds = cfg.feeds or {},
    reminders = cfg.reminders, -- { url, username, password } or nil
    inbox = cfg.inbox, -- { url, username, password } or nil
  }
end

local function nowWall(tzName)
  return Calendar.utcToWall(Calendar.zone(tzName), os.time())
end

-- Today's date ("YYYY-MM-DD") in the configured time zone
function Calendar.today()
  return Calendar.formatDate(math.floor(nowWall(Calendar.config().timezone) / 86400))
end

function Calendar.basicAuth(username, password)
  return "Basic " .. encoding.base64Encode(username .. ":" .. password)
end

-- Returns the ICS text, or nil and a reason. The reason never contains the URL or credentials.
function Calendar.fetchFeed(url, headers)
  local ok, resp = pcall(net.proxyFetch, url, { method = "GET", headers = headers or {} })
  if not ok or not resp then return nil, "network error" end
  if not resp.ok then return nil, "HTTP " .. tostring(resp.status) end
  if type(resp.body) ~= "string" or not resp.body:find("BEGIN:VCALENDAR", 1, true) then
    return nil, "response is not an ICS feed"
  end
  return resp.body
end

-- Cache page format, one block per source:
--   ## Feed: <name>
--   Status: <ok | unavailable (reason)>
--   Fetched: <YYYY-MM-DD HH:MM of last successful fetch, or never>
--   ```ics
--   BEGIN:VEVENT ... END:VEVENT
--   ```
-- The closing fence always follows a newline (an empty block is "```ics\n\n```"), and ICS property
-- lines never start with backticks, so backticks inside an event title cannot end the block early.
function Calendar.formatCache(title, refreshed, entries)
  local parts = {
    "# " .. title,
    "Written by `Calendar: Refresh` ([[Library/Dklawren/Calendar]]). Do not edit by hand.",
    "",
    "Last refreshed: " .. refreshed,
    "",
  }
  for _, e in ipairs(entries) do
    parts[#parts + 1] = "## Feed: " .. e.name
    parts[#parts + 1] = "Status: " .. e.status
    parts[#parts + 1] = "Fetched: " .. e.fetched
    parts[#parts + 1] = "```ics\n" .. (e.ics:gsub("\n+$", "")) .. "\n```"
    parts[#parts + 1] = ""
  end
  return table.concat(parts, "\n")
end

function Calendar.parseCache(text)
  local cache = { refreshed = text:match("\nLast refreshed: ([^\n]*)"), feeds = {}, order = {} }
  for name, status, fetched, ics in text:gmatch("## Feed: ([^\n]*)\nStatus: ([^\n]*)\nFetched: ([^\n]*)\n```ics\n(.-)\n```") do
    cache.feeds[name] = { status = status, fetched = fetched, ics = ics }
    cache.order[#cache.order + 1] = name
  end
  return cache
end

function Calendar.readCache(page)
  page = page or Calendar.CACHE_PAGE
  if not space.pageExists(page) then return nil end
  return Calendar.parseCache(space.readPage(page))
end

local function writeCache(page, title, refreshed, entries)
  space.writePage(page, Calendar.formatCache(title, refreshed, entries))
end

-- Fetches one source. toCache(body) returns the text to cache and a count label.
-- On failure the previous cached entry is kept. Returns the cache entry and a summary.
local function fetchEntry(name, url, headers, previous, now, toCache)
  local body, err = Calendar.fetchFeed(url, headers)
  if body then
    local ics, label = toCache((body:gsub("\r\n", "\n")))
    return { name = name, status = "ok", fetched = now, ics = ics }, name .. " " .. label
  end
  local prev = previous and previous.feeds[name]
  local status = "unavailable (" .. err .. ")"
  return {
    name = name, status = status,
    fetched = prev and prev.fetched or "never", ics = prev and prev.ics or "",
  }, name .. " " .. status
end

-- Fetches the calendar feeds into Calendar.CACHE_PAGE, trimmed to the keep window.
function Calendar.refreshEvents(cfg, now, todayDay)
  if #cfg.feeds == 0 then return "no feeds configured (calendar.feeds in CONFIG)" end
  local previous = Calendar.readCache(Calendar.CACHE_PAGE)
  local entries, summary = {}, {}
  for _, feed in ipairs(cfg.feeds) do
    local entry, line = fetchEntry(feed.name or "Calendar", feed.url, nil, previous, now, function(body)
      local events = Calendar.trimEvents(Calendar.parseEvents(body, true), todayDay,
        Calendar.KEEP_DAYS_BEFORE, Calendar.KEEP_DAYS_AFTER)
      local raws = {}
      for _, ev in ipairs(events) do raws[#raws + 1] = ev.raw end
      return table.concat(raws, "\n"), #events .. " events"
    end)
    entries[#entries + 1], summary[#summary + 1] = entry, line
  end
  writeCache(Calendar.CACHE_PAGE, "Calendar cache", now .. " " .. cfg.timezone, entries)
  return table.concat(summary, ", ")
end

-- Fetches the reminders collection (one ICS file, Basic auth) into Calendar.REMINDERS_CACHE_PAGE.
function Calendar.refreshReminders(cfg, now)
  local r = cfg.reminders
  if not r or not r.url then return nil end
  local headers = { Authorization = Calendar.basicAuth(r.username or "", r.password or "") }
  local previous = Calendar.readCache(Calendar.REMINDERS_CACHE_PAGE)
  local entry, line = fetchEntry("Reminders", r.url, headers, previous, now, function(body)
    local raws = {}
    for _, t in ipairs(Calendar.parseTodos(body, true)) do
      if Calendar.isOpenTodo(t) then raws[#raws + 1] = t.raw end
    end
    return table.concat(raws, "\n"), #raws .. " open"
  end)
  writeCache(Calendar.REMINDERS_CACHE_PAGE, "Reminders cache", now .. " " .. cfg.timezone, { entry })
  event.dispatch(Calendar.REMINDERS_CHANGED)
  return line
end

-- Refreshes every configured source. Returns a one-line summary.
function Calendar.refresh()
  local cfg = Calendar.config()
  local wall = nowWall(cfg.timezone)
  local now = Calendar.formatWall(wall, true)
  local summary = { Calendar.refreshEvents(cfg, now, math.floor(wall / 86400)) }
  summary[#summary + 1] = Calendar.refreshReminders(cfg, now)
  return "Calendar: " .. table.concat(summary, ", ")
end

-- Markdown list of events for a date ("YYYY-MM-DD"), read from the cache page only.
function Calendar.forDate(dateStr)
  local cfg = Calendar.config()
  local cache = Calendar.readCache()
  if not cache or #cache.order == 0 then
    return "- No calendar data yet. Run the command **Calendar: Refresh**."
  end
  local events = {}
  for _, name in ipairs(cache.order) do
    for _, ev in ipairs(Calendar.parseEvents(cache.feeds[name].ics)) do
      ev.feed = name
      events[#events + 1] = ev
    end
  end
  local result = Calendar.eventsForDay(events, dateStr, cfg.timezone)
  local out = Calendar.formatEvents(result, cfg.timezone, #cache.order > 1)
  for _, name in ipairs(cache.order) do
    local f = cache.feeds[name]
    if f.status ~= "ok" then
      local data = f.fetched == "never" and "no cached events" or ("events from " .. f.fetched)
      out = out .. "\n- _" .. name .. " " .. f.status .. ", " .. data .. "_"
    end
  end
  return out .. "\n\n_Calendar refreshed " .. (cache.refreshed or "never") .. "_"
end

-- Reminders for a date, read from the reminders cache only. Returns { result, stale, footer },
-- or nil and a markdown line saying why there is nothing to show.
local function loadReminders(dateStr, cfg)
  if not cfg.reminders then return nil, "- Reminders not configured (calendar.reminders in CONFIG)" end
  local cache = Calendar.readCache(Calendar.REMINDERS_CACHE_PAGE)
  local feed = cache and cache.feeds["Reminders"]
  if not feed then return nil, "- No reminder data yet. Run the command **Calendar: Refresh**." end
  local stale
  if feed.status ~= "ok" then
    local data = feed.fetched == "never" and "no cached reminders" or ("data from " .. feed.fetched)
    stale = "Stale: reminders " .. feed.status .. ", " .. data
  end
  return {
    result = Calendar.remindersForDay(Calendar.parseTodos(feed.ics), dateStr, cfg.timezone, Calendar.today()),
    stale = stale,
    footer = "Reminders refreshed " .. (cache.refreshed or "never"),
  }
end

-- Markdown list of reminders for a date ("YYYY-MM-DD"). On today's date it also lists overdue
-- reminders. A static snapshot: use Calendar.remindersWidget for one with Done buttons.
function Calendar.remindersForDate(dateStr)
  local cfg = Calendar.config()
  local loaded, message = loadReminders(dateStr, cfg)
  if not loaded then return message end
  local out = Calendar.formatReminders(loaded.result, cfg.timezone)
  if loaded.stale then out = out .. "\n- _" .. loaded.stale .. "_" end
  return out .. "\n\n_" .. loaded.footer .. "_"
end

-- ---------- Completing reminders (CalDAV write) ----------
-- Percent-encodes a UID for use as a file name in the collection URL
local function urlEncode(s)
  return (s:gsub("[^%w%-%._~]", function(c) return string.format("%%%02X", string.byte(c)) end))
end

-- URL of the to-do with this UID in collection r, stored as <UID>.ics as Tasks.org's sync does
local function todoUrl(r, uid)
  return (r.url:gsub("/*$", "/")) .. urlEncode(uid) .. ".ics"
end

-- One request to the reminders server, or nil on a network error. A body is sent as UTF-8 bytes
-- with an explicit Content-Length: SilverBullet's proxy streams request bodies (chunked transfer
-- encoding), and servers that size the body from Content-Length, such as Radicale, read it as empty.
local function caldavRequest(r, method, url, headers, body)
  local h = { Authorization = Calendar.basicAuth(r.username or "", r.password or "") }
  for k, v in pairs(headers or {}) do h[k] = v end
  local bytes
  if body then
    bytes = encoding.utf8Encode(body)
    h["Content-Length"] = tostring(bytes.length)
  end
  local ok, resp = pcall(net.proxyFetch, url, { method = method, headers = h, body = bytes })
  if ok then return resp end
  return nil
end

local function succeeded(resp) return resp ~= nil and resp.status >= 200 and resp.status < 300 end
local function failure(resp) return resp and ("HTTP " .. tostring(resp.status)) or "network error" end

-- Completes the reminder with this UID on the CalDAV server: a repeating one moves to its next
-- due date (Calendar.nextDue), any other is marked completed. The write is conditional on the
-- ETag just read (If-Match), so a change made meanwhile on another device is never overwritten.
-- Refreshes the reminders cache afterwards. Returns ok, message; the message never contains the
-- URL or credentials. Assumes each to-do is stored as <UID>.ics, as Tasks.org's sync does.
function Calendar.completeReminder(uid)
  local cfg = Calendar.config()
  local r = cfg.reminders
  if not (r and r.url) then return false, "reminders not configured" end
  local url = todoUrl(r, uid)
  local now = Calendar.formatWall(nowWall(cfg.timezone), true)

  local got = caldavRequest(r, "GET", url)
  if not succeeded(got) then return false, "could not read the reminder (" .. failure(got) .. ")" end
  local etag = got.headers and got.headers.etag
  if not etag then return false, "the server sent no ETag, so the reminder cannot be changed safely" end
  local todos = Calendar.parseTodos(type(got.body) == "string" and got.body or "")
  if #todos ~= 1 then return false, "unexpected reminder data" end
  local todo = todos[1]
  if not Calendar.isOpenTodo(todo) then
    Calendar.refreshReminders(cfg, now)
    return false, "already completed on another device"
  end

  local nextDt, reason
  if todo.rrule then
    nextDt, reason = Calendar.nextDue(todo)
    if reason then return false, reason end
  end
  local t = os.time()
  local stamp = Calendar.formatIcsDateTime({ day = math.floor(t / 86400), secs = t % 86400, utc = true })
  local ok, newText = pcall(Calendar.completeTodoText, got.body, stamp, nextDt)
  if not ok then return false, tostring(newText) end

  local put = caldavRequest(r, "PUT", url,
    { ["Content-Type"] = "text/calendar; charset=utf-8", ["If-Match"] = etag }, newText)
  if put and put.status == 412 then
    Calendar.refreshReminders(cfg, now)
    return false, "changed on another device; the list is refreshed, try again"
  end
  if not succeeded(put) then return false, "could not save the reminder (" .. failure(put) .. ")" end
  Calendar.refreshReminders(cfg, now)
  return true, nextDt and ("next due " .. Calendar.formatDate(nextDt.day)) or "completed"
end

-- ---------- Inbox (CalDAV capture list) ----------
-- A to-do collection used as a capture inbox, such as Tasks.org's "Inbox" list. It is read live
-- (no cache page) by whoever triages it, and each item is removed once it is filed elsewhere.

-- Open to-dos in inbox ICS text as rows { uid, summary, description, due }, in server order.
-- due is "YYYY-MM-DD" (all-day), "YYYY-MM-DD HH:MM" (wall time; UTC converted to tzName), or nil.
function Calendar.inboxRows(icsText, tzName)
  local rows = {}
  for _, t in ipairs(Calendar.parseTodos(icsText)) do
    if t.uid and Calendar.isOpenTodo(t) then
      local due
      if t.due and t.due.allDay then
        due = Calendar.formatDate(t.due.day)
      elseif t.due then
        local wall = t.due.day * 86400 + t.due.secs
        if t.due.utc then wall = Calendar.utcToWall(Calendar.zone(tzName), wall) end
        due = Calendar.formatWall(wall, true)
      end
      rows[#rows + 1] = { uid = t.uid, summary = t.summary or "", description = t.description, due = due }
    end
  end
  return rows
end

-- Open inbox items, fetched from the server now. Returns rows (see Calendar.inboxRows), or nil and
-- a reason. The reason never contains the URL or credentials.
function Calendar.inboxItems()
  local cfg = Calendar.config()
  local r = cfg.inbox
  if not (r and r.url) then return nil, "inbox not configured (calendar.inbox in CONFIG)" end
  local resp = caldavRequest(r, "GET", r.url)
  if not succeeded(resp) then return nil, "could not read the inbox (" .. failure(resp) .. ")" end
  return Calendar.inboxRows((type(resp.body) == "string" and resp.body or ""):gsub("\r\n", "\n"), cfg.timezone)
end

-- Deletes the inbox item with this UID from the server, once it has been filed elsewhere.
-- Returns ok, message; the message never contains the URL or credentials.
function Calendar.removeInboxItem(uid)
  local r = Calendar.config().inbox
  if not (r and r.url) then return false, "inbox not configured (calendar.inbox in CONFIG)" end
  local resp = caldavRequest(r, "DELETE", todoUrl(r, uid))
  if succeeded(resp) then return true, "removed" end
  if not (resp and resp.status == 404) then return false, "could not remove (" .. failure(resp) .. ")" end
  -- Not at <UID>.ics: either already gone, or stored under another file name
  local items, reason = Calendar.inboxItems()
  if not items then return false, reason end
  for _, item in ipairs(items) do
    if item.uid == uid then return false, "stored under another file name; remove it in the app" end
  end
  return true, "already removed"
end

-- ---------- Reminders widget ----------
local function doneButton(uid)
  return dom.button {
    class = "calendar-reminder-done",
    title = "Mark done on the CalDAV server (a repeating reminder moves to its next date)",
    onclick = function()
      editor.flashNotification("Calendar: saving...")
      local ok, message = Calendar.completeReminder(uid)
      editor.flashNotification("Calendar: " .. message, ok and "info" or "error")
    end,
    "Done",
  }
end

-- Row text goes in with dom.text, so nothing in a reminder title is read as markdown or Lua
local function reminderItem(row)
  return dom.li { dom.text(row.when .. " " .. row.summary), row.uid and doneButton(row.uid) or false }
end

-- The reminders list for a date as DOM, with a Done button on each reminder that can be completed
function Calendar.remindersView(dateStr)
  local cfg = Calendar.config()
  local loaded, message = loadReminders(dateStr, cfg)
  if not loaded then return message end
  local rows = Calendar.reminderRows(loaded.result, cfg.timezone)
  local items = {}
  if #rows.overdue > 0 then
    local overdue = {}
    for _, row in ipairs(rows.overdue) do overdue[#overdue + 1] = reminderItem(row) end
    items[#items + 1] = dom.li { "**Overdue**", dom.ul { overdue } }
  end
  for _, row in ipairs(rows.reminders) do items[#items + 1] = reminderItem(row) end
  if #items == 0 then items[1] = dom.li { "No reminders" } end
  local notes = loaded.result.notes
  if loaded.stale then notes[#notes + 1] = loaded.stale end
  for _, note in ipairs(notes) do items[#items + 1] = dom.li { dom.em { dom.text("Note: " .. note) } } end
  return dom.div { class = "calendar-reminders", dom.ul { items }, dom.p { dom.em { dom.text(loaded.footer) } } }
end

-- Live reminders list for a date ("YYYY-MM-DD"), with Done buttons. Re-renders whenever the
-- reminders cache is rewritten (Refresh or a completed reminder).
function Calendar.remindersWidget(dateStr)
  return widget.new {
    content = function() return Calendar.remindersView(dateStr) end,
    refreshOn = { Calendar.REMINDERS_CHANGED },
  }
end

-- Replaces the body of the section under `heading` (up to the next # or ## heading).
-- Returns newText, found.
function Calendar.replaceSection(text, heading, body)
  local lines = {}
  for line in (text .. "\n"):gmatch("([^\n]*)\n") do lines[#lines + 1] = line end
  local startIdx
  for i, line in ipairs(lines) do
    if line == heading then startIdx = i break end
  end
  if not startIdx then return text, false end
  local endIdx = startIdx + 1
  while endIdx <= #lines and not lines[endIdx]:match("^##?%s") do endIdx = endIdx + 1 end

  local out = {}
  for i = 1, startIdx do out[#out + 1] = lines[i] end
  out[#out + 1] = body
  if endIdx <= #lines then out[#out + 1] = "" end
  for i = endIdx, #lines do out[#out + 1] = lines[i] end
  return table.concat(out, "\n"), true
end

command.define {
  name = "Calendar: Refresh",
  run = function()
    editor.flashNotification("Calendar: refreshing...")
    local summary = Calendar.refresh()
    -- A journal keeps a snapshot of its day's Schedule and Reminders. Only today's journal is
    -- rewritten: the caches no longer hold what an earlier day showed (events older than
    -- KEEP_DAYS_BEFORE, reminders completed since), so rewriting it would erase its record.
    local date = editor.getCurrentPage():match("^Journal/(%d%d%d%d%-%d%d%-%d%d)$")
    local updated = 0
    if date and date == Calendar.today() then
      local text = editor.getText()
      for _, section in ipairs({
        { Calendar.SCHEDULE_HEADING, Calendar.forDate },
        { Calendar.REMINDERS_HEADING, Calendar.remindersForDate },
      }) do
        local newText, found = Calendar.replaceSection(text, section[1], section[2](date))
        if found then text, updated = newText, updated + 1 end
      end
      if updated > 0 then
        editor.setText(text)
        summary = summary .. "; updated " .. updated .. " section(s) on this page"
      end
    elseif date then
      summary = summary .. "; this journal is not today's, so its snapshot was kept"
    end
    -- setText re-renders the page; otherwise live widgets need a nudge to re-read the caches
    if updated == 0 then codeWidget.refreshAll() end
    editor.flashNotification(summary)
  end
}
```

### Tests

Tests for the functions above, run against sample ICS text. They use only pure functions (parsing, recurrence, formatting, inbox rows, rolling reminders forward with `nextDue` and `completeTodoText`, and the text helpers `formatCache`, `parseCache` and `replaceSection`), so they never touch the network or write a page.

Results render below every time this page loads. Each line is PASS or FAIL. A FAIL shows the expected and actual output, with lines joined by " / ".

${Calendar.runTests()}

```space-lua
Calendar = Calendar or {}

local TZ = "America/New_York"

local function wrap(vevents)
  return "BEGIN:VCALENDAR\r\nVERSION:2.0\r\n" .. vevents .. "END:VCALENDAR\r\n"
end

local SINGLE = wrap([[
BEGIN:VEVENT
UID:single@test
DTSTART:20261205T140000Z
DTEND:20261205T150000Z
SUMMARY:Dentist #teeth
LOCATION:Main St\, Suite 2
DESCRIPTION:should not appear
BEGIN:VALARM
TRIGGER:-PT10M
SUMMARY:alarm summary should be ignored
END:VALARM
END:VEVENT
]])

local ALL_DAY = wrap([[
BEGIN:VEVENT
UID:allday@test
DTSTART;VALUE=DATE:20261205
DTEND;VALUE=DATE:20261206
SUMMARY:Holiday
END:VEVENT
BEGIN:VEVENT
UID:timed@test
DTSTART;TZID=America/New_York:20261205T080000
DTEND;TZID=America/New_York:20261205T083000
SUMMARY:Breakfast
END:VEVENT
]])

-- Thursdays and Saturdays 09:30 New York time, 28 Nov cancelled,
-- 3 Dec instance moved to 5 Dec 16:00
local WEEKLY = wrap([[
BEGIN:VEVENT
UID:weekly@test
DTSTART;TZID=America/New_York:20261001T093000
DTEND;TZID=America/New_York:20261001T100000
RRULE:FREQ=WEEKLY;BYDAY=TH,SA
EXDATE;TZID=America/New_York:20261128T093000
SUMMARY:Standup
END:VEVENT
BEGIN:VEVENT
UID:weekly@test
RECURRENCE-ID;TZID=America/New_York:20261203T093000
DTSTART;TZID=America/New_York:20261205T160000
DTEND;TZID=America/New_York:20261205T163000
SUMMARY:Standup (moved)
END:VEVENT
]])

local MORE_RULES = wrap([[
BEGIN:VEVENT
UID:monthly@test
DTSTART;TZID=Europe/Berlin:20260105T170000
DTEND;TZID=Europe/Berlin:20260105T180000
RRULE:FREQ=MONTHLY;BYDAY=1SA
SUMMARY:Berlin call
END:VEVENT
BEGIN:VEVENT
UID:yearly@test
DTSTART;VALUE=DATE:19901205
DTEND;VALUE=DATE:19901206
RRULE:FREQ=YEARLY
SUMMARY:Birthday
END:VEVENT
BEGIN:VEVENT
UID:count@test
DTSTART;TZID=America/New_York:20261201T080000
DTEND;TZID=America/New_York:20261201T083000
RRULE:FREQ=DAILY;COUNT=3
SUMMARY:Three mornings
END:VEVENT
BEGIN:VEVENT
UID:until@test
DTSTART;TZID=America/New_York:20261101T120000
DTEND;TZID=America/New_York:20261101T130000
RRULE:FREQ=DAILY;INTERVAL=2;UNTIL=20261205T045959Z
SUMMARY:Every other day
END:VEVENT
]])

local NOTES = wrap([[
BEGIN:VEVENT
UID:zone@test
DTSTART;TZID=Mars/Olympus:20261205T120000
DTEND;TZID=Mars/Olympus:20261205T130000
SUMMARY:Unknown zone
END:VEVENT
BEGIN:VEVENT
UID:setpos@test
DTSTART:20260101T170000Z
RRULE:FREQ=MONTHLY;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
SUMMARY:Last weekday
END:VEVENT
BEGIN:VEVENT
UID:cancelled@test
DTSTART:20261205T200000Z
STATUS:CANCELLED
SUMMARY:Cancelled
END:VEVENT
]])

-- Rules eachOccurrenceDay cannot expand correctly: they must be noted, not misshown
local MISREAD_RULES = wrap([[
BEGIN:VEVENT
UID:bymonthday-daily@test
DTSTART:20261101T140000Z
RRULE:FREQ=DAILY;BYMONTHDAY=1
SUMMARY:First of month
END:VEVENT
BEGIN:VEVENT
UID:yearly-byday@test
DTSTART:20260105T140000Z
RRULE:FREQ=YEARLY;BYDAY=MO
SUMMARY:Mondays
END:VEVENT
]])

-- Escaped backslash before "n", a Lua expression and strikethrough in a title
local ESCAPES = wrap([[
BEGIN:VEVENT
UID:escapes@test
DTSTART:20261205T140000Z
SUMMARY:C:\\new ${1+1} ~~x~~
END:VEVENT
]])

-- { name, ics, date, expected markdown }
local CASES = {
  { "single event, UTC converted, markdown escaped", SINGLE, "2026-12-05",
    "- 09:00-10:00 Dentist \\#teeth (Main St, Suite 2)" },
  { "single event, other day", SINGLE, "2026-12-06", "- No events" },
  { "all-day first, then timed", ALL_DAY, "2026-12-05",
    "- All day Holiday\n- 08:00-08:30 Breakfast" },
  { "all-day event ends at DTEND (exclusive)", ALL_DAY, "2026-12-06", "- No events" },
  { "weekly BYDAY, normal Thursday", WEEKLY, "2026-11-26", "- 09:30-10:00 Standup" },
  { "weekly EXDATE removes 28 Nov", WEEKLY, "2026-11-28", "- No events" },
  { "override removes original 3 Dec", WEEKLY, "2026-12-03", "- No events" },
  { "override shows on its new day, sorted", WEEKLY, "2026-12-05",
    "- 09:30-10:00 Standup\n- 16:00-16:30 Standup (moved)" },
  { "weekly keeps 09:30 before DST end", WEEKLY, "2026-10-29", "- 09:30-10:00 Standup" },
  { "weekly keeps 09:30 after DST end", WEEKLY, "2026-11-05", "- 09:30-10:00 Standup" },
  { "monthly 1SA in Berlin time, yearly all-day", MORE_RULES, "2026-12-05",
    "- All day Birthday\n- 11:00-12:00 Berlin call" },
  { "COUNT=3 includes the third day", MORE_RULES, "2026-12-03",
    "- 08:00-08:30 Three mornings\n- 12:00-13:00 Every other day" },
  { "COUNT=3 stops after the third day", MORE_RULES, "2026-12-04", "- No events" },
  { "UNTIL stops the series", MORE_RULES, "2026-12-05",
    "- All day Birthday\n- 11:00-12:00 Berlin call" },
  { "unknown zone and unsupported rule are noted, cancelled hidden", NOTES, "2026-12-05",
    "- 12:00-13:00 Unknown zone\n"
      .. "- _Note: Recurrence not supported, skipped: Last weekday \\[FREQ=MONTHLY;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1\\]_\n"
      .. "- _Note: Unknown time zone Mars/Olympus, shown as America/New\\_York time_" },
  { "DAILY BYMONTHDAY and YEARLY BYDAY without BYMONTH are noted", MISREAD_RULES, "2026-12-05",
    "- No events\n"
      .. "- _Note: Recurrence not supported, skipped: First of month \\[FREQ=DAILY;BYMONTHDAY=1\\]_\n"
      .. "- _Note: Recurrence not supported, skipped: Mondays \\[FREQ=YEARLY;BYDAY=MO\\]_" },
  { "title unescaped once, then $ and ~ escaped", ESCAPES, "2026-12-05",
    "- 09:00 C:\\\\new \\${1+1} \\~\\~x\\~\\~" },
}

-- Reminders in Tasks.org's format: DUE only (no DTSTART), timed DUE with TZID and :01 seconds,
-- all-day DUE as VALUE=DATE, repeats rolled forward by rewriting DUE.
-- "Take statin pill" was completed on 6 Dec, so Tasks.org rolled its DUE to 7 Dec.
local TODOS = wrap([[
BEGIN:VTODO
UID:1001
DUE;TZID=America/New_York:20261207T093001
SUMMARY:Dentist call
END:VTODO
BEGIN:VTODO
UID:1002
DUE;VALUE=DATE:20261207
SUMMARY:Renew passport #admin
DESCRIPTION:Bring photos
END:VTODO
BEGIN:VTODO
UID:1003
DUE;TZID=America/New_York:20261207T210001
RRULE:FREQ=DAILY
SUMMARY:Take statin pill
END:VTODO
BEGIN:VTODO
UID:1004
DUE;TZID=America/New_York:20261207T090001
RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR
SUMMARY:Process inboxes
END:VTODO
BEGIN:VTODO
UID:1005
DUE;VALUE=DATE:20261207
STATUS:COMPLETED
COMPLETED:20261207T140000Z
SUMMARY:Completed task
END:VTODO
BEGIN:VTODO
UID:1006
DUE;VALUE=DATE:20261207
COMPLETED:20261207T140000Z
SUMMARY:Completed without status
END:VTODO
BEGIN:VTODO
UID:1007
DUE;VALUE=DATE:20261203
SUMMARY:Call plumber
END:VTODO
BEGIN:VTODO
UID:1008
DUE;TZID=America/New_York:20261204T170001
SUMMARY:Send invoice
END:VTODO
BEGIN:VTODO
UID:1009
SUMMARY:No due date, never listed
END:VTODO
]])

-- { name, date, today, expected markdown }
local REMINDER_CASES = {
  { "today: overdue first, timed by time, then all-day; completed hidden", "2026-12-07", "2026-12-07",
    "- **Overdue**\n  - 2026-12-03 Call plumber\n  - 2026-12-04 17:00 Send invoice\n"
      .. "- 09:00 Process inboxes\n- 09:30 Dentist call\n- 21:00 Take statin pill\n"
      .. "- All day Renew passport \\#admin" },
  { "DUE rolled forward: statin done today is not listed", "2026-12-06", "2026-12-06",
    "- **Overdue**\n  - 2026-12-03 Call plumber\n  - 2026-12-04 17:00 Send invoice" },
  { "future day: daily and weekday repeats, no overdue group", "2026-12-08", "2026-12-07",
    "- 09:00 Process inboxes\n- 21:00 Take statin pill" },
  { "weekly BYDAY skips the weekend", "2026-12-12", "2026-12-07", "- 21:00 Take statin pill" },
  { "nothing due", "2026-12-05", "2026-12-01", "- No reminders" },
}

-- A reminder resource as a CalDAV server serves it: CRLF lines, a folded client property and an
-- alarm whose own properties must not be touched
local REPEATING_RESOURCE = table.concat({
  "BEGIN:VCALENDAR", "VERSION:2.0", "PRODID:+//IDN tasks.org//android", "BEGIN:VTODO",
  "DTSTAMP:20261201T100000Z", "UID:2001", "CREATED:20261101T100000Z",
  "LAST-MODIFIED:20261201T100000Z", "SUMMARY:Take statin pill",
  "DTSTART;TZID=America/New_York:20261207T200001",
  "DUE;TZID=America/New_York:20261207T210001", "RRULE:FREQ=DAILY", "SEQUENCE:4",
  "X-CLIENT-NOTE:a long client property that was folded by the server so that it",
  "  continues on this line",
  "BEGIN:VALARM", "TRIGGER;RELATED=END:PT0S", "ACTION:DISPLAY", "DESCRIPTION:Default",
  "DTSTAMP:20261101T100000Z", "END:VALARM",
  "END:VTODO", "END:VCALENDAR", "",
}, "\r\n")

local ONE_OFF_RESOURCE = table.concat({
  "BEGIN:VCALENDAR", "VERSION:2.0", "BEGIN:VTODO", "DTSTAMP:20261201T100000Z", "UID:2002",
  "SUMMARY:Call plumber", "DUE;VALUE=DATE:20261203", "STATUS:NEEDS-ACTION",
  "END:VTODO", "END:VCALENDAR", "",
}, "\r\n")

local STAMP = "20261207T150000Z"

local function oneLine(s) return (s:gsub("\n", " / ")) end

function Calendar.runTests()
  local lines, failed = {}, 0
  local function check(name, expected, actual)
    if expected == actual then
      lines[#lines + 1] = "- PASS " .. name
    else
      failed = failed + 1
      lines[#lines + 1] = "- **FAIL** " .. name .. "\n  - expected: `" .. oneLine(expected)
        .. "`\n  - actual: `" .. oneLine(tostring(actual)) .. "`"
    end
  end

  for _, c in ipairs(CASES) do
    local ok, actual = pcall(function()
      local result = Calendar.eventsForDay(Calendar.parseEvents(c[2]), c[3], TZ)
      return Calendar.formatEvents(result, TZ, false)
    end)
    check(c[1] .. " (" .. c[3] .. ")", c[4], ok and actual or ("error: " .. tostring(actual)))
  end

  local todos = Calendar.parseTodos(TODOS)
  for _, c in ipairs(REMINDER_CASES) do
    local ok, actual = pcall(function()
      return Calendar.formatReminders(Calendar.remindersForDay(todos, c[2], TZ, c[3]), TZ)
    end)
    check("reminders: " .. c[1] .. " (" .. c[2] .. ")", c[4], ok and actual or ("error: " .. tostring(actual)))
  end

  -- Cache trimming keeps only the properties the parser reads
  local raw = Calendar.parseEvents(SINGLE, true)[1].raw
  check("cache drops DESCRIPTION and VALARM", "false false",
    tostring(raw:find("DESCRIPTION", 1, true) ~= nil) .. " " .. tostring(raw:find("TRIGGER", 1, true) ~= nil))

  local todoRaw = Calendar.parseTodos(TODOS, true)[2].raw
  check("reminder cache keeps DUE and DESCRIPTION", "true true",
    tostring(todoRaw:find("DUE;VALUE=DATE", 1, true) ~= nil) .. " " .. tostring(todoRaw:find("DESCRIPTION", 1, true) ~= nil))

  -- Rolling repeating reminders forward, as Tasks.org does
  local function nextDueOf(due, rrule)
    local dt, reason = Calendar.nextDue({ due = Calendar.parseDateTime(due, { TZID = TZ }), rrule = rrule })
    if not dt then return "nil" .. (reason and (" (" .. reason .. ")") or "") end
    return Calendar.formatIcsDateTime(dt)
  end
  check("nextDue: daily keeps the time, weekdays skip the weekend, yearly all-day",
    "20261208T210001 | 20261207T090001 | 20271205",
    nextDueOf("20261207T210001", "FREQ=DAILY") .. " | "
      .. nextDueOf("20261204T090001", "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR") .. " | "
      .. nextDueOf("20261205", "FREQ=YEARLY"))
  check("nextDue: ended series completes, COUNT is refused",
    "nil | nil (repeat rule not supported: FREQ=DAILY;COUNT=5)",
    nextDueOf("20261207T090001", "FREQ=DAILY;UNTIL=20261207T235959Z") .. " | "
      .. nextDueOf("20261207T090001", "FREQ=DAILY;COUNT=5"))

  -- Completing rewrites only the properties it must, keeping CRLF, folding and the alarm
  local rolled = Calendar.completeTodoText(REPEATING_RESOURCE, STAMP,
    Calendar.nextDue(Calendar.parseTodos(REPEATING_RESOURCE)[1]))
  check("completeTodoText: repeat moves DUE and DTSTART, bumps SEQUENCE, keeps the rest",
    oneLine((REPEATING_RESOURCE
      :gsub("\r\n", "\n")
      :gsub("\nDTSTAMP:20261201T100000Z", "\nDTSTAMP:" .. STAMP)
      :gsub("LAST%-MODIFIED:20261201T100000Z", "LAST-MODIFIED:" .. STAMP)
      :gsub("20261207T200001", "20261208T200001")
      :gsub("20261207T210001", "20261208T210001")
      :gsub("SEQUENCE:4", "SEQUENCE:5"))),
    oneLine((rolled:gsub("\r\n", "\n"))) .. (rolled:find("\r\n", 1, true) and "" or " [lost CRLF]"))
  local completed = Calendar.completeTodoText(ONE_OFF_RESOURCE, STAMP, nil)
  check("completeTodoText: one-off is marked completed",
    oneLine(table.concat({
      "BEGIN:VCALENDAR", "VERSION:2.0", "BEGIN:VTODO", "DTSTAMP:" .. STAMP, "UID:2002",
      "SUMMARY:Call plumber", "DUE;VALUE=DATE:20261203", "STATUS:COMPLETED",
      "COMPLETED:" .. STAMP, "PERCENT-COMPLETE:100", "LAST-MODIFIED:" .. STAMP,
      "END:VTODO", "END:VCALENDAR", "",
    }, "\n")),
    oneLine((completed:gsub("\r\n", "\n"))))

  -- Done buttons go on overdue items and current instances only, not on later repeats
  local function doneUids(date, today)
    local rows = Calendar.reminderRows(Calendar.remindersForDay(todos, date, TZ, today), TZ)
    local uids = {}
    for _, group in ipairs({ rows.overdue, rows.reminders }) do
      for _, row in ipairs(group) do uids[#uids + 1] = row.uid or "-" end
    end
    return table.concat(uids, " ")
  end
  check("reminderRows: Done on overdue and current instances, not on later repeats",
    "1007 1008 1004 1001 1003 1002 | - -",
    doneUids("2026-12-07", "2026-12-07") .. " | " .. doneUids("2026-12-08", "2026-12-07"))

  -- Inbox rows: open to-dos only, due formatted for filing as vault attributes
  local inboxLines = {}
  for _, row in ipairs(Calendar.inboxRows(TODOS .. wrap([[
BEGIN:VTODO
UID:1010
DUE:20261207T150000Z
SUMMARY:UTC due
END:VTODO
]]), TZ)) do
    inboxLines[#inboxLines + 1] = row.uid .. " " .. (row.due or "-") .. " " .. row.summary
      .. (row.description and (" (" .. row.description .. ")") or "")
  end
  check("inboxRows: open only, all-day, timed, UTC converted, no due",
    "1001 2026-12-07 09:30 Dentist call / 1002 2026-12-07 Renew passport #admin (Bring photos) / "
      .. "1003 2026-12-07 21:00 Take statin pill / 1004 2026-12-07 09:00 Process inboxes / "
      .. "1007 2026-12-03 Call plumber / 1008 2026-12-04 17:00 Send invoice / "
      .. "1009 - No due date, never listed / 1010 2026-12-07 10:00 UTC due",
    table.concat(inboxLines, " / "))

  -- Cache page round trip: backticks in a title and an empty feed survive
  local ics = "BEGIN:VEVENT\nSUMMARY:use ```code``` here\nEND:VEVENT\n"
  local cache = Calendar.parseCache(Calendar.formatCache("t", "now", {
    { name = "A", status = "ok", fetched = "f", ics = ics },
    { name = "B", status = "ok", fetched = "never", ics = "" },
  }))
  check("cache round trip keeps backticks and empty feeds", oneLine(ics:sub(1, -2)) .. " | 2 | ",
    oneLine(cache.feeds.A.ics) .. " | " .. #cache.order .. " | " .. cache.feeds.B.ics)

  -- DST edges, New York: 01:30 on 1 Nov 2026 happens twice (first is EDT, 05:30Z);
  -- 02:30 on 8 Mar 2026 never happens (read as EST, 07:30Z)
  local ny = Calendar.zone(TZ)
  local fallDay, springDay = Calendar.dayFromDate("2026-11-01"), Calendar.dayFromDate("2026-03-08")
  check("ambiguous and skipped wall times follow RFC 5545", "05:30 07:30",
    Calendar.formatWall(Calendar.wallToUtc(ny, fallDay * 86400 + 5400)) .. " "
      .. Calendar.formatWall(Calendar.wallToUtc(ny, springDay * 86400 + 9000)))

  local zoneOk, zoneErr = pcall(Calendar.zone, "Mars/Olympus")
  check("unsupported configured time zone gives a clear error", "true",
    tostring(not zoneOk and tostring(zoneErr):find("time zone not supported: Mars/Olympus", 1, true) ~= nil))

  -- Section replacement on a journal page
  local page = "# 2026-12-05\n\n## Focus\n- a\n\n## Schedule\n- old 1\n- old 2\n\n## Notes\n- n\n"
  local newText, found = Calendar.replaceSection(page, "## Schedule", "- new")
  check("replaceSection swaps only the Schedule body",
    "# 2026-12-05\n\n## Focus\n- a\n\n## Schedule\n- new\n\n## Notes\n- n\n", found and newText or "not found")

  table.insert(lines, 1, (failed == 0 and "**All " or ("**" .. failed .. " of ")) .. (#lines) .. " tests "
    .. (failed == 0 and "passed**" or "failed**"))
  return table.concat(lines, "\n")
end
```
