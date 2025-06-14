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
