The metadata system adds simple `@tag(value)` items to todos while exposing a robust interface for user configuration.

## Add custom metadata
To define custom metadata, simply add a new field to `config.metadata` table:
```lua
-- adds a @due tag
opts = {
  metadata = {
    due = {
      -- Customize the style and functionality here
    },
  },
}
```

This won't accomplish much, yet, other than checkmate now being able to recognize and parse a `@due()` tag.

Let's give it some basic functionality. First, how can we toggle the insertion/removal of this tag?

#### Toggle behavior

1. Provide a keymap for this specific metadata that will add/remove it using the `key` option
2. Use commands or public API to manage it programatically

Use the `key` option:
```lua
-- opts.metadata
due = {
  key = "<leader>Td"
},
```

Manage the metadata programatically:
```lua
require("checkmate").add_metadata("due")
require("checkmate").remove_metadata("due")
require("checkmate").toggle_metadata("due")
```
or, via user commands:
`:Checkmate metadata add due`, `:Checkmate metadata toggle due`, etc.

Next, let's **define a default value** for when this tag is added to the todo.

#### Default value

Use the `get_value` option, passing a string or a function that returns a string.

For a metadata that deals with static values, can simply use a default string:
```lua
-- opts.metadata
priority = {
  get_value = "medium"
}
```

If you want a calculated default value:
```lua
-- opts.metadata
due = {
  get_value = function()
    -- tomorrow's date (a very naive implementation)
    local t = os.date("*t")
    t.day = t.day + 1
    local tomorrow = os.time(t)
    return os.date("%m/%d/%y", tomorrow)
  end
}
```

Note, the `get_value` function does accept a [[context|metadata-context]] parameter that can provide relevant information about the todo item.

# Metadata Context