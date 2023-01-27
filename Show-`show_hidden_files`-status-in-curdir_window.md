
use `LirSetTextFloatCurdirWindow` autocmd.

```lua
function _G._LirSetTextFloatCurdirWindow()
  if vim.w.lir_is_float then
    local lir_config = require('lir.config')
    local bufnr = vim.w.lir_curdir_win.bufnr
    if lir_config.values.show_hidden_files then
      vim.api.nvim_buf_set_extmark(bufnr, ns, 0, 1, {
        end_col = 2,
        -- Icons and marks can be freely changed.
        virt_text = { { "o", "WarningMsg" } },
      })
    else
      vim.api.nvim_buf_set_extmark(bufnr, ns, 0, 1, {
        end_col = 2,
        -- Icons and marks can be freely changed.
        virt_text = { { "x", "Comment" } },
      })
    end
  end
end

vim.api.nvim_exec([[
augroup my-lir
  autocmd!
  autocmd User LirSetTextFloatCurdirWindow lua _LirSetTextFloatCurdirWindow()
augroup END
]], false)
```

![lir](https://user-images.githubusercontent.com/16581287/158053818-dd03ab67-1ee8-4bc8-9d77-e3536a7976b3.gif)
