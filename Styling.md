# Todo Count Indicator

#### Use a progress bar for more than 4 subtasks
<img width="600" height="262" alt="checkmate_progress_bar_example" src="https://github.com/user-attachments/assets/1aa6c88c-2b69-415f-9313-ff2df6888608" />


```lua
todo_count_formatter = function(completed, total)
  if total > 4 then
    local percent = completed / total * 100
    local bar_length = 10
    local filled = math.floor(bar_length * percent / 100)
    local bar = string.rep("◼︎", filled) .. string.rep("◻︎", bar_length - filled)
    return string.format("%s", bar)
  else
    return string.format("[%d/%d]", completed, total)
  end
end
```