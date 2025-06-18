# checkmate.nvim

* [[Metadata|metadata]] (how-to's and recipes)

## Integrations

### render-markdown.nvim
Since render-markdown is purely visual and doesn't modify buffer content, this minimizes interaction with checkmate. Additionally, checkmate converts Markdown checkboxes to a Unicode representation on buffer load, which prevents render-markdown from parsing these as typical 'task_list_markers' and thus prevents visual changes to checkboxes from render-markdown. This does mean that the checkbox styling from render-markdown can't be used with checkmate (should just rely on checkmate's own styling config).

If issues are present, one could simply disable the render-markdown checkboxes and allow checkmate to fully handle this styling:
```lua
require('render-markdown').setup({
    checkbox = {
        enabled = false
    }
})
```

### snacks.nvim
You can easily use checkmate with a `scratch` buffer via the following strategy:

Within the [snacks opts](https://github.com/folke/snacks.nvim/blob/main/docs/scratch.md#-setup) setup a keymap, or call `Snacks.scratch.open()` however you prefer:
```lua
keys = {
  {
    "<leader>T.",
    function()
      -- Can implement your own logic for saving files by cwd, project, git branch, etc.
      local data = vim.fn.stdpath("data")
      local root = data .. "/snacks/todo"
      vim.fn.mkdir(root, "p")
      local file = root .. "/todo.md" -- IMPORTANT: must match checkmate `files` pattern

      ---@diagnostic disable-next-line: missing-fields
      Snacks.scratch.open({
        ft = "markdown",
        file = file,
      })
    end,
    desc = "Toggle Scratch Todo",
  },
}
```
The critical piece is that the filename must the `files` patten matcher in checkmate's config.

> You could also use the default Snacks file naming logic and just ensure the checkmate `files` pattern includes that file. Snacks.scratch seems to save files with `.markdown` extension, so this could be one way.

