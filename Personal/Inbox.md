#meta

```space-lua
function clean_text(text)
  text = text:gsub("\n", " ")
  text = text:gsub("\194\160", " ")  -- NBSP
  text = text:gsub("%s+", " ")
  return text
end

function clean_text_trun150(text)
  text = text:gsub("\n", " ")
  text = text:gsub("\194\160", " ")  -- NBSP
  text = text:gsub("%s+", " ")
  if #text > 150 then
    return text:sub(1, 147) .. "..."
  else
    return text
  end
end

-- Renders a page with a title and a preview
templates.pageWithPreview = template.new([==[
* [[${name}|${name}]] ${preview}
]==])
```