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